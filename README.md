# LogsSentinel — Safe AD Changes & PowerShell 5.1

I turn Active Directory findings into change plans: scope, prechecks, stop conditions, rollback limits and audit evidence. Everything here targets **Windows PowerShell 5.1** and is written for Windows admins and MSP technicians.

**Free:** [AD Change Review Checklist — 36 checks before you run a fix from a scanner, an audit, an AI or a script](free-ad-change-review-checklist.md)

## What you'll find here

| Series | What it covers |
|---|---|
| **Finding → Safe Change** | Taking one AD finding (stale accounts, password expiry, privileged groups) to an approved change with evidence |
| **PowerShell 5.1 Traps** | Single-object results, empty results, StrictMode, WhatIf vs real permissions |
| **AI vs Real Admin Work** | Reproducible tests of AI assistants on AD tasks, failures included |

## How I label what was tested

Every script and procedure states how far it has been tested. Nothing is called "production-ready" without evidence.

| Label | Meaning |
|---|---|
| `Source reviewed` | Checked against official documentation |
| `Static analysis` | Parsed and linted for Windows PowerShell 5.1 |
| `Mock tested` | Behaviour tested with simulated AD objects |
| `Lab tested` | Run against a real lab domain controller |
| `Not tested` | Behaviour still pending |
| `No exact rollback` | The change cannot be fully undone by the procedure; the limit is written down |

## Example: why a CSV is not a rollback for `pwdLastSet`

AD only accepts `0` (must change password at next logon) or `-1` (clears that requirement) when you write `pwdLastSet`. Read it back on the same DC to confirm it moved. Any other value is set by the system, so an old timestamp saved in a file cannot be written back. Source: [Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/adsi/user-must-change-password-at-next-logon).

## Rules for everything published here

- Fictional data only. No real hostnames, domains, IPs, customers or employers.
- Each procedure lists what it changes and what can and cannot be undone.
- Corrections are published openly.

## Follow

- X: [@logssentinel](https://x.com/logssentinel)
- [Free AD change review checklist](free-ad-change-review-checklist.md)
