# HomeSecurityLab
A self-hosted SOC lab simulating and detecting real attack techniques using Wazuh, Kali Linux, and isolated VMs.

## Overview
A home SOC lab where I simulate common attacks (port scans, brute-force logins, credential abuse) against monitored endpoints and detect them with the Wazuh SIEM. Built to practice detection, alert triage, and incident response in an isolated virtual network.
## Architecture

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

## Lessons Learned
_Optional wrap-up once the lab is further along._
