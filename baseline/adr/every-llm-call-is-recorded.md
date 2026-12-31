# Every LLM call is recorded in full, in our own storage

## Decision
Everything an LLM got and returned is saved in our own Blob Storage. The chat service can only write these records, and only the monitoring service can read them. Telemetry and logs get numbers and an ID, never a question, a reply, a name or a token.

## Why
Compliance can find out what really happened. The texts have a single door, which asks for a reason and logs who looked.
