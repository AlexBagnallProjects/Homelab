# Homelab

<p align="center">
  <img src="homelab-diagram.png" alt="Homelab topology diagram" width="900">
</p>

## Overview

| Part | Purpose |
|---|---|
| **Home network** | Everyday network on UniFi routing, switching, and wireless |
| **Homelab** | Segmented lab behind its own OPNsense firewall, with a three-node Proxmox cluster and two HP 2530 switches |
| **Cisco lab** | CCNA practice environment on its own VLAN on the home network |

## Segmentation

The homelab is double-NATed from the home network. A UniFi Router/Firewall port on the lab VLAN connects to the OPNsense WAN port, so a mistake in the lab won't take down the home network.

## Homelab network

| VLAN | Name | Purpose |
|---|---|---|
| 22 | MGMT | Hypervisors and switch management |
| 33 | SERVERS | Domain controller, DNS, and services |
| 44 | WORKSTATIONS | Domain-joined clients |
| 66 | Test | Test virtual machines |

- **Firewall:** OPNsense in router-on-a-stick mode, with one VLAN interface per lab VLAN.
- **Firewall to switch:** a VLAN trunk to the first HP 2530, so several VLANs share one link.
- **Proxmox cluster:** three nodes on trunk ports, VLAN-aware, so virtual machines can sit on any VLAN over the same network interfaces.
- **Switch to switch:** a trunk from Lab Switch 1 to Lab Switch 2, the lab IDF. Lab Switch 2 serves the lab computers and hosts the Proxmox Backup Server.

## Cisco lab

The UniFi Router/Firewall connects to a Cisco 3945 ISR G2 through static routes. The Cisco lab sits on its own VLAN. It isn't isolated from the home network the way the homelab is, because it's a CCNA study environment.

## Projects

- [Active Directory and DNS](projects/ad-dns/) — domain controller with AD-integrated DNS, conditional forwarding through Pi-hole, and a domain-joined client.
