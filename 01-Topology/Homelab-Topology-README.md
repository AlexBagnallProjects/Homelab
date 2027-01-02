# Homelab

![Homelab topology](lab-topology.svg)

## Overview

| Part | Purpose |
|---|---|
| **Firewall** | OPNsense on a 4-port appliance, routing and filtering every lab VLAN |
| **Switching** | Two HP 2530 24-port switches with VLAN trunks |
| **Virtualization** | Three-node Proxmox VE cluster |
| **Backup** | Proxmox Backup Server on a separate mini PC |
| **Active Directory** | Second domain controller on a Hyper-V host |

## Segmentation

The lab sits behind its own OPNsense firewall. Traffic between VLANs goes through the firewall, so a problem in one segment can't spread to the others without passing a rule.

## VLANs

| VLAN | Name | Purpose |
|---|---|---|
| 22 | Management | Hypervisors and switch management |
| 33 | Servers | Domain controllers, DNS, and services |
| 44 | Workstations | Domain-joined clients |
| 66 | Security range | Isolated test and security VMs |

## Links

- **OPNsense to Lab Switch 1:** 802.1Q trunk, so several VLANs share one link.
- **Lab Switch 1 to Proxmox nodes:** trunk ports, VLAN-aware, so VMs can sit on any VLAN over the same interfaces.
- **Lab Switch 1 to Lab Switch 2:** switch trunk.
- **Lab Switch 2 to backup and Hyper-V hosts:** trunk ports.

See the [OPNsense VLAN project](../03-OPNsense-VLANs/README.md), the [Proxmox backup project](../04-Proxmox-PBS/README.md), and the [domain controller project](../02-Domain-Controllers/README.md) for details.
