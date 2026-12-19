# Free AD Change Review Checklist

**From finding to safe change: scope, prechecks, stop conditions, rollback limits and audit evidence.**

For Windows admins and MSP technicians working with Active Directory and Windows PowerShell 5.1. Use it before you approve a change that came from a scanner, an audit, an AI assistant or a colleague's script. A finding tells you what looks wrong. This checklist is how you decide whether the fix is safe to run, how you will prove what happened, and what you will do if it goes wrong.

It is a review aid, not a procedure for your environment: nothing here replaces testing in your own lab and your own change process. Test labels are defined at the end.

## 1. Scope: what exactly changes?

- [ ] The finding is written in one sentence, with its source (scanner, audit, ticket) and date.
- [ ] The objects in scope are listed by a reproducible query, not by memory: OUs, groups, accounts, GPOs or computers, with the count recorded.
- [ ] Objects are tracked by ObjectGUID (and SID for security principals), not by name: names can change during the window.
- [ ] What is explicitly **out** of scope is written down (for example: service accounts, break-glass accounts, built-in accounts, FSMO role holders).
- [ ] Dependencies are checked: which applications, services or scheduled tasks use the accounts or objects in scope.
- [ ] The expected end state is testable: after the change, a named check returns a named result.
- [ ] One finding per change. If the plan fixes three findings, it is three changes with three evidence packs.

## 2. Prechecks: is the environment ready?

- [ ] Replication is healthy before you start (`repadmin /replsummary` reviewed, no recurring errors).
- [ ] A system-state backup of a domain controller exists, its date is recorded (not assumed), and it is well inside the tombstone lifetime.
- [ ] The change was run in a lab or on a pilot ring first, and the test label (see below) says how far that testing went.
- [ ] The script parses and lints clean for **Windows PowerShell 5.1**: no PowerShell 7-only syntax (`?.`, `??`, ternary, `&&`/`||`, `ForEach-Object -Parallel`). A clean parse proves syntax, not behaviour.
- [ ] Read-only discovery ran first and its output was reviewed by a human. Discovery and change are separate modes, never the same run.
- [ ] Permissions were verified with the account that will run the change, not with a more privileged one. `-WhatIf` passing is not proof of permission.
- [ ] One writable domain controller is pinned for the whole change (`-Server`), not a read-only DC, and every read-back uses that same DC.
- [ ] The run has a hard cap on how many objects it may change, and stops if the candidate count exceeds it.
- [ ] Single-object and empty results are handled: a query returning one object, or zero, does not break the script or silently skip the evidence.

## 3. Stop conditions: when do we abort?

Write these **before** the window, while you are calm:

- [ ] Abort if the in-scope count differs from the approved count by more than the agreed margin.
- [ ] Abort if replication errors appear, or a domain controller becomes unreachable.
- [ ] Abort if the pilot ring shows an authentication, GPO or application failure you cannot explain.
- [ ] Abort if the window's remaining time is shorter than the rollback would take.
- [ ] A named person can call the abort, and everyone in the window knows who it is.

## 4. Rollback: what can and cannot be undone?

- [ ] Every step lists its inverse action, or is explicitly marked **No exact rollback**.
- [ ] "We exported a CSV first" is not a rollback. Check that each exported value can actually be written back.
  - Worked example: a client can only write `0` (must change password at next logon) or `-1` (clear that requirement) to `pwdLastSet`. Any other value, including an old timestamp saved in a CSV, is rejected. Writing `-1` is a one-way door: plan it as one, and read the value back on the same DC to confirm it moved.
- [ ] Rollback was rehearsed in the lab, not just described.
- [ ] The rollback only reverts what this change did: it checks that each object has not been changed by someone else since.
- [ ] If there is no exact rollback, the approver signed knowing that, and the mitigation (pilot ring, staged rollout, maintenance window) is in the plan.
- [ ] A VM snapshot of a domain controller is not a rollback for an AD change. An authoritative restore from a system-state backup returns an object to its state at backup time, so it also discards legitimate changes made between the backup and your change. Treat it as recovery, not an exact undo, and list those intervening changes before you offer it.

## 5. Evidence: prove what happened

- [ ] Before-state exported (CSV) with timestamp, operator and the exact query used.
- [ ] The change log records every object touched, one row per object, written as the change runs, not reconstructed afterwards.
- [ ] After-state exported with the same query, from the same DC, so before/after can be diffed.
- [ ] Validation checks ran and their output is attached, including the failures.
- [ ] The evidence pack contains: finding, scope query and count, precheck results, stop conditions, rollback plan and its limits, before/after exports, change log, validation output, and the test label.
- [ ] Fictional data only in anything you publish: no real hostnames, domains, IPs, customers or employers.

## 6. After the window

- [ ] Monitoring period defined: what you watch, for how long, and what triggers the rollback or a follow-up change.
- [ ] The finding is re-scanned or re-queried to confirm it is actually closed.
- [ ] Corrections are published openly: if the procedure was wrong, the fix and the reason go in the changelog, not in a silent edit.

## Test labels used in every procedure

| Label | Meaning |
|---|---|
| `Source reviewed` | Checked against official documentation |
| `Static analysis` | Parsed and linted with Windows PowerShell 5.1 compatibility rules (state which parser and analyzer version) |
| `Mock tested` | Behaviour tested with simulated AD objects |
| `Lab tested` | Run against a real lab domain controller |
| `Not tested` | Behaviour still pending |
| `No exact rollback` | The change cannot be fully undone by the procedure; the limit is written down |

## The one-line version

If you cannot state the scope as a query, name your stop conditions, say what cannot be undone, and show before/after evidence, you do not have a change plan yet. You have a finding and a hope.

---

*LogsSentinel: Safe AD Changes & PowerShell 5.1. Follow on X: [@logssentinel](https://x.com/logssentinel).*
