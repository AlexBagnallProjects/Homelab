# UniFi Network Design and Review

Designed and reviewed a segmented home network on UniFi. The design separates admin access, home infrastructure, clients, IoT, guest Wi-Fi, and the lab, and limits what each zone can reach. The review found several gaps that I'm working through now.

**Status:** In progress. The design is in place. The changes listed below are planned or underway and aren't finished yet.

## Skills shown

- Network segmentation with VLANs and zone-based firewall policy
- Least-privilege design for management access
- Wi-Fi design with WPA2/WPA3 Enterprise and RADIUS
- Reviewing an existing configuration and writing down findings
- Planning changes that avoid outages

## Design goals

- Admin access limited to one management device.
- Home infrastructure kept apart from client devices.
- IoT and guest devices can reach the internet, but not internal networks.
- Lab traffic kept apart from home traffic.
- Every network has a clear purpose and a written owner.

## Network layout

Names and addresses below are placeholders. The real values are kept out of this repository.

| Network | Purpose | Reachable from | Internet |
|---|---|---|---|
| Management | Admin device only | Nothing, except the admin device itself | Limited |
| Infrastructure | Switches, access points, and gateway | Management (controller ports only) | Limited |
| Clients | Everyday devices | Internet and approved services | Yes |
| IoT | Smart devices | Internet only | Yes |
| Guest | Visitor Wi-Fi | Internet only | Yes |
| Lab | Lab experiments | Internet only | Yes |
| Unused ports | Parking for unused ports | Nothing. No DHCP | No |

## Zone policy

Zones group networks so firewall rules apply to each group at once.

- **Management:** can reach Infrastructure. Nothing else can reach it.
- **Infrastructure:** can reach the controller on the ports devices need to check in. It can't start connections into Management.
- **Clients, IoT, Guest, and Lab:** can reach the internet. None of them can reach Management or Infrastructure.
- **VPN:** limited to the services I need remotely, not the whole internal network.

## Wi-Fi

- **Enterprise network:** WPA2/WPA3 Enterprise with RADIUS, on its own VLAN. It shouldn't share a network with management.
- **Personal network:** WPA3 only, with clients on the clients network.
- **Guest network:** isolated from internal networks.

## Review findings

1. **Enterprise Wi-Fi was on the management network.** Wireless clients inherited management access. Planned fix: give it a separate network with no access to management.
2. **Management trusted everything.** Management could reach every other zone. Planned fix: limit it to the services it manages.
3. **An unused network had open outbound rules.** With no clients, nobody would notice if something joined it. Planned fix: remove it, or lock it down until it's used.
4. **Clients were on an unrestricted network.** Planned fix: move them to the clients network, and keep the unused-port network empty.
5. **VPN access was broad.** A remote login had the same access as a device on the LAN. Planned fix: limit it to specific services.

## Change plan

1. Create the new networks before removing any old ones.
2. Move one device at a time, starting with a non-critical one, and confirm it gets an address and can reach what it needs.
3. Update trunk links so they carry the old and new tags during the move.
4. Update firewall rules, zone assignments, and Wi-Fi mappings.
5. Move the remaining devices and test each one.
6. Remove old networks only after nothing uses them, and check the logs.

Keep a local connection to the switches and gateway during the change, so you can reverse it if access is lost.

## Operating practices

- Log blocked traffic, so denied connections can be reviewed.
- Export and store configuration backups in a private location, not in this repository.
- Review firewall rules on a schedule, and remove any that no longer match traffic.

## What's not included

This repository doesn't include configuration exports, real addresses, SSIDs, device names, or keys. Publishing those would show how the network is laid out, which helps an attacker.

## Lessons

- Management access is the most sensitive part of a network, so it should be the easiest part to verify.
- An unused network is a risk, because nobody watches it.
- Changes to a live network are safer when you create the new network first and remove the old one last.
