# Every change saves its audit entry in the same step

## Decision
A service saves a change and its audit entry in one transaction, or neither of them. Sign-ins and refused attempts leave an entry too, and the BFF reports sign-ins to the chat service. Each part's design lists its entries. Entries hold IDs only. From part 6 on, one shared log, which nobody can change, collects them from all systems.

## Why
No change can happen without its entry, and a leak that crosses systems shows up in one place. A log that can never forget anything must not contain a name.
