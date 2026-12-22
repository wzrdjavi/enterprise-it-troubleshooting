# Home server operations log

Ubuntu Server is the starting point. All exercises below are planned. The records separate routine maintenance from incidents and recovery drills.

| Record | Scope | Evidence needed to close |
|---|---|---|
| OPS-001 | Server inventory and baseline | OS and kernel versions, free disk space, failed units and a successful client request |
| PAT-001 | Patch rehearsal on a disposable clone | Package changes, restart decision, before and after service checks and rollback readiness |
| DR-001 | Restore a synthetic file from backup to a separate location | Matching hash, ownership, permissions, readable content and elapsed recovery time |
| DB-001 | Restore a test database into an isolated instance | Backup timestamp, expected row count and a successful application query |
| APP-001 | Rebuild a Docker Compose service | Image version, restored persistent data and a successful client request |
| SEC-001 | Review SSH access on a test VM | Allowed and denied test cases, working console fallback and a fresh authorized session |

## OPS-001 · Baseline worksheet

**Status** — Planned. No command output recorded.

| Proposed check on Ubuntu Server | What it establishes | Observation |
|---|---|---|
| `cat /etc/os-release` | Installed distribution and release | Pending |
| `uname -r` | Running kernel for comparison after maintenance | Pending |
| `df -h /` | Available space on the root filesystem | Pending |
| `systemctl --failed --no-pager` | Units already in a failed state | Pending |
| Client test | Whether a named service completes its intended task from another lab device | Pending |

A working client request establishes a baseline for the same test after patching. A clean list of failed units alone cannot establish service availability.

## Maintenance and recovery record

Suggested path for each completed exercise is `operations/<ID>-<short-name>.md`.

- **Context** — Date, lab alias, guided or independent work, affected service and expected user task.
- **Before** — Baseline results, dependencies, recovery point and rollback trigger.
- **Execution** — Exact commands run, host role, reason for each change and sanitized output.
- **Recovery** — Restore destination, target and actual time to recover, acceptable data loss and age of recovered data at the simulated outage.
- **Verification** — Repeat the original client task. Record expected and actual results, remaining issues and evidence links.
- **Conclusion** — What changed, what remains uncertain and the next test.

Unexpected failures get a linked incident record. Public evidence excludes credentials, private identifiers, raw configuration exports and backup contents.
