# Second Domain Controller on Hyper-V

Built a second Active Directory domain controller (HWDC02) on a separate Windows 11 Hyper-V host, joined it to an existing domain, and verified replication and DNS. The project includes troubleshooting a DNS registration failure on the new DC.

Domain names in this document are placeholders (`lab.example.local`). Hostnames are real lab names.

## Skills shown

- Active Directory: promotion of an additional DC, site membership, replication checks
- DNS: AD-integrated zones, SRV records, DC DNS ordering, conditional forwarding through a filtering DNS server
- Hyper-V: VM creation, virtual switch with management OS, VLAN tagging on a trunk port, VM settings for domain controllers
- Troubleshooting: layered diagnosis from network to DNS to service, one change at a time, verified fixes

## Environment

| Component | Role |
|---|---|
| HWDC01 | Existing DC. Holds FSMO roles and the AD-integrated DNS zone |
| HWDC02 | New DC, Hyper-V VM on HW-HYPERV01 |
| HW-HYPERV01 | Windows 11 Pro host, domain member, Hyper-V role |
| Pi-hole | Client-facing DNS filtering. Forwards the AD zone to the DCs |
| OPNsense | Firewall and VLAN routing. VLAN 33 holds the DCs, VLAN 22 holds host management |

The host's switch port is a trunk. The host's management interface is on VLAN 22, and the DC VM is on VLAN 33. Both use one physical NIC.

## Design decisions

- **Separate host for the second DC.** A DC on a different physical machine protects the domain if one host fails.
- **Static memory on the DC VM.** Domain controllers should not use dynamic memory. A stable memory allocation makes performance predictable.
- **Checkpoints disabled.** Restoring a DC checkpoint can roll back AD data and cause USN rollback, which breaks replication.
- **Time sync disabled on the VM.** The DC should take time from the domain hierarchy, not from the Hyper-V host. Kerberos depends on accurate time.
- **DNS order on the new DC.** The DC points first to itself, then to HWDC01. It doesn't point to Pi-hole for AD lookups, because Pi-hole doesn't host the AD zone.

## Build steps

1. **Prepare the host.** Rename the machine to HW-HYPERV01 and join it to the domain.
2. **Create the virtual switch.** Create an external switch with management OS sharing on. Set the management OS to VLAN 22.
3. **Create the DC VM.** Create a Generation 2 VM with static memory, 2 vCPUs, and a 60 GB disk on the SSD. Set the network adapter to VLAN 33. Disable checkpoints and turn off time synchronization.
4. **Set DNS on the DC VM.** Point the DC's DNS to itself, then to HWDC01.
5. **Promote the DC.** Use Server Manager (Add Roles and Features, then Promote this server to a domain controller), or the PowerShell command below. Enter the DSRM password when prompted. Don't store it in a file.

```powershell
Import-Module ADDSDeployment
Install-ADDSDomainController `
  -DomainName "lab.example.local" `
  -SiteName "Default-First-Site-Name" `
  -ReplicationSourceDC "HWDC01.lab.example.local" `
  -InstallDns:$true `
  -NoGlobalCatalog:$false `
  -CreateDnsDelegation:$false `
  -CriticalReplicationOnly:$false `
  -DatabasePath "C:\Windows\NTDS" `
  -LogPath "C:\Windows\NTDS" `
  -SysvolPath "C:\Windows\SYSVOL" `
  -NoRebootOnCompletion:$false `
  -Force:$true
```

6. **Verify.** Run the checks in the next section.

## Verification

| Check | Command or tool | Expected result |
|---|---|---|
| Both DCs listed | Active Directory Users and Computers, Domain Controllers OU | HWDC01 and HWDC02 both appear |
| Same site | Active Directory Sites and Services | Both DCs under Default-First-Site-Name |
| Replication | `repadmin /replsummary` | 0 failures |
| Health | `dcdiag /v` (elevated PowerShell) | Tests pass. DFSREvent may warn for about 24 hours after SYSVOL setup |
| DNS records | DNS Manager | SRV records (`_ldap`, `_kerberos`, `_tcp`) and both DCs' A records exist |
| DNS registration | `nltest /dsregdns` | Succeeds |

## Troubleshooting log

**1. Domain join failed with a network error**
- *Symptom:* joining HW-HYPERV01 to the domain returned "A general network error occurred."
- *Checks:* the host could reach the internet, but name resolution through Pi-hole timed out on the first query, and a direct query to HWDC01 also timed out.
- *Fix:* restarting the host cleared the resolution problem, and the join then succeeded.
- *Lesson:* confirm the host's DNS path to the DC before troubleshooting the join itself.

**2. DC DNS registration test failed**
- *Symptom:* the DNS registration test on HWDC02 failed.
- *Cause:* HWDC02's DNS list pointed to Pi-hole and loopback. Pi-hole doesn't host the AD zone, so the DC could not register its own records.
- *Fix:* set DNS to HWDC02 first, then HWDC01. Ran `ipconfig /registerdns`, restarted Netlogon, and ran `nltest /dsregdns`. All DNS tests passed afterward.
- *Lesson:* a DC needs AD-aware DNS for the domain. Forwarders handle outside names only.

**3. dcdiag showed access denied**
- *Symptom:* `dcdiag` reported "User credentials do not have permission" and "Access is denied" on NTDS.
- *Cause:* PowerShell was not elevated.
- *Fix:* rerun the command in an elevated PowerShell window.

## Screenshots

![Domain Controllers OU in Active Directory Users and Computers, with HWDC01 and HWDC02 listed](screenshots/aduc-dc-list-redacted.png)

*Both DCs are listed in the Domain Controllers OU, in the same site. The domain name has been redacted. The HWDC02 VM is running on HW-HYPERV01.*

Screenshots to add: `repadmin /replsummary` output, the `dcdiag` summary, DNS Manager showing the SRV records, Hyper-V VM settings for the DC VM, and before and after output for the DNS fix.

## Status and open items

- DFSREvent warning: expected for about 24 hours after SYSVOL setup. Recheck to confirm it clears.
- Backups: System State backup for both DCs is not yet verified. Add a restore test on an isolated copy.
- Lab password and lockout policy: confirm it is applied.

## Security notes

- No credentials, DSRM passwords, or private IP addresses are in this repo.
- The domain name is a placeholder in this document.
- Screenshots are redacted before publishing. Check any new screenshot for the domain name, usernames, IP addresses, and account names before adding it.
