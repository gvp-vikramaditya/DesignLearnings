# Demystifying Containers: What's Really Running on Your Kubernetes Node

*A look inside the black box, using nothing more than `ps` and `/proc`.*

---

## The black box

For a long time, containers were a black box for me. You write a Dockerfile, set an entry point, push the image, and Kubernetes takes care of running it. Somewhere along the way everything becomes "isolated", and that word does a lot of heavy lifting without ever being explained.

So in this post I want to open that box. We'll get a shell on a real Kubernetes node, look at the processes that are actually running, and see where all that isolation comes from.

Here's the punchline up front: **a container is just an ordinary Linux process.** What makes it feel like its own little machine is that the kernel gives it a private *view* of certain resources. Those private views are called **namespaces**, and once you see them, containers stop being magic.

---

## What isolation does a container give you?

Before we look under the hood, let's name the isolation guarantees we actually care about day to day. There are a few more (the clock and the hostname, for example), but three matter most.

### 1. Network isolation

A container gets its own network stack: its own interfaces, its own IP address, its own routing table and its own set of ports. Two separate pods can both listen on port 8080 without colliding, because each one is binding to a port in its own network world. Processes that share that network world can talk to each other over `localhost`.

### 2. File system isolation

A container sees only the files from its own image plus whatever volumes were explicitly mounted into it. It can't browse the host's file system, and it can't see files another container created unless they both mount the same volume.

### 3. Process isolation

From inside a container, `ps` shows only that container's own processes. It can't see the host's processes or another container's processes, and the main process usually believes it's PID 1.

That's the black-box view. Now let's see how it actually works.

---

## What's really running on the node

Get a shell on a Kubernetes node (more on *how* I did that later, because it's a nice twist) and list processes as a tree:

```bash
ps -ef --forest
```

You won't find anything called a "container" or a "pod". You'll find plain processes:

```text
UID     PID    PPID  CMD
root    2404      1  /usr/bin/containerd
root    12490     1  /usr/bin/containerd-shim-runc-v2 -namespace k8s.io -id <pod-sandbox-id>
root    12516 12490   \_ /pause
65535   13013 12490   \_ /pause
101     13537 12490   \_ <metrics-sidecar>
101     14593 12490   \_ dotnet <app>.dll
```

Three players show up here, and each has a clear job.

**containerd** is the long-running container runtime daemon. The kubelet asks it to start and stop containers, and containerd handles pulling images and preparing everything a container needs.

**containerd-shim-runc-v2**, usually just called "the shim", is a small helper process that containerd launches for each pod. The shim uses **runc** to actually create the containers. runc is the low-level tool that asks the kernel for new namespaces, applies cgroup limits, sets up the root file system and starts the entry-point process. runc is short-lived: it does its setup and exits, which is why you don't see it in the tree.

Once runc is done, **the shim stays behind as the parent** of the container processes. It watches their lifecycle, keeps their stdout/stderr flowing to the logs, and collects their exit codes. Notice that the shim's parent PID is `1`, not containerd. That's on purpose: containerd can be restarted or upgraded without taking every running container down with it.

And the application itself, `dotnet <app>.dll`? It's just a child process of the shim. Nothing magical. You can inspect it from the host like any other process.

---

## Peeking at a container's namespaces

Every Linux process exposes its namespaces under `/proc/<pid>/ns/`. Each entry is a link with a number that identifies a specific namespace.

The rule is simple:

- **Same number** for two processes: they're in the same namespace and share that view of the world.
- **Different numbers**: they're isolated from each other for that resource.

Here's the application process (PID 14593):

```text
$ ls -l /proc/14593/ns/
cgroup            -> cgroup:[4026533681]
ipc               -> ipc:[4026533552]
mnt               -> mnt:[4026533679]
net               -> net:[4026533346]
pid               -> pid:[4026533680]
pid_for_children  -> pid:[4026533680]
time              -> time:[4026531834]
time_for_children -> time:[4026531834]
user              -> user:[4026531837]
uts               -> uts:[4026533551]
```

That's the whole trick. "Being a container" really means "this process was started inside its own set of namespaces, with some cgroup limits applied."

---

## So what's a pod?

In the Kubernetes API, a pod is a first-class object. On the Linux node, there's no such thing. A pod is simply a group of container processes that:

- are created and watched by the **same shim**,
- **share some namespaces**: network, IPC and hostname (UTS), and
- **keep others private**: process tree (PID), file system (mount) and cgroup.

That's why two containers in the same pod can talk over `localhost` (shared network namespace) while each still sees only its own processes (separate PID namespace) and its own files (separate mount namespace). All containers in a pod share one IP address and one set of ports.

### The pause container

Those `/pause` processes in the tree are the pod's sandbox containers. A pause container starts first, creates and holds on to the pod's shared namespaces, and then sleeps forever using almost no resources. The real application containers are started afterwards and *join* the pause container's network, IPC and UTS namespaces.

Because the pause container owns those namespaces, an app container can crash and restart without the pod losing its IP address.

---

## Two containers, one pod: what do they share?

Let's compare the namespaces of the metrics sidecar and the application, which live in the same pod:

```bash
ls -l /proc/{13537,14593}/ns/
```

| Namespace | Metrics sidecar (13537) | Application (14593) | Shared? | What it means here |
|---|---|---|---|---|
| `net` | 4026533346 | 4026533346 | Yes | Same IP and ports. The sidecar can scrape the app on `localhost`. |
| `ipc` | 4026533552 | 4026533552 | Yes | They can use shared memory and message queues together. |
| `uts` | 4026533551 | 4026533551 | Yes | Same hostname (the pod name). |
| `pid` | 4026533660 | 4026533680 | No | Each sees only its own processes. |
| `mnt` | 4026533659 | 4026533679 | No | Each has its own root file system from its own image. |
| `cgroup` | 4026533661 | 4026533681 | No | Each sees its own cgroup as the root; limits are per container. |
| `time` | 4026531834 | 4026531834 | Yes, with the host | Both use the node's default time namespace. |
| `user` | 4026531837 | 4026531837 | Yes, with the host | Both use the node's default user namespace. |

**The takeaway:** containers in the same pod share **network, IPC and UTS**, and keep their own **PID, mount and cgroup**. The `time` and `user` entries match too, but only because both containers are still using the host's defaults, not because the pod set anything up.

That last point has a real consequence. With no user namespace isolation, UID 101 inside the container is UID 101 on the host, and root inside is root on the host. That's one big reason running containers as non-root matters.

---

## Cheat sheet: the Linux namespace types

Linux has eight namespace types. Here's what each one isolates, what you get when two processes share it, and how Kubernetes typically uses it.

| Namespace | What it isolates | If two processes share it, they... | Example | Typical Kubernetes default |
|---|---|---|---|---|
| `net` | Network interfaces, IPs, routes, ports, firewall rules | Have the same IP, share ports, can talk over `localhost` | A sidecar proxy handling the app's traffic on `localhost` | Shared by all containers in a pod |
| `mnt` | File system tree and mount points | See the same files and mounts | Each container sees `/` as its own image, not the host disk | Private per container |
| `pid` | Process ID number space | Can see and signal each other's processes | `ps` inside a container shows only its own processes; the app is PID 1 | Private per container (shared if `shareProcessNamespace: true`) |
| `ipc` | Shared memory, semaphores, message queues | Can use shared memory segments together | Two containers exchanging data via shared memory | Shared by all containers in a pod |
| `uts` | Hostname and domain name | Report the same hostname | `hostname` returns the pod name in every container | Shared by all containers in a pod |
| `user` | User and group ID mappings | Agree on who is root and which UID is which | Root inside the container mapped to an unprivileged UID on the host | Usually not used; host's user namespace |
| `cgroup` | The visible cgroup hierarchy | See the same cgroup tree and limits | The container sees its own cgroup as the root | Private per container |
| `time` | Monotonic and boot-time clock offsets | See the same uptime and monotonic clock | Restoring a checkpointed container with consistent uptime | Usually not used; host's time namespace |

---

## Plot twist: every command above ran inside a container

I didn't SSH onto the node for any of this. Instead, I used `kubectl debug` to drop a debugging pod onto the node:

```bash
kubectl debug node/<node-name> -it \
  --image=mcr.microsoft.com/azurelinux/base/core:3.0 \
  --profile=sysadmin
```

This starts a container on that node and gives you an interactive shell in it. Which raises an obvious question: **if it's a container, how can it see every process on the host?** Didn't we just spend a whole post saying containers can't do that?

The answer is that this is a special kind of container. Instead of getting its own namespaces, it's started **inside the host's namespaces** for most things. You can check this with the same `/proc` trick, comparing PID 1 on the node (the host's init process) with the debug shell itself (`$$`):

```bash
for ns in pid net ipc mnt; do
  echo "=== $ns ==="
  printf 'Host:  '; readlink /proc/1/ns/$ns
  printf 'Debug: '; readlink /proc/$$/ns/$ns
done
```

```text
=== pid ===
Host:  pid:[4026531836]
Debug: pid:[4026531836]
=== net ===
Host:  net:[4026531840]
Debug: net:[4026531840]
=== ipc ===
Host:  ipc:[4026531839]
Debug: ipc:[4026531839]
=== mnt ===
Host:  mnt:[4026531841]
Debug: mnt:[4026533246]
```

| Namespace | Debug container vs. host | What that gives the debug shell |
|---|---|---|
| `pid` | Same | Sees every process on the node, including containerd, the shims and every pod's containers. That's why `ps -ef --forest` worked. |
| `net` | Same | Sees the node's real network interfaces, IPs and listening ports. |
| `ipc` | Same | Shares the host's shared memory and message queues. |
| `mnt` | Different | Has its own root file system from the debug image, not the node's disk. |

So the debug container shares the host's PID, network and IPC namespaces, and the **only real difference is the file system** (the mount namespace). It still has its own root file system from the image you passed in, which is why you get the tools from that image rather than whatever is installed on the node. The node's own file system is mounted into the debug container at `/host`, so you can still read it from there (or run `chroot /host` to work as if you were on the node itself).

This is a neat confirmation of the whole idea: "container" isn't one fixed level of isolation. It's just a process plus whichever namespaces you choose to give it. Give it all-new namespaces and you get a normal, isolated app container. Give it the host's namespaces and you get a debugging tool that can see the whole node.

---

## One more piece: namespaces vs. cgroups

These two get mixed up a lot, so here's the short version:

- **Namespaces** control what a process can **see**.
- **cgroups** control how much a process can **use**: CPU, memory, I/O, number of processes.

When you set `resources.limits.memory` in a pod spec, that becomes a cgroup limit, not a namespace. The `cgroup` *namespace* in the tables above only changes how the cgroup tree looks from inside the container.

An easy way to remember the whole picture:

> **container = process + namespaces (what it sees) + cgroups (what it can use) + a root file system from the image**

---

## Wrapping up

- A container is a normal Linux process, created by runc, parented by a containerd shim, and placed in its own namespaces with cgroup limits applied.
- A pod is a group of those processes under one shim, sharing network, IPC and UTS namespaces held open by the pause container.
- Inside a pod, containers keep their own PID, mount and cgroup namespaces, so they can talk over `localhost` but can't see each other's processes or files.
- A node debug pod (`kubectl debug node/...`) is still a container, but it joins the host's PID, network and IPC namespaces, keeping only its own mount namespace. That's how it can see everything on the node.
- You can verify all of this yourself: pick any two processes on a node and compare `ls -l /proc/<pid>/ns/`.

Next time a container feels like magic, remember: it's just a process with a carefully curated view of the world.
