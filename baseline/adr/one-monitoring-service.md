# One monitoring service of our own, shared by all systems

## Decision
A monitoring service of our own collects the audit entries of all systems, checks them against rules and alerts Compliance. It opens a chat only in a case that a second Compliance member has approved.

## Why
A leak follows a person and not a system. Nobody can read someone's chats alone.
