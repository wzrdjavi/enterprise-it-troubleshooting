# Recurring Active Directory Account Lockout

**Environment:** Fictional BrewHouse domain, guided incident simulation  
**Status:** Resolved within simulation; physical lab reproduction pending.

## Incident summary

A Finance employee was unable to authenticate to her Windows workstation after changing her domain password the previous afternoon. The simulated account was enabled but locked, and repeated authentication failures threatened access to payroll reporting.

## Investigation

I confirmed the reported error, established the password-change timeline and asked the employee to stop retrying. I reviewed the account state in Active Directory Users and Computers and examined domain controller Security events.

Simulated Event ID 4776 showed repeated NTLM credential validation failures from shared workstation BH-WS02 at 30-second intervals. Status 0xC000006A indicated an incorrect password; a subsequent attempt returned 0xC0000234, indicating account lockout. The periodic pattern supported an automated authentication hypothesis rather than proving malicious activity.

Remote workstation inspection identified a disconnected user session and a Finance Report Sync process configured to retry authentication against BH-FS01. The application used a stored credential predating the password change.

## Root cause

Within the scenario, stale stored credentials used by the synchronization application generated recurring failed authentication attempts and triggered the domain lockout threshold.

## Remediation

I selected the affected process for termination after confirming no active report work. Following account unlock and successful interactive sign-in, application relaunch reproduced the authentication failure. I isolated the process again and selected removal of only the obsolete file-server credential through Windows Credential Manager. The user reauthenticated with the current password.

## Verification

The simulated application synchronized successfully, the employee confirmed access to the file share, and a ten-minute monitoring interval showed no new failed authentication or lockout events. The domain account remained unlocked.

## Preventive controls

Targeted credential management, session hygiene on shared workstations, monitoring recurring authentication failures and reviewing application retry behavior.

## Evidence limitations

All hostnames, event records, application behavior and verification outcomes in this report are scenario data, not captured production logs. The investigation was a guided simulation; independent reproduction in a Windows Server lab remains planned.
