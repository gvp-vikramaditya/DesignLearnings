# How do you run untrusted code without getting wrecked? A tour of agent sandbox isolation

If you're building anything with AI agents right now, you've bumped into this problem: the agent writes code, and then... something has to *run* that code. Code nobody reviewed. Code a prompt injection might have steered. Code that, if it feels like it, will happily try to read your secrets or `rm -rf` its way out.

So the real question becomes: **where do you run it so that a bad day stays contained?**

Turns out there's a spectrum of answers, and they trade off along a pretty intuitive line:

```mermaid
flowchart LR
    A["Containers<br/>shared kernel<br/><b>weaker isolation</b>"]
    B["gVisor<br/>software kernel"]
    C["microVMs<br/>real separate kernel<br/><b>stronger isolation</b>"]
    A --> B --> C
```

Let's walk up that ladder. We'll breeze past containers (you probably know them), spend real time on gVisor and microVMs, then talk about Kata Containers — the clever "best of both worlds" move — and finish with how the actual agent-sandbox companies out there are placing their bets.

---

## The one-paragraph version of containers

A container *feels* like a little isolated box, but it isn't. It's just a normal process on the host, and the kernel hands it a **filtered view** of the system plus a **limited set of permissions**. Namespaces decide what it can *see* (its own process list, filesystem, network). Cgroups decide how much it can *use*. Capabilities and seccomp decide what it's *allowed to do*.

Here's the catch, and it's the whole reason the rest of this post exists: **every container on a machine shares the one host kernel.** The thing enforcing all that isolation is also the single thing everybody has in common.

```mermaid
flowchart TB
    A["Container A<br/>my code"] -->|syscalls| K
    B["Container B<br/>my code"] -->|syscalls| K
    K["HOST KERNEL<br/>⚠️ one bug here and the walls fall"]
```

Two ways that bites you:

- **A kernel bug.** Your code reaches the host kernel through syscalls (every program does — that's the only way to touch files, network, memory). The kernel runs code to handle *every* syscall attempt, even ones it'll ultimately deny. A bug in that handling code can be triggered by plain unprivileged code. Real breakouts like `CVE-2022-0185` and Dirty Pipe worked exactly this way.
- **A misconfiguration.** Run with `--privileged` and the guardrails come off — code can mount the host disk. Mount the Docker socket into a container and code inside can tell the host's root daemon to spin up a new container swallowing the whole filesystem.

So containers are totally fine for code you trust. For code you *don't*, you want something between your code and that precious shared kernel. Which brings us to the good stuff.

---

## gVisor: Google's "let's put a fake kernel in the way" idea

gVisor is an open-source project **Google released in 2018**, and it powers the sandboxing behind a bunch of their own products (Cloud Run, App Engine, GKE Sandbox). It's written in Go — which is handy, because the "g" reads as either Google or Go depending on your mood.

The idea is genuinely clever. Instead of giving each workload a whole VM (expensive) or letting it hit the host kernel directly (risky), gVisor drops a **second kernel into userspace** and makes your code talk to *that* instead.

```mermaid
flowchart TB
    subgraph sandbox["Sandbox — the runsc runtime"]
        code["my code"]
        sentry["SENTRY<br/>fake 'Linux' kernel, in Go"]
        gofer["GOFER<br/>file access broker"]
        code -->|syscalls| sentry
    end
    sentry -->|tiny, locked-down set of real syscalls| host
    gofer --> host
    host["HOST KERNEL<br/>barely touched"]
```

The moving parts:

- **The Sentry** is the heart of it — a userspace process that *reimplements* the Linux system call interface. Your app calls `open()`, `read()`, `socket()`, and the Sentry answers like Linux would. But it **is not the host kernel.** It's a program pretending to be one.
- **Interception** is how your syscalls get redirected to the Sentry instead of leaking to the host. gVisor's default mechanism is called **Systrap** (there's also a KVM mode). Either way, your call never reaches the host kernel's real handler.
- **The Gofer** is a separate, even-more-restricted helper that brokers filesystem access — the Sentry isn't even trusted to touch host files directly.

### Why this is stronger than a plain container

Remember the container nightmare: one kernel bug, reachable by any syscall, ends the game. gVisor changes the math.

Now your sketchy `mount()` call (or whatever) hits the **Sentry's** implementation — not the host kernel's. A bug in the host kernel's handler simply isn't reachable, because your call never arrives there. And the Sentry itself? It only talks to the host through a **narrow, tightly locked-down set of syscalls**, so the exposed surface shrinks from ~300 reachable syscalls down to a controlled handful.

The neat way to say it: **now a single bug isn't enough.** An attacker needs a bug in the *Sentry* **and** a bug in the thin host interface, lined up together. That's defense in depth — two locked doors instead of one.

(And it still helps against the misconfiguration stuff, because even a loosened sandbox is talking to the Sentry, not straight to the host.)

### What you pay for it

The Sentry reimplements Linux rather than *being* Linux, so:

- **Compatibility gaps** — unusual or very new syscalls might be unimplemented or behave slightly differently. Most everyday software is fine; edge cases aren't.
- **Performance cost** — all that interception adds overhead, worst on syscall-heavy and I/O-heavy workloads. CPU-bound number-crunching barely notices.

The big win, though: **no VM, no special hardware.** It runs on ordinary machines, which is exactly why it's the cheap-and-easy default for running tons of untrusted workloads.

---

## MicroVMs: just give it a real kernel already

If gVisor is "fake a kernel in software," microVMs are "fine, here's an actual kernel, inside an actual (tiny) virtual machine."

```mermaid
flowchart TB
    subgraph vm["Lightweight VM"]
        code["my code"]
        gk["GUEST KERNEL<br/>its own real Linux kernel"]
        code --> gk
    end
    gk -->|hardware virtualization: KVM / Hyper-V| host
    host["HOST KERNEL + hypervisor"]
```

Each workload gets its **own guest kernel**, and the boundary between guest and host is enforced by the **CPU's virtualization hardware**, not by kernel bookkeeping. To escape, you don't just need a kernel bug — you need to break *out of the VM itself*, which is a much, much higher bar. This is the **strongest** isolation of the three.

"MicroVM" is deliberately stripped-down compared to a classic VM — minimal virtual devices, fast boot, small memory footprint — so it's practical to spin one up per task. The ones you'll run into:

- **Firecracker** — AWS's minimal VM monitor, boots in ~125ms with only a few MB of overhead. Powers AWS Lambda, and a lot of the agent-sandbox companies below.
- **Cloud Hypervisor** — modern, Rust-based, big in the Kata world.
- **QEMU** — the grandparent: most mature and flexible, a bit heavier.
- **Dragonball** — a slim VMM built into Kata itself.

The downside is the mirror image of the upside: you need **virtualization hardware** (KVM, or nested virtualization if you're already inside a cloud VM), and you pay for booting and running a kernel per sandbox.

---

## Okay but which one actually *wins*?

Isolation is just one axis. Here's how the three shake out across the dimensions you'll actually care about when running agents at scale:

| Dimension        | Containers            | gVisor                        | MicroVMs                         |
|------------------|-----------------------|-------------------------------|----------------------------------|
| **Isolation**    | Weakest (shared kernel) | Strong (software kernel)     | Strongest (real separate kernel) |
| **Cold start**   | Fastest (ms)          | Fast (no VM to boot)          | Slower (boot a kernel; ~125ms+ for Firecracker, more for others) |
| **Memory cost**  | Lowest                | Low-ish (Sentry overhead)     | Highest (guest kernel + VM per sandbox) |
| **Performance**  | Native                | Overhead on syscalls/I/O      | Near-native once booted          |
| **Hardware need**| None                  | None                          | Virtualization (KVM / nested)    |
| **Compatibility**| Perfect (real Linux)  | Occasional gaps               | Perfect (real Linux kernel)      |

The honest summary: **no single thing wins every column.** Containers win speed and cost. MicroVMs win isolation and compatibility. gVisor is the middle child that gets you *most* of the isolation benefit with *none* of the hardware requirement — which is why it's such a popular default.

---

## Kata Containers: have your VM and `kubectl` it too

Here's the tension. MicroVMs give the best isolation, but your whole world — Docker, containerd, Kubernetes — speaks *container*. Nobody wants to throw out their orchestration and start hand-managing VMs.

**Kata Containers** is the bridge. It gives you **container semantics on the outside and a microVM on the inside.**

From Kubernetes' point of view, a Kata pod is just... a pod. You pull an image, write a normal pod spec, and schedule it the usual way. You opt in with a single field:

```yaml
spec:
  runtimeClassName: kata   # instead of the default runc
```

But behind the scenes, instead of running your containers as processes directly on the host node, Kata **boots a lightweight VM with its own kernel and runs your containers inside that.** Same `kubectl apply`, VM-grade boundary. Your developers and your tooling never have to know.

The layering looks like this:

```mermaid
flowchart TB
    k8s["Kubernetes / containerd<br/>'run this pod'"]
    kata["Kata runtime<br/>'cool, I'll boot a VM and run the containers in it'"]
    engine["VM engine<br/>QEMU / Cloud Hypervisor / Dragonball"]
    gk["Guest kernel<br/>the dedicated kernel your code touches"]
    k8s --> kata --> engine --> gk
```

That middle translation layer is the entire value proposition: VM isolation, container ergonomics.

A couple of things worth knowing:

- Kata can drive **several VM engines** — QEMU, Cloud Hypervisor, Dragonball, and OpenVMM (added in 4.1). Firecracker is only available through Kata's older, now-deprecated Go runtime.
- As of **Kata 4.0 (July 2026)**, the default runtime is `runtime-rs`, rewritten in Rust; the old Go runtime is deprecated.

### Kata on Azure Kubernetes Service (AKS)

If you run Kata on AKS, the microVM bit is **Cloud Hypervisor**, sitting on top of Microsoft's **Hyper-V** hypervisor (MSHV).

Practical setup notes:

- It's exposed through the runtime class **`kata-vm-isolation`**, which AKS provides — just set `runtimeClassName: kata-vm-isolation`, no DaemonSet wrangling.
- The Kata node pool must use **Azure Linux** (`--os-sku AzureLinux`).
- You need a **Gen 2 VM size with nested virtualization**, like the Dsv5 series — because the pod's VM runs *inside* your node's VM. That nested-virtualization requirement is the thing to watch on any managed cloud.

---

## So what are the agent-sandbox companies actually doing?

This is where it all comes home. A whole category of companies now sells "run your AI agent's code safely" as a product, and if you squint, every one of them is just picking a spot on the ladder above. Here's the lay of the land:

| Company / product        | Isolation strategy                          |
|--------------------------|---------------------------------------------|
| **E2B**                  | Firecracker microVM                         |
| **Modal**                | gVisor                                       |
| **Vercel Sandbox**       | Firecracker microVM                         |
| **Cloudflare Sandbox**   | Firecracker microVM                         |
| **Fly Sprites**          | Firecracker microVM                         |
| **Daytona**              | Container by default; VM/Kata optional      |
| **Northflank**           | Kata + Cloud Hypervisor (gVisor for GPU)    |
| **Google Agent Sandbox** (GKE) | gVisor by default; Kata optional      |
| **Anthropic (Claude Code remote execution)** | gVisor           |

A few patterns jump out:

- **Firecracker is the crowd favorite for "give me a sandbox over an API."** E2B, Vercel, Cloudflare, Fly — they all reach for the microVM boundary because they're running *other people's* untrusted code and want the strongest line they can get, with fast-booting VMs making it affordable.
- **gVisor is the pick when you want strong isolation without the VM tax** — Modal, Google's managed platforms, and Anthropic's Claude Code remote execution all run on it. It scales cheaply across ordinary hardware, which matters when you're running a *lot* of short-lived sandboxes.
- **Kubernetes-native players lean on Kata** (Northflank, Google's Agent Sandbox) because it slots into the orchestration they already run — exactly the bridge trick from above.
- **Container-by-default options exist** (Daytona) for speed and cost, usually with a stronger mode you can opt into when the workload warrants it.

### One last thing: isolation isn't the whole story

Whichever rung you pick, remember what a sandbox *doesn't* do. It stops code from breaking **out**. It does nothing about an agent misusing what you handed it **inside** the box. So no matter what you choose, you still want:

- **Network egress limits** — block outbound by default, allow only what the task needs.
- **Short-lived, narrow credentials** — so a leak expires fast and reaches little.
- **Resource caps** — CPU, memory, wall-clock time.
- **Clean teardown** — kill the sandbox after each task or user so nothing carries over.

Pick your rung on the isolation ladder for the breakout threat, then layer these on for everything else. That's the combo that actually keeps you safe.

---

*Mental model to walk away with:*

- **Container** — shares the real kernel. Fast, cheap, weakest boundary.
- **gVisor** — a software kernel (the Sentry) in front of the real one. No VM, moderate overhead, a couple of compatibility caveats.
- **MicroVM / Kata** — a real separate kernel in a VM. Strongest boundary, needs virtualization hardware, heaviest.
