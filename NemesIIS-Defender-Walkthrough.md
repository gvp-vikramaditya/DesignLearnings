# NemesIIS (CVE-2026-142748) and Microsoft Defender: A Walkthrough

*My study notes on how Defender helps at each stage of handling NemesIIS. Last checked: December 13, 2026.*

---

## 1. What is NemesIIS?

In plain terms, NemesIIS is a remote code execution bug in **classic ASP.NET on the .NET Framework**, the older ASP.NET that ships with Windows and runs under IIS. An attacker sends **one crafted HTTP request**, and the server ends up running the attacker's code inside the IIS worker process, `w3wp.exe`.

The important part is that the attacker doesn't need to log in first. It's **pre-authentication**, so no account is needed and no user has to click anything.

So how does it actually work? It isn't a memory-corruption bug. It's a **code injection** flaw (CWE-94) in ASP.NET's *dynamic compilation* pipeline. When ASP.NET compiles a page on the fly, it builds source code. The attacker puts crafted characters into the **request path**, and those characters break out of a comment in the generated source. That turns the attacker's text into real code, which ASP.NET compiles and runs. Because it's pure logic rather than memory corruption, the exploit is reliable.

Here's who is affected and who isn't:
- **Affected:** IIS + classic ASP.NET on .NET Framework, on Windows Server versions going back to **Server 2012**.
- **Not affected:** ASP.NET Core and .NET 5+.
- Third-party products built on classic ASP.NET are affected too, which widens the blast radius.

And the timeline moved fast:

| Date (2026) | What happened |
|---|---|
| Dec 2 | Searchlight Cyber and OpenAI report it to Microsoft. It was reportedly found with AI-assisted research. |
| Dec 8 | Patch Tuesday: Microsoft ships .NET Framework updates and publishes the CVE. Microsoft also publishes Azure WAF custom rules. A public proof of concept follows. |
| Dec 9 | In-the-wild exploitation starts. CISA adds it to the KEV catalog, with a federal due date of Dec 12. |
| Dec 10 | Huntress counts about 3,157 impacted servers in about 2,863 organizations. Microsoft also ships an out-of-band fix for a *second* IIS bug, CVE-2026-105519. |

---

## 2. Why is it scored 9.8?

9.8 sounds scary, so it's worth seeing where the number comes from. It's CVSS v3.1, with this vector:

```
CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H
```

There are eight base metrics, and it helps to group them as "how easy is the attack?" and "how bad is the result?"

**Exploitability: how easy is it to attack?**

| Metric | Value | What it means here |
|---|---|---|
| Attack Vector (AV) | Network | Exploitable remotely over the internet. No local or physical access is needed. |
| Attack Complexity (AC) | Low | No special conditions, race windows or unusual setup. Default installs are reachable. |
| Privileges Required (PR) | None | No account needed. This is the "pre-authentication" part. |
| User Interaction (UI) | None | Nobody has to click or open anything. One HTTP request is enough. |

**Impact: what happens if it works?**

| Metric | Value | What it means here |
|---|---|---|
| Scope (S) | Unchanged | The impact stays inside the vulnerable component's security boundary: the IIS/ASP.NET process and its host. |
| Confidentiality (C) | High | The attacker can read anything the process can, such as data, secrets and **ASP.NET machine keys**. |
| Integrity (I) | High | The attacker can change files and data, or plant web shells. |
| Availability (A) | High | The attacker can take the server or app down. |

The short version: low complexity, no login, no clicks, reachable from the internet, full impact. That's why it was exploited within about a day of the patch.

---

## 3. The security framing: CIA and the defence lifecycle

Before getting into Defender, it helps to frame this as a security problem. Two frameworks are useful here.

The **CIA triad** is **Confidentiality, Integrity and Availability**. NemesIIS hits all three as "High", which you can see in the CVSS table above.

On the operations side, the functions are **Govern, Identify (Posture), Protect, Detect, Respond and Recover**. The key idea is simple: **you can't protect or detect anything on systems you don't know you have.** That's why Identify, or knowing your posture, comes before everything else.

Here's how each function maps to Defender for NemesIIS:

| CSF 2.0 function | Defender capability | What it does for NemesIIS |
|---|---|---|
| Govern | *(Process, not a product)* | Sets the patch deadlines and ownership. For example, treating a CISA KEV entry as "patch within days". |
| Identify (Posture) | Defender Vulnerability Management, Exposure Management | Finds vulnerable .NET Framework hosts and ranks them by exposure. |
| Protect | Patching, WAF (Azure Front Door / App Gateway), Defender Antivirus, ASR rules, tamper protection | Stops the exploit or its follow-on payloads. |
| Detect | Defender for Endpoint alerts, Advanced Hunting (KQL), custom detections | Spots `w3wp.exe` doing things it never normally does. |
| Respond | Advanced Hunting, device timeline, device isolation, automated response, key rotation | Answers "were we hit, and what did they do?", then contains the box and removes the attacker's foothold. |
| Recover | *(Mostly outside Defender)* | Rebuilds or retires the Server 2012 boxes and brings apps back after key rotation. |

---

## 4. Identify (Posture): which of my servers are exposed?

### Defender Vulnerability Management

Step one is finding the vulnerable servers. If they're onboarded to Defender for Endpoint, **Defender Vulnerability Management** already knows which devices have a vulnerable .NET Framework, so you can ask it directly:

```kql
DeviceTvmSoftwareVulnerabilities
| where CveId == "CVE-2026-142748"
```

Sometimes the CVE mapping is slow to show up. In that case, fall back to the **software inventory** and look for anything with .NET Framework installed:

```kql
DeviceTvmSoftwareInventory
| where SoftwareName has_any ("net_framework", ".net framework")
```

> These TVM tables are **snapshots, not event streams**, so they're good for reports and hunting. They can't be used for custom detection rules.

### Ranking IIS servers by risk

Having the vulnerable list is great, but the next question is which ones to patch first. The blog has a nice query that combines four signals:
1. Is the box running IIS? (Is `w3wp.exe` active?)
2. Does it accept inbound connections from **public IPs** on 80/443?
3. Does TVM flag it as vulnerable?
4. Is it Server 2012, which has **no fix**?

It then builds a simple risk score.

```kql
let lookback = 14d;
let IisHosts = DeviceProcessEvents
    | where Timestamp > ago(lookback)
    | where FileName =~ "w3wp.exe" or InitiatingProcessFileName =~ "w3wp.exe"
    | summarize LastW3wpActivity = max(Timestamp) by DeviceId;
let PublicInbound = DeviceNetworkEvents
    | where Timestamp > ago(lookback)
    | where ActionType == "InboundConnectionAccepted"
    | where LocalPort in (80, 443) and RemoteIPType == "Public"
    | summarize PublicInboundConnections = count(), PublicSourceIPs = dcount(RemoteIP) by DeviceId;
let Vulnerable = DeviceTvmSoftwareVulnerabilities
    | where CveId == "CVE-2026-142748"
    | summarize VulnerableSoftware = make_set(strcat(SoftwareName, " ", SoftwareVersion)),
                RecommendedUpdates = make_set(RecommendedSecurityUpdate) by DeviceId;
DeviceInfo
| where Timestamp > ago(7d)
| summarize arg_max(Timestamp, DeviceName, OSPlatform, OSVersion, PublicIP, IsInternetFacing, ExposureLevel) by DeviceId
| join kind=inner IisHosts on DeviceId
| join kind=leftouter PublicInbound on DeviceId
| join kind=leftouter Vulnerable on DeviceId
| extend IsVulnerable   = coalesce(array_length(VulnerableSoftware) > 0, false),
         InternetFacing = coalesce(IsInternetFacing, false) or coalesce(PublicInboundConnections, 0) > 0,
         NoFixAvailable = OSPlatform contains "2012"
| extend RiskScore = iff(IsVulnerable or NoFixAvailable, 100, 0)
                   + iff(InternetFacing, 50, 0)
                   + iff(coalesce(PublicSourceIPs, 0) > 100, 10, 0)
| project DeviceName, OSPlatform, OSVersion, RiskScore, IsVulnerable, NoFixAvailable, InternetFacing,
          IsInternetFacing, PublicInboundConnections, PublicSourceIPs, PublicIP, ExposureLevel,
          VulnerableSoftware, RecommendedUpdates, LastW3wpActivity, DeviceId
| order by RiskScore desc, PublicInboundConnections desc
```

So internet-facing, vulnerable IIS boxes float to the top. That's posture turning into a to-do list.

### Exposure Management

Defender Vulnerability Management tells you *which* servers are vulnerable. Microsoft Security Exposure Management goes a step further and answers the "so what?" question: if this server falls, what can the attacker reach from it? It lives in the Defender portal under **Exposure Management**, and it builds a graph of your devices, identities, cloud resources and the permissions that connect them.

A few terms are worth knowing:

| Term | What it means | NemesIIS example |
|---|---|---|
| **Critical asset** | Something you'd least want to lose, such as a domain controller, a production database or a key vault. Exposure Management classifies many of these automatically, and you can add your own. | The SQL server behind the web app, or the Azure subscription the app's identity can manage. |
| **Entry point** | Where an attack could start, usually something reachable from the internet. | The internet-facing IIS server running classic ASP.NET. |
| **Attack path** | The chain of steps from an entry point to a critical asset. | IIS server → app pool account or managed identity → database or cloud resources. |
| **Choke point** | A node where several attack paths meet on the way to critical assets. Fixing it breaks all of those paths at once. | One over-privileged service account used by many IIS servers. |
| **Blast radius** | Everything that's reachable from a node if it gets compromised. | All the systems that the IIS server's identities and stored secrets can reach. |

Where to find these in the portal:
- **Exposure Management > Attack surface > Attack paths** lists the attack paths by risk level, with a separate **Choke points** tab.
- From a choke point, the **blast radius** view shows the highest-risk paths leading out of it.
- The **Critical asset management** page shows what's classified as critical.
- **Initiatives** and **metrics** track posture over time, and the **exposure score** in Vulnerability Management now takes into account whether a device is internet-facing and how critical it is.

> **As of December 13, 2026, I haven't found any blog or post showing Exposure Management (attack paths, choke points or blast radius) being used for NemesIIS.** The Marcussen blog only uses the TVM tables and the `ExposureLevel` column. The closest write-up is SailPoint's, which frames blast radius around the credentials on the IIS host, but it doesn't use Microsoft's tooling. *Open item for me: check again in a few days.*

---

## 5. Protect: patch first, then WAF and AV

### Patching (the real fix)

It's tempting to think patching just means installing the December Windows update. That's the trap. **The fix is a separate .NET Framework update, not the Windows cumulative update.** On most systems the December Windows CU alone does *not* fix NemesIIS, and you need a **restart**.

- The exception is Server 2016 / Windows 10 1607 with .NET 3.5–4.7.2, where KB5134786 (or out-of-band KB5143581) carries the fix.
- Also install the **December 10 out-of-band** update for CVE-2026-105519, a second IIS flaw.
- Patch **CVE-2026-145705 ("IIS2Bleed")** too. It's an HTTP.sys memory leak that Huntress warns could leak secrets like machine keys.

Server 2012 is the hard case. **Microsoft lists no fix for Windows Server 2012 or 2012 R2**, yet researchers consider them vulnerable and exploitation has been seen on 2012 R2. The advice is to **isolate, migrate or decommission** those servers. That's why the risk query above treats "2012" as automatically high risk.

### WAF as a stopgap

If patching takes a while, put a WAF in front. Microsoft published **Azure WAF custom rules** for Front Door and Application Gateway on Dec 8, and Akamai and Cloudflare have rules too.

The blog adds two cautions:
1. **Make sure the origin can't be reached around the WAF.** If attackers can hit the server's IP directly, the WAF does nothing.
2. A WAF is a **temporary control, not a replacement for patching.**

The general lesson I took from this: **any internet-facing server should sit behind something like Front Door with a WAF.** Even when the WAF doesn't block an attack, its logs often capture the full request, which helps with investigation later.

I've also been thinking about cases where a WAF wouldn't help. These are my own thoughts, not from the blog:
- For **NemesIIS specifically**, the payload is in the **URL path**, so a WAF is well placed to inspect it.
- In general, a WAF can only inspect what's *in* the request. If a request just carries a pointer, like a **blob URL with a SAS token**, and the server then fetches the real payload from storage, the WAF never sees the malicious content.
- I'm not sure how well WAFs inspect **binary serialization formats** in request bodies, such as gRPC/protobuf, Avro, Apache Arrow or Microsoft Bond. WAF rules are mostly written for text formats (URL, headers, form, JSON, XML). *To research.* (I also need to verify whether Defender for Endpoint uses Bond internally. I haven't confirmed that.)

### Defender Antivirus and endpoint hardening

Microsoft also added Defender Antivirus detections for this attack. A couple of corrections to my earlier thinking:
- Defender Antivirus is **not only signature-based**. Microsoft says it moved away from a purely static signature engine back in 2015. It also uses **behaviour monitoring, cloud-delivered protection and machine learning**, both on the device and in the cloud. So it has *some* chance against variants, not just exact matches.
- Still, AV is a backstop. **Patching is the fix.**
- The blog doesn't name specific AV detections. Instead it recommends:
  - **ASR rules**
  - **Tamper protection**, which can block attackers adding Defender exclusions (we'll see that in the persistence section)
  - **EDR in block mode**
  - **Network protection in block mode**

Does it work in practice? Field reports say Defender did catch and remediate some of the post-exploitation activity. But in one report, where the app pool ran as **local administrator**, the attacker unloaded Defender and removed another vendor's EDR within seconds. **Lesson: never run app pools as admin**, and turn tamper protection on.

---

## 6. Detect: alerts and hunting

If a server was hit before patching, Defender for Endpoint would probably alert, because the post-exploitation behaviour is very abnormal. `w3wp.exe` spawns `cmd.exe`, PowerShell, `whoami` or `hostname`, and a web worker launching shells is a big deviation from its baseline. Vendors' reports show alerts like "anomalous PowerShell" and "anomalous process execution" were the first signs.

There's also a nice fingerprint of the exploit itself, from Huntress: **each request that reaches the compiler makes the IIS worker start `vbc.exe` (the VB compiler) twice.** Normal VB sites compile too, so that's "hunt first, baseline, then alert", not an instant alert.

So why hunt if alerts exist? Because SecOps wants to *prove* whether a server was exploited and what happened next, rather than just trust an alert. The blog organizes its hunting pack like this:

| # | Query | How to use it |
|---|---|---|
| 01–03 | TVM exposed devices, .NET inventory, IIS servers ranked | Report only |
| 10 | Suspicious child processes of `w3wp.exe` | Custom detection candidate (noisy, so tune exclusions) |
| 11 | `vbc.exe` compiles | Hunt first |
| 12 | File artifacts | Custom detection candidate |
| 13 | New `App_Web_*` DLLs | Hunt / baseline |
| 14 | Machine key discovery | Custom detection (**high fidelity**) |
| 15 | Exploit command markers | Custom detection (keep the `w3wp.exe` filter) |
| 16–17 | Scheduled tasks, Startup folder | Custom detection |
| 18 | Defender exclusion added | Two rules: command line and registry |
| 20–22 | IOC hashes, IOC network, Huntress CSV | Hunting only (IPs change fast) |

> **Rules for turning a hunt into a custom detection:** query a single table, use no joins, unions or comments, and remove the `ago()` filter (the rule's schedule sets the time window).

### How hunting works

Hunting is really just asking questions of the telemetry Defender for Endpoint collects. Each table records one kind of activity on the device, and each one answers a different question about the attack:

| Table | What it records | Question it answers for NemesIIS |
|---|---|---|
| `DeviceProcessEvents` | Every process that starts, with its command line and parent | Did `w3wp.exe` launch something it never should, like a shell? |
| `DeviceFileEvents` | Files created, modified, renamed or deleted | Did the attacker drop a web shell or a script? |
| `DeviceRegistryEvents` | Registry keys and values that change | Did they change security settings or set up persistence? |
| `DeviceNetworkEvents` | Inbound and outbound connections | Did the server call out to the attacker, or download a payload? |

The trick is to start from what's **normal** for an IIS server and look for what isn't. A web worker serves pages. It doesn't normally run shells, write `.aspx` files into the web root, edit the registry or connect to random internet addresses. Every one of those is a thread to pull on.

Here are a few simple queries, one per table, to show the idea. They're starting points, not a complete set.

#### Process: what did the web server launch?

This is usually the first and best signal. If `w3wp.exe` is the parent of `cmd.exe` or PowerShell, someone is running commands through the website.

```kql
DeviceProcessEvents
| where Timestamp > ago(14d)
| where InitiatingProcessFileName =~ "w3wp.exe"
| where FileName in~ ("cmd.exe", "powershell.exe", "pwsh.exe", "whoami.exe", "hostname.exe",
                      "net.exe", "ipconfig.exe", "certutil.exe", "curl.exe")
| project Timestamp, DeviceName, AccountName, FileName, ProcessCommandLine, InitiatingProcessCommandLine
| order by Timestamp desc
```

`AccountName` shows the app pool identity the attacker is running as, which tells you how much damage they can do. `ProcessCommandLine` shows what they actually typed.

The same table can catch the attacker going after the **machine keys**, just by looking for key-related words in any command line:

```kql
DeviceProcessEvents
| where Timestamp > ago(14d)
| where ProcessCommandLine has_any ("machineKey", "validationKey", "decryptionKey", "AutoGenKey")
| project Timestamp, DeviceName, AccountName, FileName, ProcessCommandLine, InitiatingProcessFileName
```

#### File: what did the web server write?

`w3wp.exe` writes files all the time when it compiles pages, but those go into the `Temporary ASP.NET Files` folder. A new `.aspx` or `.ashx` file anywhere else is a classic web shell sign.

```kql
DeviceFileEvents
| where Timestamp > ago(14d)
| where InitiatingProcessFileName =~ "w3wp.exe"
| where ActionType in ("FileCreated", "FileModified")
| where FileName endswith ".aspx" or FileName endswith ".ashx" or FileName endswith ".asmx"
     or FileName endswith ".ps1" or FileName endswith ".bat" or FileName endswith ".cmd"
| where FolderPath !contains "Temporary ASP.NET Files"
| project Timestamp, DeviceName, FolderPath, FileName, SHA256, InitiatingProcessCommandLine
```

The `SHA256` column is useful because you can check the hash against threat intel, or search for the same file on other servers.

#### Registry: what settings changed?

Attackers often weaken defences or set up persistence through the registry. A simple check is any registry change made by a process that the web server started:

```kql
DeviceRegistryEvents
| where Timestamp > ago(14d)
| where InitiatingProcessParentFileName =~ "w3wp.exe"
| where ActionType in ("RegistryValueSet", "RegistryKeyCreated")
| project Timestamp, DeviceName, RegistryKey, RegistryValueName, RegistryValueData,
          InitiatingProcessFileName, InitiatingProcessCommandLine
```

Keys under `Run`, `Services` or `Windows Defender\Exclusions` are the ones to look at first. The persistence section has a dedicated query for Defender exclusions.

#### Network: who did the web server talk to?

A web server mostly *receives* connections. Outbound connections from `w3wp.exe`, or from a shell it launched, to public IP addresses can mean the attacker is downloading tools or sending data out.

```kql
DeviceNetworkEvents
| where Timestamp > ago(14d)
| where InitiatingProcessFileName in~ ("w3wp.exe", "powershell.exe", "cmd.exe")
    or InitiatingProcessParentFileName =~ "w3wp.exe"
| where ActionType == "ConnectionSuccess" and RemoteIPType == "Public"
| summarize Connections = count(), FirstSeen = min(Timestamp), LastSeen = max(Timestamp)
    by DeviceName, InitiatingProcessFileName, RemoteIP, RemotePort, RemoteUrl
| order by Connections desc
```

Some web apps legitimately call external APIs, so expect noise. Once you know which destinations are normal, anything new stands out.

#### Putting it together

Each query gives you one piece of the story. In a real investigation you go back and forth between them, using the **device name and time** as the link:
1. **Process:** `w3wp.exe` launched PowerShell at 10:42.
2. **Network:** at 10:42, PowerShell connected to an unknown IP and downloaded a script.
3. **File:** at 10:43, a `.cmd` file appeared in the Startup folder.
4. **Registry:** at 10:43, a Defender exclusion was added for `C:\ProgramData\netsvc`.

That timeline turns "we got an alert" into "here's exactly what the attacker did", which is what the Respond step needs. The **device timeline** in the Defender portal shows the same events visually for a single machine.

---

## 7. Hunting for persistence

Patching doesn't mean you're done. **A patch doesn't remove an attacker who's already in.** They may have created scheduled tasks, dropped files in Startup, added Defender exclusions, or stolen machine keys. Below are the high-level hunts. The blog has the full detail.

### Scheduled tasks

*Purpose:* Find persistence reported after NemesIIS: scheduled tasks named `MicrosoftEdgeUpdateTask<4 hex>`, `WinComponent`, `WinUpdate` or `WinWatchdog`, or anything `schtasks /create` launched from a `w3wp.exe` process tree.

```kql
DeviceProcessEvents
| where Timestamp > ago(14d)
| where FileName =~ "schtasks.exe" and ProcessCommandLine has "/create"
| where ProcessCommandLine matches regex @"MicrosoftEdgeUpdateTask[0-9a-fA-F]{4}([^A-Za-z0-9]|$)"
    or ProcessCommandLine has_any ("WinComponent", "WinWatchdog", "winsvc.exe")
    or ProcessCommandLine contains "_svc.cmd"
    or (ProcessCommandLine has "WinUpdate" and InitiatingProcessParentFileName =~ "w3wp.exe")
    or InitiatingProcessParentFileName =~ "w3wp.exe"
    or InitiatingProcessFileName =~ "w3wp.exe"
| project Timestamp, DeviceId, DeviceName, ReportId, AccountName, ProcessCommandLine,
          InitiatingProcessFileName, InitiatingProcessCommandLine, InitiatingProcessParentFileName
```

The `MicrosoftEdgeUpdate` name is camouflage: at a glance it looks like a legit Edge updater task.

### Startup folder files

*Purpose:* Find `MicrosoftEdgeUpdate.cmd`, `<8 hex>_svc.cmd` and `WinComponent.lnk` dropped in a Startup folder.

```kql
DeviceFileEvents
| where Timestamp > ago(14d)
| where ActionType in ("FileCreated", "FileRenamed", "FileModified")
| where FolderPath has @"\Start Menu\Programs\Startup\"
| where FileName in~ ("MicrosoftEdgeUpdate.cmd", "WinComponent.lnk")
    or FileName matches regex @"^[0-9a-fA-F]{8}_svc\.cmd$"
| project Timestamp, DeviceId, DeviceName, ReportId, FolderPath, FileName, SHA256,
          InitiatingProcessFileName, InitiatingProcessCommandLine
```

### Defender exclusions

*Purpose:* Find Defender Antivirus exclusions added by command line (`Add-MpPreference` / `Set-MpPreference`) or written straight to the registry. `C:\ProgramData\netsvc` is a **crypto-miner folder** that a miner script tried to exclude.

There are two queries because the command-line one misses **encoded PowerShell and WMI**. The registry query catches those, since however the exclusion gets added, it ends up in the registry.

Rule 1, command line:

```kql
DeviceProcessEvents
| where Timestamp > ago(14d)
| where ProcessCommandLine has_any ("Add-MpPreference", "Set-MpPreference")
    and ProcessCommandLine has_any ("ExclusionPath", "ExclusionProcess", "ExclusionExtension")
| extend NetsvcExclusion = ProcessCommandLine has @"ProgramData\netsvc"
| project Timestamp, DeviceId, DeviceName, ReportId, NetsvcExclusion, AccountName,
          ProcessCommandLine, InitiatingProcessFileName, InitiatingProcessParentFileName
```

Rule 2, registry:

```kql
DeviceRegistryEvents
| where Timestamp > ago(14d)
| where ActionType == "RegistryValueSet"
| where RegistryKey has @"\Windows Defender\Exclusions\" and not(RegistryKey has @"\Policies\")
| extend NetsvcExclusion = RegistryValueName has "netsvc"
| project Timestamp, DeviceId, DeviceName, ReportId, NetsvcExclusion, RegistryKey, RegistryValueName,
          InitiatingProcessFileName, InitiatingProcessCommandLine
```

> **Protect tie-in:** with **tamper protection** on, Defender can block these exclusion changes in the first place.

---

## 8. Hunting with IOCs from threat intel

IOCs come from threat intelligence: vendors who investigated real intrusions and published what they saw. Here, the hashes and network indicators come from **Huntress's IOC CSV (Dec 10)** plus IP addresses published by **Field Effect (Dec 9–10)**.

> The values below are copied from my notes, which came from the blog. I haven't independently re-verified each hash or IP. Before using them, pull the latest lists from the source, because IPs in particular go stale fast.

### File hashes

*Purpose:* Find SHA-256 hashes from the Huntress IOC list in file, process or image-load events.

```kql
let IocHashes = dynamic([
  "0d3f761873a729132988c52770e8aa379724e582bf37fc917c07e05bed1a7fa3",
  "1a7e72ba208a6bf250530ff5b7796fda7aa23fb7db9ddcde0f894675b48529c0",
  "1e2d3265e4b6eb47f79a5b0aa7c81e809aece78f302b328054dce44be4e11e96",
  "29034afdc04c9ba19b0c14c4f62ac3adecebd161366f4dcb511f170b47bc4faa",
  "30f1d6969e87afd2412be26dcd1bf2327345a76f718c40bddd5691f6123d28a2",
  "3759c83512fb5e5012177285393a5ddcc3b221ca426373da997d5dd7dc029adb",
  "5ca0e85ccae777ee3e0ffcf3588bc7fe03229753f4e9e49331426ef7a28c1257",
  "7ae476e5512cfc5a1b8e43047ffd4e9d04b0e5d4ba80db5e1c0f3c99f655ebfe",
  "904f2ba6d5a4d7d1987170f87d21b6d8c2cb32dc17bb2a3576e168ea2fd6dbb9",
  "90a17fd47fe1042cd86ae32fba8d9a5ccdef6162578d9c384fe534112700fb64",
  "92e0ef107b8f1091b57d552075417d246cb2ece5abef48c85da58d63c4bb7bbd",
  "99d8cac47b4375cc521d625fdbb3ef80dd735fb0b698c79b5d43dac1fb974820",
  "9a8e9d587b570d4074f1c8317b163aa8d0c566efd88f294d9d85bc7776352a28",
  "9b37d451a5ff56a337a5398713326e98b07f70c672e3a1fd642dfc68a016d97b",
  "a07b4c8cb8c9703ea2a93e02f8e37c18b2c1ded8a01c35061abc8aafd6749636",
  "a50d9954c0a50e5804065a8165b18571048160200249766bfa2f75d03c8cb6d0",
  "f004643fe2538eae4051661e0a567498d46c81c934bf0e0a8ea2ed454e39cc41"
]);
union
  (DeviceFileEvents
    | where Timestamp > ago(30d)
    | where SHA256 in (IocHashes)
    | extend Source = "File"),
  (DeviceProcessEvents
    | where Timestamp > ago(30d)
    | where SHA256 in (IocHashes) or InitiatingProcessSHA256 in (IocHashes)
    | extend Source = "Process"),
  (DeviceImageLoadEvents
    | where Timestamp > ago(30d)
    | where SHA256 in (IocHashes)
    | extend Source = "ImageLoad")
| project Timestamp, DeviceId, DeviceName, ReportId, Source, ActionType, FolderPath, FileName,
          SHA256, ProcessCommandLine, InitiatingProcessFileName, InitiatingProcessCommandLine
```

### IPs and domains

*Purpose:* Find network connections to or from known-bad IPs and domains. Some IPs are **exploit sources**, so **inbound** hits count too, not just outbound callbacks.

```kql
let IocIPs = dynamic([
  // Huntress
  "129.226.91.205", "38.102.85.181", "45.39.198.18", "149.104.111.71", "104.243.43.115",
  "149.56.17.168", "132.243.175.158", "134.255.225.217", "180.71.194.241", "38.242.137.130",
  "59.96.60.100",
  // Field Effect (December 9-10, 2026)
  "23.166.88.6", "38.114.120.119", "45.248.9.172", "45.86.68.64", "179.43.175.22"
]);
let IocDomains = dynamic([
  "c05.45-39-198-18.sslip.io",
  "kaquanhao.oss-cn-hongkong.aliyuncs.com",
  "td-pool-01.f1push-eino.workers.dev",
  "pub-9156483da38d45109355f96a7ae12cc1.r2.dev",
  "179.43.175.22.nip.io",
  "888317.xyz",
  "gulf.moneroocean.stream"
]);
DeviceNetworkEvents
| where Timestamp > ago(30d)
| where RemoteIP in (IocIPs) or RemoteUrl has_any (IocDomains)
| project Timestamp, DeviceId, DeviceName, ReportId, ActionType, RemoteIP, RemotePort, RemoteUrl,
          InitiatingProcessFileName, InitiatingProcessCommandLine, InitiatingProcessParentFileName
```

One domain stands out: `gulf.moneroocean.stream` is a Monero mining pool. A lot of the early exploitation was opportunistic crypto mining. Other actors went after **machine keys** and credentials, which is more dangerous, and that's why the next section matters.

---

## 9. Respond: isolate, clean up, rotate keys

Once something is found, the response goes roughly like this:

1. **Isolate first.** If triage shows high-severity findings, isolate the server in Defender for Endpoint *before* rebooting or cleaning it.
2. **Automate carefully.** Once a custom detection rule is trusted (low false positives), attach a **response action** such as device isolation. Defender XDR's **automatic attack disruption** can also isolate devices on its own during an active attack.
3. **Preserve evidence before cleanup.** Keep these:
   - IIS and HTTPERR logs
   - `C:\Windows\Temp\o_*.txt` files
   - The `Temporary ASP.NET Files` folder
   - WAF and reverse-proxy logs, which often capture the full request
4. **Rotate the ASP.NET machine keys.**

That last step is the subtle one, because it's natural to ask why keys need rotating if the server is already patched. Attackers actively hunted for `machineKey` values in config, in the registry and in memory. With a stolen **validationKey and decryptionKey**, an attacker can **forge ViewState and authentication cookies** and get code execution again, **even on a patched server**. The patch closes the door, but stolen keys are a copy of the key to the door.

How to do it:
- Rotate **after** patching and restarting.
- Then restart IIS or recycle the app pools. Users will have to sign in again.
- In a web farm, every node must share the same new key.
- For Exchange, SharePoint and similar products, follow the vendor's own key-rotation procedure.

---

## 10. Questions I'm still thinking about

A few things are still on my mind.

1. **Containers and Kubernetes.** If the vulnerable app ran in Windows containers on Kubernetes, what does hunting look like? Probably a mix of Defender for Endpoint on the nodes, Defender for Containers / Defender for Cloud for image vulnerability scanning, and Kubernetes audit logs. Also, the "patch" becomes *rebuild the image and redeploy*. *To research.*

2. **Vulnerable third-party dependencies (the Log4j case).** This is the one that worries me most. Defender Vulnerability Management works by matching the software it recognizes on a device against known CVEs. That works well for products like .NET Framework here. But when the bug is in a **library buried inside someone else's product**, TVM may not flag anything until that vendor confirms they use it and publishes an advisory. Until then, the vulnerable code can be sitting on your servers with no CVE pointing at it. So the posture question becomes: **where does this library exist, so we know what to fix?**
   - **Know what's inside your software.** SBOMs (software bills of materials) from vendors, and from your own builds, list the libraries each product contains. When a library CVE lands, you can match it straight away instead of waiting on each vendor.
   - **Scan the disk for the library.** The library usually leaves files behind, like `log4j-core-*.jar` in 2021. But `DeviceFileEvents` isn't the right tool for this: it only records file *changes* within the retention window, so a file created months ago and never touched won't show up. To find files that already exist, you need something that actually looks at the disk:
     - A script run across devices, for example through Live Response or an Intune remediation script.
     - Defender Vulnerability Management's own scanning, where it supports it. For Log4Shell, Microsoft added file-based discovery of the library as a special response, but that can't be counted on for every library.
     - `DeviceTvmSoftwareEvidenceBeta`, which shows the disk paths where TVM found software it *does* recognize. That helps when the vulnerable product is known but you need to find every copy.
   - **Check where it's actually running.** A library that's loaded is a bigger priority than one sitting unused on disk. But the event tables have the same catch as `DeviceFileEvents`: `DeviceProcessEvents` and `DeviceImageLoadEvents` record the moment a process *starts* or a module *loads*. A service running since before the retention window won't show up unless it restarts. `DeviceImageLoadEvents` also only covers modules Windows loads (DLLs, .NET assemblies), so a Java `.jar` never appears there. To see what's running right now, whatever its age, use **Live Response** or a script to list the running processes and their loaded modules.
   - **Event tables vs snapshot tables.** The event tables (`DeviceFileEvents`, `DeviceProcessEvents`, `DeviceImageLoadEvents`) answer "what changed or started recently?", which is useful for spotting a newly deployed vulnerable version or confirming a patch replaced the file. The snapshot tables (`DeviceTvmSoftwareInventory`, `DeviceTvmSoftwareEvidenceBeta`) and live checks answer "what's there now?", and that's what posture needs.
   - **Then prioritize as usual.** Once you know where the library is, combine it with internet-facing status, critical assets and Exposure Management to decide what to fix first.

   Log4Shell (2021) is the classic case to study: how long vendor advisories took, and how teams built their own inventory of the library before the CVE mappings caught up.

3. **Interpreted languages (Python, Node.js, PHP).** The source is on disk, so an attacker with write access can simply **edit the code**. File-integrity hunting (`DeviceFileEvents` on app folders) becomes important. NemesIIS has a similar flavour: attackers probed app directories for **write access**.

4. **Data retention.** Advanced Hunting keeps **30 days** of Defender data by default. What if new IOCs come out on day 31?
   - Microsoft now gives **90 days** for supported tables to eligible E5 / Defender Suite customers, as of Nov 15, 2026.
   - For longer than that, **stream Defender data into Microsoft Sentinel** (Analytics tier, plus the Data Lake tier for up to 12 years), or use the Streaming API.
   - This is exactly why retention matters: **threat intel arrives late, and the data has to still be there when it does.**

---

## 11. References

- Thomas Marcussen: [NemesIIS (CVE-2026-142748): Patch and Hunt with Defender](https://blog.thomasmarcussen.com/nemesiis-cve-2026-142748-patch-hunt-defender-powershell/) (main source for queries, patching, key rotation)
- Huntress: [Exploitation of NemesIIS Targets IIS Servers Running ASP.NET](https://huntress.com/blog/nemesiis-exploitation-iis-aspnet)
- Field Effect: [NemesIIS: How the campaign evolved](https://fieldeffect.com/blog/nemesiis-how-the-campaign-evolved)
- Acronis TRU: [NemesIIS: 48 hours in](https://www.acronis.com/tru/posts/nemesiis-48-hours-in-who-is-exploiting-cve-2026-142748-and-what-they-want/)
- N-able: [NemesIIS: what we're seeing in the wild](https://n-able.com/blog/nemesiis-what-were-seeing-in-the-wild-what-we-did-and-are-doing-about-it)
- Aikido: [NemesIIS affected versions and how to fix it](https://aikido.dev/blog/nemesiis)
- Indusface: [NemesIIS: Unauthenticated RCE in ASP.NET](https://www.indusface.com/blog/nemesiis-cve-2026-142748-unauthenticated-rce/)
- Dark Reading: [NemesIIS exploitation surges as attackers hunt for ASP.NET keys](https://darkreading.com/vulnerabilities-threats/nemesiis-exploitation-surges-attackers-asp-net-keys)
- CVSS vector source: [cipherssecurity CVE-2026-142748](https://cipherssecurity.com/cve/CVE-2026-142748/)
- SailPoint: [NemesIIS: the patch closes the door, your credentials decide the damage](https://sailpoint.com/blog/nemesiis-cve-2026-142748-credentials-blast-radius)
- Microsoft Learn: [Overview of attack paths (Exposure Management)](https://learn.microsoft.com/security-exposure-management/work-attack-paths-overview)
- Microsoft Learn: [Identify attack paths and choke points](https://learn.microsoft.com/en-us/training/modules/identify-security-risks-posture-management/4-identify-attack-paths-choke-points)
- Microsoft Learn: [Advanced hunting overview: extend data retention](https://learn.microsoft.com/defender-xdr/advanced-hunting-overview#extend-data-retention)
- Microsoft Learn: [Manage tables, tiers, and retention in Sentinel](https://learn.microsoft.com/azure/sentinel/manage-table-tiers-retention)
- Microsoft Learn: [Microsoft Defender Antivirus in Windows overview](https://learn.microsoft.com/defender-endpoint/microsoft-defender-antivirus-windows)
