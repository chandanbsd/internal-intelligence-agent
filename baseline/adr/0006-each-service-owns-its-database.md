# Each service has its own database

## Decision
A service reads and writes only its own database. What it needs from another service, it asks that service for. The only exception: the search service and the background service share one, because one fills it and the other reads it.

## Why
Chats, documents, search and compliance change for different reasons and need different protection. One wrong setting then opens one kind of data and not all of them.
