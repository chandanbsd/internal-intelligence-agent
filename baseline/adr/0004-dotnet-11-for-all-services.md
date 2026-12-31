# .NET 11 for all services

## Decision
Every service is written in C# on .NET 11. Web services use ASP.NET Core with controllers, and background work runs in .NET workers.

## Why
Microsoft recommends the newest release for services that keep being updated. Its support ends on the same day as that of .NET 10, on 14 November 2028.
