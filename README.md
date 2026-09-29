# HomeSecurityLab
A self-hosted SOC lab simulating and detecting real attack techniques using Wazuh, Kali Linux, and isolated VMs.

## Overview
_What this lab is, what it does, and why I built it._

## Architecture
_Diagram + brief explanation of the VMs and network layout._

## Setup
### Hypervisor
_VMware Workstation Pro version, host specs._

### Network
_Isolated network config, IP ranges, adapter types._

### VMs
| VM | OS | Purpose | Specs |
|---|---|---|---|
| Wazuh | Ubuntu Server | SIEM manager | 8GB RAM, 4 vCPU |
| Kali | Kali Linux | Attacker | 4GB RAM, 2 vCPU |
| Target | Metasploitable2 | Vulnerable target | 2GB RAM, 1 vCPU |
| Endpoint | Windows 10/11 | Monitored endpoint | 6GB RAM, 2 vCPU |

## Detection Scenarios
_One subsection per attack — filled in as I complete each one._

### Scenario 1: [Attack name]
- **Attack:** what was run, command used
- **Screenshot:** attack execution
- **Detection:** Wazuh alert generated (rule ID, screenshot)
- **Response:** what an analyst would do next

## Lessons Learned
_Optional wrap-up once the lab is further along._
