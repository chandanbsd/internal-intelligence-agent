# One design runs as many systems

## Decision
Every application that should be intelligent gets its own system, with its own agent, page and data. All systems run the same programs, and whatever differs between them, such as the name, the sources or the limits, comes from a settings file.

## Why
The next system needs no new code, and a failure or a wrong setting stays in one system. Code that assumes there's only one system breaks this quietly, so the tests always run two.
