# EF Core 11 for all access to Azure SQL

## Decision
Every service reaches Azure SQL only through EF Core 11, in its data layer. Tables change only through migrations, and the running service has no right to change them.

## Why
Tables and queries are C# code that gets reviewed and tested. A service that could change its tables could also get around the rule that messages are never changed.
