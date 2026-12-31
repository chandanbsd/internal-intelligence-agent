# The agent is a library inside the chat service

## Decision
The agent is a class library of its own, built with Microsoft Agent Framework. It can't reach a database, and the build fails if it tries. The chat service only asks the agent and gets its reply piece by piece, so a ready-made agent can take its place.

## Why
An agent that only gets what its tools return for this person can't get around the access rules, whatever a question or a document tells it.
