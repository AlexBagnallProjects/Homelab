# Troubleshooting Case Studies

Three problems from the lab, with the symptom, the hypotheses I tested, the fix, and how I verified it. Each one follows the same method, so the steps can be reused on a different problem.

## Method

1. **Define the problem in one sentence.** Include the exact error text.
2. **Check the scope.** One user, one machine, or everything? Did it start after a change?
3. **Work up the layers.** Network, then DNS, then time and Kerberos, then authentication, then policy and services.
4. **Test one hypothesis at a time.** Change one thing, then check the result.
5. **Verify the fix.** Confirm with a test, not just a change that looks right.
6. **Record it.** Symptom, cause, fix, and verification.

## Case 1: Domain join failed with a network error

**Symptom:** Joining a Windows 11 host to the domain failed with "A general network error occurred."

**Hypotheses and tests**
- *The host has no network.* Ping to an external address worked, so this was ruled out.
- *The host can't resolve the domain.* A DNS query through the filtering DNS server timed out on the first attempt.
- *The host can't reach the domain controller directly.* A direct DNS query to the domain controller also timed out.

**Fix:** Restarting the host cleared the problem, and the join succeeded.

**Verification:** The join completed after the restart.

**What I'd do differently:** Restarting fixed the symptom, but I didn't confirm the root cause. Next time I would check the host's DNS server list with `ipconfig /all`, then run a direct lookup against the domain controller before restarting. That would show whether the DNS path or the host's state was the problem.

## Case 2: Domain controller failed the DNS registration test

**Symptom:** The DNS registration test on a new domain controller failed, so the controller's records weren't registered in the domain zone.

**Hypothesis:** The controller pointed to the filtering DNS server and its own loopback address, not to the domain's DNS servers. The filtering server doesn't host the domain zone, so the controller couldn't register its records.

**Test:** Checked the DNS server list on the controller. It pointed to the filtering server and loopback.

**Fix:**
1. Set the DNS servers to the new controller first, then the existing domain controller.
2. Ran `ipconfig /registerdns`.
3. Restarted the Netlogon service.
4. Ran `nltest /dsregdns`.

**Verification:** All DNS tests passed afterward.

**Lesson:** A domain controller needs DNS that hosts the domain zone. Forwarders handle outside names only.

## Case 3: dcdiag reported access denied

**Symptom:** `dcdiag` reported "User credentials do not have permission" and "Access is denied" on the directory database.

**Hypothesis:** The PowerShell session wasn't running with administrator rights.

**Test:** Ran the same command in a new PowerShell window opened as administrator.

**Fix:** Run `dcdiag` from an elevated PowerShell window. The permission error went away.

**Verification:** `dcdiag` ran without permission errors in the elevated window.

**Lesson:** Before treating an access error as a permissions problem in AD, check the session's elevation level. It's a common cause that's easy to miss.

## Notes

- Case 2 also appears in the domain controller project. Both describe the same fix.
- The outcomes above are what I observed. I didn't record a timeline for the first case, so the hypotheses there are from my notes.
