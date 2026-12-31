# A notification service owns alerts and emails

## Decision
Only the notification service shows alerts in the app and sends emails. It doesn't decide who gets told. The main API does, because that depends on access.

## Why
The right to send emails sits in one place, and so do the texts of all emails.
