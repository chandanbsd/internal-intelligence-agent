# Emails go through SharpMail

## Decision
The notification service sends emails with SharpMail, the engineer's own library. If SharpMail lacks something, we stop that part, file a detailed issue in its repository and wait for it. We never work around it here.

## Why
It sent no duplicates in our test, and it's ours to change. A fix at the source helps every project that uses it.
