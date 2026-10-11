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
| Windows-Endpoint | Windows 11 Pro | Monitored endpoint | 192.168.61.40 | 6GB RAM, 2 vCPU, 64GB disk |

### Wazuh Installation
- Installed using Wazuh's all-in-one install script (`wazuh-install.sh -a`), v4.9
- Dashboard accessible at `https://192.168.61.10`
- SSH access configured for remote administration (`ssh zaki@192.168.61.10`)

**Login page:**
<img width="1913" height="911" alt="image" src="https://github.com/user-attachments/assets/1cbfbb7e-743f-4c18-9268-7137b85aa7ca" />


**Dashboard home:**
<img width="1915" height="912" alt="image" src="https://github.com/user-attachments/assets/9d07376a-58c1-441b-aea3-6ac1709b083c" />


## Detection Scenarios
_One subsection per attack — filled in as I complete each one._

### Scenario 1: [Attack name]
- **Attack:** what was run, command used
- **Screenshot:** attack execution
- **Detection:** Wazuh alert generated (rule ID, screenshot)
- **Response:** what an analyst would do next

## Lessons Learned
_Optional wrap-up once the lab is further along._
