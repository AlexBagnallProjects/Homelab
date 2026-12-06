# Active Directory and DNS

A Windows Server domain controller with Active Directory-integrated DNS, with Pi-hole and Unbound handling DNS for the lab.

![Pi-hole conditional forwarding for the AD zone](pihole-conditional-forwarding.png)

## Goal

Build a working Active Directory domain that clients can join, and make DNS reliable enough that domain joins, logons, and name resolution don't depend on luck.

## What I built

- **Domain controller:** Windows Server with Active Directory Domain Services and DNS, on the SERVERS VLAN.
- **AD-integrated DNS zone:** the zone is stored in Active Directory, not in a local file, and accepts only secure dynamic updates.
- **Scavenging:** zone aging and server scavenging are enabled, so stale dynamic records are cleaned up on a schedule.
- **Pi-hole and Unbound:** Pi-hole provides DNS filtering for every VLAN, with Unbound as the upstream resolver.
- **Conditional forwarder:** Pi-hole forwards queries for the AD zone to the domain controller, so clients can resolve domain names through the same DNS server they use for everything else.
- **Domain-joined clients:** Windows clients joined to the domain.

## Verification

I checked each change with a command and recorded the output.

| Check | Command | Expected result |
|---|---|---|
| Zone type and update settings | `Get-DnsServerZone` | Primary, `IsDsIntegrated` True, `DynamicUpdate` Secure |
| Zone aging | `Get-DnsServerZoneAging` | `AgingEnabled` True |
| Server scavenging | `Get-DnsServerScavenging` | `ScavengingState` True |
| Domain SRV records | `Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.<domain>` | Domain controller returned |
| Pi-hole resolves the AD zone | `Resolve-DnsName <dc-name>.<domain> -Server <pihole-ip>` | Correct address returned |
| Replication health | `dcdiag /q /skip:systemlog` | No output (no errors) |
| SYSVOL replication | `Get-WinEvent -LogName "DFS Replication" -MaxEvents 15` | No errors |

## Lessons learned

- **Domain joins are a DNS problem first.** When a join failed, the cause was the resolver, not Active Directory. Test the name lookups before you troubleshoot the domain.
- **Dynamic DNS needs the right zone setting.** Set `DynamicUpdate` to Secure so clients can register their own records without letting anything else write to the zone.
- **Aging and scavenging are separate settings.** Turning on aging for the zone doesn't clean anything up until server scavenging is also enabled.
- **A DNS server is a single point of failure.** If Pi-hole is down, clients lose name resolution, including for the domain. I accept that for a lab, but a production design needs a second resolver.

## Next steps

- Add a second domain controller.
- Configure Ubuntu clients to use DNS from DHCP.
- Set up Kea DHCP to register its leases in the AD-integrated zone.
