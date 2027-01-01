# Windows Domain Administration

Set up an Active Directory structure with organizational units (OUs), admin and standard user accounts, and RDP access controlled by a group. I then tested access with a standard user to confirm the group controls the result.

## Skills shown

- Active Directory OU design
- Separation of admin and daily-use accounts
- Group-based access control through Group Policy
- Testing access with a standard user account
- Recording test results

## OU structure

The domain uses OUs to group computers and users, so policy can be linked to each group.

| OU | Contents |
|---|---|
| Admins | Administrative accounts |
| Standard Users | Daily-use accounts |
| Workstations | Windows client computers |
| Servers | Member servers |
| Linux PCs | Linux computers |
| Domain Controllers | Domain controllers (default location) |

## Account model

- **Two accounts per admin.** Each admin has a standard account for daily work and a separate admin account for administrative tasks. If a standard session is phished, the admin account isn't exposed.
- **Standard users.** Users sign in with standard accounts and have no admin rights on workstations.

## RDP access

- RDP access is granted to a security group, not to individual users.
- A Group Policy setting links the group to the "Allow log on through Remote Desktop Services" right on the workstations.
- Adding or removing a user from the group changes access without editing the policy.

## Test log

Tests use standard users only. Usernames are replaced with letters.

| Test | Account | Target | Expected | Result |
|---|---|---|---|---|
| Sign in at a workstation | Standard user A | Windows workstation | Allowed | Allowed |
| RDP to a workstation | Standard user A | Windows workstation | Allowed (in RDP group) | Allowed |
| RDP to a workstation | Standard user B (not in RDP group) | Windows workstation | Denied | Add result after test |
| Sign in to a server | Standard user A | Member server | Denied (not in server group) | Add result after test |

Rows marked "Add result after test" need the real result filled in before this README is used in an interview or application. Don't mark a row as tested until it has been run.

## Lessons

- Group-based access is easier to audit than per-user settings.
- A policy can look correct but still not apply. Check with `gpresult /r` on the target machine before changing the policy.
- Keep a written test log. It shows a reviewer what was checked, not just what was configured.
