# HomeSecurityLab
A self-hosted SOC lab simulating and detecting real attack techniques using Wazuh, Kali Linux, and isolated VMs.

## Overview
A home SOC lab where I simulate common attacks (port scans, brute-force logins, credential abuse) against monitored endpoints and detect them with the Wazuh SIEM. Built to practice detection, alert triage, and incident response in an isolated virtual network.
## Architecture
*(diagram planned — see Next Steps)*
## Setup
### Hypervisor
- VMware Workstation Pro 26H1 (free for personal use)
- Host: ThinkPad P15 Gen 2, 48GB RAM, 2TB storage

### Network
- Lab network: VMnet1 (host-only), subnet `192.168.61.0/24`
- Lab network: VMnet1 (host-only), subnet `192.168.61.0/24`, no DHCP, static IPs
- Isolates lab VMs from the home network and internet
- Windows host has static IP `192.168.61.1` on this adapter for SSH and dashboard access
- Each lab VM also has a second NAT adapter for internet access (package installs, agent download), kept separate from the lab network
- Windows-Endpoint: Ethernet0 on VMnet1 (`192.168.61.40`, no gateway), Ethernet1 on NAT
### VMs
| VM | OS | Purpose | IP (VMnet1) | Specs |
|---|---|---|---|---|
| Wazuh-Manager | Ubuntu Server 24.04.5 LTS | SIEM (manager + indexer + dashboard) | 192.168.61.10 | 8GB RAM, 2 vCPU, 60GB disk |
| Windows-Endpoint | Windows 11 Pro | Monitored endpoint | 192.168.61.40 | 6GB RAM, 2 vCPU, 64GB disk |

### Wazuh Installation
- Installed using Wazuh's all-in-one install script (`wazuh-install.sh -a`), v4.9
- Dashboard accessible at `https://192.168.61.10`
- SSH access configured for remote administration (`ssh zaki@192.168.61.10`)

**Login page:**
<img width="1913" height="911" alt="image" src="https://github.com/user-attachments/assets/1cbfbb7e-743f-4c18-9268-7137b85aa7ca" />


**Dashboard home:**
<img width="1915" height="912" alt="image" src="https://github.com/user-attachments/assets/9d07376a-58c1-441b-aea3-6ac1709b083c" />

### Wazuh Agent (Windows Endpoint)
- Wazuh agent v4.9.2 installed on `WIN11-ENDPOINT` and enrolled against manager `192.168.61.10`
- OpenSSH Server enabled for remote administration (also a target for the brute-force scenario)
- Clean snapshot kept to revert the VM after attacks

**Agent status (Active):**
<img width="1917" height="903" alt="image" src="https://github.com/user-attachments/assets/82a42df9-ac68-4873-91bb-df727c7813ac" />

## Troubleshooting
| Problem | Cause | Fix |
|---|---|---|
| Host adapter VMnet1 stuck on `169.254.x.x` | No DHCP on the host-only network | Set a static IP `192.168.61.1` on the adapter |
| SSH to Windows VM timed out | OpenSSH firewall rule covered only the Private profile; the isolated adapter is classed Public | `Set-NetFirewallRule -Name OpenSSH-Server-In-TCP -Profile Any` |
| OpenSSH install failed with "file already exists" | Leftover servicing state in the Windows component store | `DISM /Online /Cleanup-Image /RestoreHealth`, then retry |
| Wazuh root volume only ~29GB of 60GB disk | Ubuntu installer's default LVM sizing | `lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv` |

## Detection Scenarios

### Scenario 1: SSH Brute-Force Attack (Hydra)

**Objective**
Test whether Wazuh can detect a password brute-force attempt against the Windows endpoint's SSH service.

**Attack**
From Kali (192.168.61.20), generated a small password wordlist and ran Hydra against the Windows-Endpoint's OpenSSH service (192.168.61.40):

```bash
echo -e "password\n123456\nadmin\nletmein\nqwerty" > ~/pw.txt
hydra -l zaki -P ~/pw.txt ssh://192.168.61.40
```
<img width="962" height="253" alt="image" src="https://github.com/user-attachments/assets/094afcb8-6d50-4b07-ba7a-036d778fd5b6" />


**Result**
Hydra completed its run against the single target: 0 of 5 passwords were valid (expected, as the wordlist was a small set of common guesses rather than the account's actual password).

**Detection**
Wazuh detected the attack. The dashboard showed 5 alerts, one per password attempt, all matching:

- **Rule ID:** 60122 — "Logon Failure - Unknown user or bad password"
- **Rule level:** 5
- **Source:** Windows Security Event Log, Event ID 4625
- Timestamps aligned precisely with the Hydra run window.

<img width="1901" height="262" alt="image" src="https://github.com/user-attachments/assets/1e086583-16f2-47b3-a4cd-c376e15ff32b" />


Each alert corresponds one-to-one with a failed SSH authentication attempt, confirming Wazuh's Windows agent is correctly monitoring the Security Event Log for logon failures.

**Finding**
Two things stood out when looking at the alerts closely:

1. **No single "brute-force" alert.** Wazuh logged 5 separate alerts — one per failed login — instead of grouping them into one "multiple failed logins" alert. Out of the box, Wazuh doesn't automatically connect repeated failures together as a pattern; that would require a custom rule.

2. **No source IP in the alert.** I expected to see the attacker's IP (192.168.61.20) in the Wazuh alert, but it wasn't there. After digging in, I found out why: OpenSSH on Windows doesn't fully integrate with Windows' built-in Security logging. When someone tries to log in over SSH, OpenSSH only passes the username and password to Windows to check — not the network details. So Windows logs that someone failed to log in, but has no record of where the attempt came from.

**Next Step**
The Windows Security log doesn't capture source IP for SSH failures — OpenSSH keeps that information in its own separate log instead. The plan is to handle this with a Python log analyzer: it will pull the source IP from OpenSSH's log and correlate it with the matching failed-login alert from Wazuh, so there's still one central place (Wazuh) to monitor, instead of needing to check two separate logs manually.

### Scenario 2: RDP Brute-Force Attack (Hydra)

**Objective**
Test whether Wazuh can detect a brute-force attempt against RDP, and see if it captures the attacker's IP this time (unlike Scenario 1).

**Setup**
Enabled Remote Desktop on Windows-Endpoint, turned off Network Level Authentication (lab only — never do this on a real machine), and opened the firewall for RDP. Confirmed port 3389 was open with:

```bash
nmap -p 3389 192.168.61.40
```

<img width="623" height="157" alt="image" src="https://github.com/user-attachments/assets/f9b6a69a-6d5d-4c16-9dfc-090c78400e6f" />


**Attack**
Ran Hydra from Kali against RDP, same password list as before:

```bash
printf "password\n123456\nadmin\nletmein\nqwerty\n" > ~/pw.txt
hydra -l zaki -P ~/pw.txt rdp://192.168.61.40
```

<img width="970" height="242" alt="image" src="https://github.com/user-attachments/assets/94c372fc-fce3-4ae0-8f32-5510b341ba0b" />


**Result**
All 5 passwords failed, as expected.

**Detection**
Wazuh picked it up — 6 alerts showed up, one more than the 5 passwords tried. All matched:

- **Rule ID:** 60122 — "Logon Failure - Unknown user or bad password"
- **Rule level:** 5
- **Source:** Windows Security Event Log, Event ID 4625

<img width="1886" height="302" alt="image" src="https://github.com/user-attachments/assets/fe63929a-e789-419a-9fc2-3b026bbda1d4" />


The extra alert is likely from RDP's connection/handshake process, not a 1:1 match with each password like SSH was.

**Finding**
This time, the source IP actually showed up in the alert — `192.168.61.20`, the Kali box. This is different from Scenario 1, where the SSH failures had no IP at all.

<img width="952" height="267" alt="image" src="https://github.com/user-attachments/assets/8316b8e6-9ab1-48d0-93de-e3afe27651b5" />

The reason: RDP is a real network logon type in Windows (logon type 3), so Windows' own Security auditing is built to track where the connection came from. SSH doesn't work that way — it just hands a username/password to Windows to check, with no network details attached. So RDP gives full attacker info out of the box, while SSH needs an extra step (the planned Python analyzer) to get the same info.

## Lessons Learned

- Not every login method logs the same way — RDP auditing captured the attacker's source IP out of the box, but SSH on Windows didn't, because of how OpenSSH hands authentication off to Windows' native auditing.
- Wazuh logs each failed login as its own separate alert. It doesn't automatically group repeated failures from the same source into one "brute-force" alert — that takes a custom rule or separate correlation logic.
- Default detection coverage has gaps worth checking, not assuming — a basic Nmap scan against the Windows endpoint produced no alert at all, since the host-based agent only reads logs and a SYN scan never completes a full connection.

## Next Steps

- Build a Python log analyzer that correlates failed-login alerts across Wazuh (Windows) and auth.log (Linux), flags brute-force patterns by source IP and time window, and surfaces the MITRE ATT&CK technique for each finding.
- Add a second target VM (Ubuntu + DVWA) to test web application attacks.
- Look into Sysmon or Windows Firewall logging to catch the Nmap scan gap found above.

**Takeaway**
Not every login method logs the same way. RDP auditing is more complete by default than SSH, at least on Windows.
