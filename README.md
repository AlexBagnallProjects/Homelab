# Homelab

Network topology for a home setup in three parts: a home network, a segmented homelab, and a Cisco practice lab.

![Homelab topology](homelab-diagram.png)

## Overview

- **Home network:** the everyday network, built on UniFi routing, switching, and wireless.
- **Homelab:** a segmented lab behind its own OPNsense firewall, with a three-node Proxmox cluster and two HP 2530 switches.
- **Cisco lab:** a CCNA practice environment on its own VLAN on the home network.

## Segmentation

The homelab is double-NATed from the home network. A port on the UniFi Router/Firewall is assigned to the lab VLAN and connects to the WAN port of the OPNsense firewall. The lab stays separate, so a mistake while experimenting in the lab won't take down the home network.

## Homelab network

- **Firewall (OPNsense):** router-on-a-stick, with one VLAN interface for each lab VLAN: 22 (MGMT), 33 (SERVERS), 44 (WORKSTATIONS), and 66 (Test).
- **Firewall-to-switch trunk:** OPNsense connects to the first HP 2530 over a VLAN trunk, so several VLANs share one physical link.
- **Proxmox cluster:** each of the three nodes connects to Lab Switch 1 over trunk ports and is VLAN-aware. Virtual machines can be placed on any VLAN while using the same physical network interfaces.
- **Switch-to-switch:** Lab Switch 1 links to Lab Switch 2 over a trunk. Lab Switch 2 is the lab IDF. It connects the lab computers and hosts the Proxmox Backup Server, which stores backups of the cluster.

## Cisco lab

The UniFi Router/Firewall connects to a Cisco 3945 ISR G2 through static routes. The Cisco lab sits on its own VLAN on the home network. It isn't separated from the home network the way the homelab is, because it's a study environment for the CCNA exam.
