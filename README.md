# HomeSecurityLab
A self-hosted SOC lab simulating and detecting real attack techniques using Wazuh, Kali Linux, and isolated VMs.

## Overview
_What this lab is, what it does, and why I built it._

## Architecture

## Setup
### Hypervisor
- VMware Workstation Pro 26H1 (free for personal use)
- Host: ThinkPad P15 Gen 2, 48GB RAM, 2TB storage

### Network
- Lab network: VMnet1 (host-only), subnet `192.168.61.0/24`
- Isolates lab VMs from the home network/internet
- Windows host assigned static IP `192.168.61.1` on this adapter for SSH/dashboard access
- Each lab VM also has a secondary NAT-connected adapter for internet access (package installs/updates), kept separate from the isolated lab network

### VMs
| VM | OS | Purpose | IP (VMnet1) | Specs |
|---|---|---|---|---|
| Wazuh-Manager | Ubuntu Server 24.04.5 LTS | SIEM (manager + indexer + dashboard) | 192.168.61.10 | 8GB RAM, 2 vCPU, 60GB disk |

### Wazuh Installation
- Installed using Wazuh's all-in-one install script (`wazuh-install.sh -a`), v4.9
- Dashboard accessible at `https://192.168.61.10`
- SSH access configured for remote administration (`ssh zaki@192.168.61.10`)

**Login Page**
<img width="1915" height="906" alt="image" src="https://github.com/user-attachments/assets/a0cb7b84-bf86-4b33-90b9-fb8659eec813" />

**Dashboard**
<img width="1916" height="905" alt="image" src="https://github.com/user-attachments/assets/418ab575-84f4-426c-82a6-d3ff46cf30b3" />




## Detection Scenarios
_One subsection per attack — filled in as I complete each one._

### Scenario 1: [Attack name]
- **Attack:** what was run, command used
- **Screenshot:** attack execution
- **Detection:** Wazuh alert generated (rule ID, screenshot)
- **Response:** what an analyst would do next

## Lessons Learned
_Optional wrap-up once the lab is further along._
