# A separate background service reads and vectorizes uploaded files

## Decision
An upload only saves the file and a job. A background service then reads the file, cuts it into passages and turns them into vectors. Doing the same job twice doesn't change the result.

## Why
A long PDF takes half a minute, which is too long for an upload, and a failed job can be repeated. A malicious file can't reach the main API or the chats.
