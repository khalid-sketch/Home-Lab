# Home Lab — Windows Attack & Detection Walkthrough

A hands-on cybersecurity home lab documenting a full attack chain against a
Windows target from a Kali Linux attacker machine — and, just as importantly,
the **detection artifacts and defensive lessons** left behind at each stage.

The goal of this project is not "how to hack a box." It is to understand, from
both sides of the keyboard, how an intrusion actually looks: what an attacker
does, what noise it generates, and what a defender (SOC / Blue Team) should be
watching for in the logs.

> ⚠️ **Scope & ethics:** Everything here was performed in an isolated, private
> VMware lab on machines I own (`192.168.200.0/24`, no internet exposure). These
> techniques are documented for defensive education only. Never test systems you
> do not own or have explicit written authorization to assess.

---

## Lab Environment

| Role | OS | IP Address | Notes |
|------|-----|------------|-------|
| Attacker | Kali Linux | `192.168.200.128` | Offensive tooling |
| Target | Windows 10/11 | `192.168.200.130` | Hostname `DESKTOP-HS7CKT5`, local user `khalid` |
| Network | VMware host-only | `192.168.200.0/24` | Isolated, no outbound internet |

---

## Attack Chain Overview

The engagement followed a realistic kill-chain, mapped to MITRE ATT&CK tactics:

| Phase | Tactic (ATT&CK) | What happened |
|-------|-----------------|----------------|
| 1. Reconnaissance | Discovery (TA0007) | Service/port enumeration of the target |
| 2. Credential Access | Credential Access (TA0006) | Online password guessing against RDP |
| 3. Initial Access | Initial Access (TA0001) | Interactive RDP logon with valid credentials |
| 4. Defense Evasion | Defense Evasion (TA0005) | Disabling endpoint protection |
| 5. Payload Build & Delivery | Execution (TA0002) | Staging and transferring an implant |
| 6. Command & Control | Command and Control (TA0011) | Listener awaiting the reverse connection |
| 7. Persistence | Persistence (TA0003) | Registry Run-key autostart |
| 8. Detection | — (Blue Team) | Reviewing the trail in Windows Event Logs |

---

## Phase 1 — Reconnaissance

A service-version scan of the target revealed several exposed Windows services.
The key finding was **RDP (TCP 3389, `ms-wbt-server`)** open and reachable,
alongside the usual SMB/NetBIOS/RPC ports (135, 139, 445).

RDP exposed to the network is a common real-world foothold, so it became the
focus of the next phase.

![Nmap service scan](images/01-nmap-service-scan.png)

**Why it matters:** An open, internet- or network-reachable RDP port is one of
the most frequently abused entry points in real ransomware intrusions.

---

## Phase 2 — Credential Access

With RDP confirmed open, the next step tested whether the account was protected
by a weak password. An online password-guessing attack against the RDP service
succeeded against a trivially weak credential for the user `khalid`.

![RDP credential attack](images/02-rdp-credential-attack.png)

**Why it matters:** Weak passwords plus exposed RDP equals instant compromise.
No exploit, no malware — just a guessable password.

---

## Phase 3 — Initial Access

Using the recovered credentials, an interactive RDP session was established to
the Windows desktop — full graphical access as the logged-on user.

![RDP session access](images/03-rdp-session-access.png)

**Why it matters:** At this point the attacker is operating as a legitimate
user. Activity from here blends into normal user behavior unless deeper
monitoring is in place.

---

## Phase 4 — Defense Evasion

Before deploying any payload, the attacker attempted to blind the endpoint by
disabling multiple layers of Microsoft Defender (real-time monitoring, behavior
monitoring, on-access protection, and script scanning) via PowerShell.

![Defender protections disabled](images/04-defender-disabled.png)

**Why it matters:** Tampering with security tooling is a strong, high-fidelity
signal. Legitimate users rarely disable Defender. This action should trigger an
alert on its own (see Phase 8).

---

## Phase 5 — Payload Build & Delivery

An implant was generated on the Kali machine (named `svchost32.exe` to
masquerade as a legitimate Windows process), hosted over a simple local HTTP
server, and pulled onto the target into a system directory.

![Payload generation](images/06-payload-generation.png)
![Payload hosting](images/07-payload-hosting.png)
![Payload delivery to target](images/08-payload-delivery.png)

**Why it matters:**
- **Masquerading** (`svchost32.exe` vs. the real `svchost.exe`) is a classic
  evasion trick — defenders should flag look-alike process names.
- A binary **written into `C:\Windows\System32`** by a user process, and an
  outbound download via `Invoke-WebRequest`, are both detectable behaviors.

---

## Phase 6 — Command & Control

A listener was started on the attacker machine (`LHOST 192.168.200.128`,
`LPORT 4444`) to receive the reverse connection from the implant.

![C2 handler / listener](images/05-handler-listener.png)

**Why it matters:** Outbound connections to an unusual internal host on a
non-standard port (4444 is a well-known default) are prime hunting ground for
network detection.

---

## Phase 7 — Persistence

To survive reboots, a **Registry Run key** was added under
`HKCU\...\CurrentVersion\Run`, disguised as `WindowsUpdate` and pointing at the
planted `svchost32.exe`.

![Registry Run-key persistence](images/09-registry-persistence.png)

**Why it matters:** Run keys are one of the most common persistence mechanisms.
A new autostart entry — especially one with a legitimate-sounding name pointing
at an unusual binary — is a core detection use case.

---

## Phase 8 — Detection (Blue Team View)

This is the most valuable part of the lab: **every action above left a trace.**
Reviewing the Windows Event Logs reconstructs the attack.

### Defender tampering — Event ID 5001

The Defender operational log recorded that **real-time protection was disabled**,
directly corresponding to Phase 4.

![Defender Event ID 5001](images/10-defender-event-5001.png)

### PowerShell Script Block Logging — Event ID 4104

PowerShell script-block logging captured the commands executed on the host —
the single highest-value Windows log source for catching this kind of activity.

![PowerShell 4104 script-block logging](images/11-powershell-4104-logging.png)

---

## Detection & Mitigation Summary

| Attacker action | Detection opportunity | Mitigation |
|-----------------|----------------------|------------|
| RDP exposed | External/internal port monitoring | Restrict RDP; use VPN + MFA; disable if unused |
| Password guessing | Event ID 4625 (failed logons) spike, then 4624 | Account lockout, strong passwords, MFA |
| RDP logon | Event ID 4624 (Type 10), unusual source/hours | Conditional access, geo/time baselining |
| Defender disabled | **Event ID 5001**, Defender tamper alerts | Tamper Protection ON; restrict admin rights |
| Payload dropped | Binary in System32, look-alike name | AppLocker/WDAC, EDR, file-integrity monitoring |
| Payload download | `Invoke-WebRequest` in **4104** logs | PowerShell logging + egress filtering |
| C2 on port 4444 | Network connection logs, Sysmon Event ID 3 | Egress firewall, IDS signatures |
| Run-key persistence | Registry autorun monitoring, Sysmon Event ID 13 | Autostart auditing, least privilege |

---

## Key Takeaways

- **Weak credentials + exposed RDP** remain one of the fastest paths to full
  compromise — no advanced exploitation required.
- **Disabling security tooling is loud.** Defender's own logs (5001) and
  Tamper Protection make this one of the easiest wins for defenders.
- **PowerShell Script Block Logging (4104)** is indispensable. Enable it
  everywhere — it turns "invisible" attacker activity into a readable transcript.
- Detection is about **layering**: no single log tells the whole story, but
  logon events + Defender events + PowerShell logging + registry/process
  monitoring together reconstruct the entire intrusion.

---

## Tools & Techniques Referenced

**Offensive (Kali):** Nmap, Hydra, FreeRDP, Metasploit Framework (msfconsole,
msfvenom), Python HTTP server.
**Target (Windows):** PowerShell, Registry, Microsoft Defender, Windows Event
Viewer.
**Frameworks:** MITRE ATT&CK.

---

## Disclaimer

This lab was conducted entirely within an isolated, privately owned virtual
environment for educational and defensive-research purposes. It contains no
working exploit code or step-by-step attack commands. Do not apply these
techniques against any system you do not own or lack explicit authorization to
test. The author assumes no liability for misuse.

---

*Built and documented by [khalid-sketch](https://github.com/khalid-sketch) as a
personal cybersecurity learning project.*
