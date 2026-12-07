# Enterprise SOC Lab — Detecting Active Directory attacks

A personal project I built to learn the **defensive** side of security (SOC / detection) hands-on, not just in theory. The idea was simple: build a small enterprise network, run real attacks against it from a dedicated machine, and watch what my SIEM does — or does not — detect. Then improve the detections when they fall short.

Everything runs as virtual machines with VMware, connected by virtual networks. No pre-built appliance, no cloud: just a lab I built and broke myself.

>  Une version française de ce document (`README.md`) et du rapport (`docs/rapport-detaille.pdf`) est disponible dans ce dépôt.

---

## Why this project

I wanted to learn defensive security **in depth** by building and running the **full chain** of an incident myself: build the infrastructure → get attacked → detect → analyse → remediate. Running an attack tool is something many people can do. Understanding *why* a detection fires (or doesn't), and fixing it, is the real work of a SOC analyst — and that's what I wanted to dig into.

---

## Architecture

```mermaid
graph TD
    Host["Host PC / Admin"]
    FW["SDR-FW01<br/>OPNsense"]
    Host --- FW

    subgraph ENT["LAN-ENTERPRISE — 10.10.10.0/24"]
        DC["SDR-DC01<br/>Windows Server 2022<br/>AD DS — sabino.lab"]
        WS["SDR-WIN01<br/>Windows 11<br/>Employee workstation"]
    end

    subgraph SRV["LAN-SERVERS — 10.10.20.0/24 (isolated SOC)"]
        SOC["SDR-SOC01<br/>Wazuh 4.14"]
    end

    subgraph ATK["LAN-ATTACKER — 10.10.99.0/24"]
        KALI["SDR-KALI"]
    end

    FW --- ENT
    FW --- SRV
    FW --- ATK
    DC -. "agent + Sysmon" .-> SOC
    WS -. "agent + Sysmon" .-> SOC
```

Four zones behind OPNsense, default-deny policy. I deliberately **isolated the SOC** in its own zone: if an attacker compromises an endpoint, they must not be able to reach the log collector.

---

## The choices I made (and why)

- **VMware Workstation** over VirtualBox: more stable nested virtualisation and snapshots, and Workstation Pro is now free for personal use.
- **OPNsense** over pfSense: clearer interface for me, up to date, and it does the job for segmenting four zones.
- **Wazuh** as the SIEM: open-source, free, native Windows agents + Sysmon integration, and above all a built-in **MITRE ATT&CK mapping**, which matches how I reason.
- **A deliberately vulnerable service account** (`svc-sql` with an SPN): the realistic entry point for Kerberoasting.
- **Isolated SOC**: see the architecture — a defensive reflex I wanted to put into practice, not just know about.

---

## What I did, step by step

1. **Infrastructure & network** — OPNsense, 4 zones, DHCP, DNS, default-deny, isolated SOC.
2. **Active Directory** — `sabino.lab` domain, OU, users, an exploitable service account.
3. **SOC** — Wazuh (indexer / manager / dashboard), agents + Sysmon on the endpoints.
4. **Attacks → detection → remediation**, from Kali:
   - **Kerberoasting** (`T1558.003`)
   - **Lateral movement** via psexec (`T1021.002`)
   - **LSASS credential theft** (`T1003.001`)

---

## Detection engineering

I wrote **my own** Wazuh rules (see [`rules/local_rules.xml`](rules/local_rules.xml)) rather than relying on the native ones:

- **`100002`** — Kerberoasting: RC4 TGS (`0x17`) for a non-machine SPN.
- **`100003`** — read access to LSASS memory.

This is where I learned the most. My rule `100003` was firing on… the antivirus itself (`MsMpEng.exe`). Digging in, I understood why: my pattern `0x1010` was **not anchored**, so it also matched `0x101000` (Defender's legitimate access). I fixed it with anchoring `^...$` plus a whitelist of system processes. A classic mistake — but I wouldn't have caught it without testing for real.

Another key moment: when I tried to dump LSASS, it failed even with the antivirus off. My first assumption was "it's Defender's ASR rule". Going to find the evidence in the logs, I discovered it was actually **LSA Protection (PPL)** blocking at the OS level. I was wrong about the cause, and it was checking that fixed it. The lesson I keep: **don't conclude without the trace**.

---

## Problems I ran into (there were plenty)

- OPNsense install that failed because I removed the ISO too early.
- Wazuh crashing at install for lack of allocated memory.
- Sysmon not logging Event 10… because enabling a new event type requires a **reboot** (the kernel callback won't load live).
- A false positive that kept me busy, and taught me not to trust a rule until it's been properly tested.

---

## What I learned

- The concrete difference between **"detected"** and **"blocked"** — they're different layers.
- That **SAM/registry** and **LSASS/memory** are two distinct dump techniques, stopped by different controls.
- The importance of **tuning**: a rule that cries wolf all the time is a rule people end up ignoring.
- Defence in depth from the inside: OS (PPL) + EDR (Defender) + SIEM (Wazuh), each catching what the others miss.

---

## Repository layout

```
soc-homelab-active-directory/
├── README.md / README.en.md
├── docs/
│   ├── rapport-detaille.pdf      # full report (FR)
│   └── report-detailed-EN.pdf    # full report (EN)
├── rules/
│   └── local_rules.xml           # my custom Wazuh rules
├── config/
│   └── sysmon-processaccess-lsass.xml
└── screenshots/                  # evidence (secrets redacted)
```

---

## Limitations & what's next

Honestly, the project isn't "done" — a lab never is. What I plan to do next:
- finalise/validate rule `100003` (bind it to native rule `92900` if needed);
- move service accounts to **gMSA** and enable **SMB signing**;
- add AS-REP Roasting and a BloodHound attack-path map;
- continue with an **AI-based SOC assistant** (next project) built on this lab.

---

## An honest note

I used an AI **mainly to put my report in order**: organising, proofreading, cleaning up my notes. The lab, the attacks, the analysis and the technical decisions are my own — I'm the one who clicked, broke things, investigated and fixed them.

---

## Disclaimer

Isolated lab environment, for educational and defensive purposes. No real credentials, passwords or secrets are present in this repository (screenshots are redacted). Offensive techniques are used only to **validate the detections**.

---

*Di Ruggiero Sabino — a personal project built to learn defensive security in depth.*
