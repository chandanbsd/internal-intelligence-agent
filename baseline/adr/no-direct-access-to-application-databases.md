# Nobody connects to the database of a company application

## Decision
We reach a company application only through an interface it offers, such as its MCP server or its API, and never through its database.

## Why
Its rules sit in its code and not in its tables, so a direct connection would get around them. Every change of a table would also break us.
