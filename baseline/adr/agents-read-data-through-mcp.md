# Agents reach data only through MCP, with tools that only read

## Decision
An agent gets data only from MCP servers, our own included, and always with a token for the person who asked. That token allows nothing but reading.

## Why
One kind of plug fits every source. An agent can be tricked, so it must not be able to break anything. A tool that only claims to read proves nothing: in our test, one changed data anyway.
