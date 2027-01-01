# Segmented Network with OPNsense VLANs

Designed and built a segmented lab network on OPNsense. The network has separate VLANs for management, servers, workstations, and an isolated security range, with firewall rules that control traffic between them. I also decided where DHCP runs for each VLAN and wrote down the trade-offs.

## Skills shown

- VLAN design and 802.1Q trunking on a managed switch
- Firewall rule design: aliases, rule order, and default-deny between segments
- DHCP relays and choosing where each VLAN's DHCP server runs
- DNS design per segment
- Documentation of design decisions and their trade-offs

## VLAN layout

| VLAN | Purpose | DHCP | DNS |
|---|---|---|---|
| 22 | Management (hypervisor and host access) | Windows DHCP on the domain controllers, via relay | Pi-hole |
| 33 | Servers (domain controllers, Docker host) | Windows DHCP on the domain controllers, same segment (no relay) | Pi-hole for clients, AD zone on the domain controllers |
| 44 | Workstations | Windows DHCP on the domain controllers, via relay | Pi-hole |
| 66 | Security range (attack and target hosts, SIEM) | OPNsense Dnsmasq | Public resolvers only |

The security range has outbound internet access. It has no route to the internal VLANs, so lab attacks can't reach production systems.

## Firewall design

- **Default deny between segments.** Each segment gets only the traffic it needs.
- **First match wins.** OPNsense checks rules from top to bottom, so specific allow rules sit above broad blocks. A block placed above an allow silently stops the allow from ever matching.
- **Aliases for hosts.** Rules point to aliases such as the domain controllers group, not to raw addresses. If a server's address changes, the rule still works after the alias is updated.
- **Return traffic.** Allow rules cover return traffic for established sessions, so rules don't need to be duplicated in each direction.

## DHCP decisions

- **Windows DHCP on the domain controllers, in failover.** This saves resources on a small lab. The trade-off is that DHCP adds to the domain controllers' attack surface, which isn't the recommended design. I documented this decision instead of hiding it.
- **Relays on VLANs 22 and 44.** The DHCP broadcasts cross the router through relays to the Windows servers.
- **No relay on VLAN 33.** The DHCP servers sit on the same segment as the clients, so broadcasts reach them directly.
- **OPNsense DHCP turned off on moved VLANs.** Two DHCP servers on one segment hand out conflicting leases. Only one should answer.
- **OPNsense DHCP kept on VLAN 66.** The security range doesn't depend on Active Directory, so an outage in the domain can't affect it.

## Checks used

- A client on each VLAN gets a lease from the expected server.
- A client on a workstation VLAN can't reach a server that its rules don't allow.
- DNS works for each segment through its intended resolver.
- A host in the security range can reach the internet but not an internal VLAN.

## What I'd change next

- Move the management VLAN's firewall access behind a jump host, so administrative access is logged and limited.
- Add firewall logging to a SIEM (Wazuh is in the plan) so that blocked attempts are searchable.
- Review rules on a schedule, and remove any that no longer match traffic.

## Note

The full rule list and VLAN addresses are omitted from this public README. They're kept in the private lab plan.
