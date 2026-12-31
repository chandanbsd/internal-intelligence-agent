# Every change saves its audit entry in the same step

## Decision
A service saves a change and its audit entry in one transaction, or neither of them. Entries hold IDs only. One shared log, which nobody can change, collects them from all systems.

## Why
No change can happen without its entry, and a leak that crosses systems shows up in one place. A log that can never forget anything must not contain a name.
