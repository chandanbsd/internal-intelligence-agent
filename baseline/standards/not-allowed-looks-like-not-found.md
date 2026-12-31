# "Not allowed" gets the same answer as "not found"

## End result
If someone may not see something, they get exactly the answer they'd get if it didn't exist: the same status, the same code and the same sentence. Only the audit entry says what really happened.

## Snippets
```text
GET /conversations/{id}    doesn't exist     404, "notFound"
GET /conversations/{id}    someone else's    404, "notFound", and an audit entry
```

## Checked by
Microsoft's analyzer for banned APIs refuses `Forbid()` and the status code 403. The access tests compare both answers.

## Exceptions
None. Signing in is a different question: a guest is told that guests can't use the app.
