# The chat service keeps the conversation

## Decision
The page sends only the new question. The chat service adds each message as new rows, and the database doesn't let it change or delete a message. From part 6 on, a separate job with its own rights deletes old chats.

## Why
Nobody can change what was said before, neither in the browser nor through a mistake in our code.
