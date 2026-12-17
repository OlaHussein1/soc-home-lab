# SOC Home Lab: Detecting Active Directory Attacks with Wazuh

A hands-on blue team lab where I attack my own Windows Active Directory domain, detect the activity in a SIEM, and investigate each case the way a SOC analyst would.

> **Scope:** Everything here runs in an isolated home lab that I own (`awailab.local`). No techniques were run against systems I don't control.

---

## What this project shows

- Deploying and configuring a SIEM (**Wazuh**) from scratch
- Collecting Windows Security, **Sysmon**, and **PowerShell** logs from a domain controller
- Simulating real attacker techniques mapped to **MITRE ATT&CK**
- Writing and tuning **custom detection rules**
- Triage and **incident reports** written like real SOC tickets

## Lab architecture

```mermaid
flowchart LR
    K[Kali Linux<br/>attacker] -- attacks --> DC[Windows Server 2022<br/>DC: awailab.local<br/>Sysmon + Wazuh agent]
    DC -- logs over 1514/TCP --> W[Ubuntu 24.04 ARM<br/>Wazuh manager + indexer + dashboard]
    A[Me / analyst] -- HTTPS --> W
```

| Host | OS | Role |
|---|---|---|
| `DC01` | Windows Server 2022 | Domain controller for `awailab.local`, Sysmon, Wazuh agent |
| `wazuh` | Ubuntu Server 24.04 (ARM64) | Wazuh all-in-one (manager, indexer, dashboard) |
| `kali` | Kali Linux | Attacker machine |

Host: MacBook Pro M4 Pro (24 GB), Parallels Desktop, shared network.

## Detection coverage

| # | Technique | ATT&CK ID | Rule ID | Status | Report |
|---|---|---|---|---|---|
| 1 | Password spraying | T1110.003 | 100110 | ⬜ planned | |
| 2 | Kerberoasting | T1558.003 | 100100 | ⬜ planned | |
| 3 | Add user to privileged group | T1098 | 100120 | ⬜ planned | |
| 4 | PowerShell download cradle | T1059.001 / T1105 | 100130 | ⬜ planned | |
| 5 | Encoded PowerShell command | T1027 / T1059.001 | 100140 | ⬜ planned | |

*Status key: ⬜ planned · 🟨 detected, report in progress · ✅ detected + report done*

## Repo layout

```
docs/          step-by-step build guides
detections/    custom Wazuh rules (local_rules.xml)
incidents/     one investigation report per attack
screenshots/   alerts, dashboards, evidence
```

## Build guides

1. [Wazuh server setup](docs/01-wazuh-server-setup.md)
2. [Windows logging: audit policy, Sysmon, Wazuh agent](docs/02-windows-logging.md)
3. [Attack playbook](docs/03-attack-playbook.md)
4. [Writing and testing detections](docs/04-detections.md)

## Roadmap

- [ ] Wazuh server running, dashboard reachable
- [ ] DC01 agent connected, Sysmon + PowerShell logs flowing
- [ ] Attacks 1–5 executed and detected
- [ ] Incident report written for each
- [ ] Stretch: Atomic Red Team tests, Linux endpoint (Ubuntu) agent, Discord/Slack alert integration

## What I learned

*(Fill in as you go: what broke, what surprised you, what you'd tune in a real SOC.)*
