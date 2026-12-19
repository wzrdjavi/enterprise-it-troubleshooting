# Recurring Active Directory Account Lockout

**Environment:** Fictional enterprise domain; guided incident simulation  
**Status:** Resolved in simulation; independent lab reproduction pending.

## Incident and business impact

A Finance employee reported that her Windows workstation rejected both her previous and current passwords following a password change the previous afternoon. Access to payroll reporting was interrupted.

## Environment

| Component | Role |
|---|---|
| BH-DC01 | Domain controller, 10.10.10.10 |
| BH-FS01 | File server, 10.10.10.20 |
| BH-WS01 | Employee workstation |
| BH-WS02 | Shared workstation |
| BREWHOUSE\\smitchell | Affected fictional account |

## Investigation and decision log

| Stage | Action and finding | Technical rationale |
|---|---|---|
| 1 | Established password change at approximately 16:30, successful work until 17:00, and 6–7 subsequent sign-in attempts. | Identified recent changes and narrowed scope to authentication rather than hardware. |
| 2 | Confirmed Windows reported an account lockout; requested a halt to further retries. | Prevented additional failed attempts while investigating. |
| 3 | Reviewed account state in Active Directory Users and Computers: enabled, locked, password not expired, five recorded failures. | Distinguished lockout from disabled account or password expiration. |
| 4 | Examined Security events on the domain controller, selecting Event ID 4776. | Traced NTLM credential validation failures to the originating workstation. |
| 5 | Identified BH-WS02 failures every 30 seconds, followed by a locked-account response on BH-WS01. | Periodicity suggested an automated retry mechanism; unauthorized access remained a hypothesis, not a conclusion. |
| 6 | Inspected BH-WS02 remotely; found a disconnected user session and Finance Report Sync in Task Manager. | Correlated the source workstation with a persistent user-context process. |
| 7 | Identified FinanceSync.exe, PID 4820, running as the affected user, targeting BH-FS01 with a 30-second retry interval. | Matched application behavior to the authentication event pattern. |
| 8 | Selected process termination after confirming no active reporting work. No failures appeared during a simulated 90-second observation. | Isolated the suspected source with minimal disruption. |
| 9 | Verified account unlock and successful employee sign-in and file-share access. | Established restoration of interactive access independently of the application. |
| 10 | Relaunched the application; authentication failure recurred. Stopped it before further lockout. | Reproduced the fault and strengthened causal attribution. |
| 11 | Inspected Credential Manager and identified the obsolete BH-FS01 credential. Selected removal of only that entry and user reauthentication. | Corrected the underlying credential mismatch without deleting unrelated credentials or requesting the user's password. |
| 12 | Verified successful synchronization, user access, unlocked account state and no new failures during a simulated ten-minute monitoring interval. | Confirmed restoration across application, identity and user layers. |

## Authentication evidence

| Simulated observation | Interpretation |
|---|---|
| 4776, BH-WS02, 0xC000006A, 08:05:30–08:07:30 at 30-second intervals | Incorrect password during NTLM validation |
| 4776, BH-WS01, 0xC0000234, 08:07:31 | Account already locked |
| Credential entry for BH-FS01.ad.brewhouse.test, last modified December 10 | Stored credential predates password change |

Event 4740 is the direct account-lockout audit event; it is an additional correlation source, not an event captured in this simulation.

## Administrative tools and reproducible command equivalents

The investigation used simulated ADUC, Event Viewer, Task Manager and Credential Manager interfaces. The following commands document equivalent or supplementary diagnostics for a future authorized Windows lab. They were not executed against real infrastructure.

| Command or utility | Purpose |
|---|---|
| `dsa.msc` | Active Directory Users and Computers; account state and unlock |
| `eventvwr.msc` | Security event investigation |
| `taskmgr.exe` | Process and user-session inspection |
| `control /name Microsoft.CredentialManager` | Targeted stored credential inspection |
| `cmdkey /list` | Enumerate stored credential targets in the relevant user context |
| `quser /server:BH-WS02` | Inspect remote sessions where permissions and connectivity permit |

PowerShell equivalents (AD module and authorized domain access required):

```powershell
Get-ADUser -Identity smitchell -Server BH-DC01 -Properties LockedOut,Enabled,PasswordLastSet,badPwdCount,LastBadPasswordAttempt |
    Select-Object SamAccountName,Enabled,LockedOut,PasswordLastSet,badPwdCount,LastBadPasswordAttempt

Get-WinEvent -ComputerName BH-DC01 -FilterHashtable @{
    LogName = 'Security'
    Id = 4776,4740
    StartTime = (Get-Date).AddHours(-2)
} | Select-Object TimeCreated,Id,Message

Get-Process -Name FinanceSync -IncludeUserName

Unlock-ADAccount -Identity smitchell -Server BH-DC01
```

The process query applies on the affected workstation under an authorized administrative context. Account unlock is appropriate after isolating the retry source. Bad-password counters are domain-controller-specific; a multi-DC environment requires correlation across relevant controllers. Security log availability depends on audit configuration and permissions.

## Root cause and remediation

The scenario established that a stale file-server credential used by FinanceSync generated repeated NTLM failures after the employee changed her password. The application retry behavior triggered the domain lockout threshold. I isolated the process, restored account access, reproduced the application failure and selected targeted credential removal followed by reauthentication.

## Validation and prevention

The simulated application synchronized successfully, the employee regained file-share access and no new authentication failures appeared during the ten-minute observation. Preventive measures include shared workstation session hygiene, application credential lifecycle management and monitoring repeated authentication failures. A password reset or lockout policy relaxation alone would not address the retry source.

## Evidence limitations

All event data, process details and validation outcomes are fictional scenario evidence. Commands above are proposed reproducibility references, not execution transcripts. No employer systems, production logs or real credentials are represented.
