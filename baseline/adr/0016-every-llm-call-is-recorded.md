# Every LLM call is recorded in full, in our own storage

## Decision
From part 4 on, everything an LLM got and returned is saved in our own Blob Storage. From the start, telemetry and logs get numbers and an ID, never a question, a reply, a name or an access token.

## Why
Compliance can find out what really happened. Every look at these texts follows our own rules and shows up in the audit log.
