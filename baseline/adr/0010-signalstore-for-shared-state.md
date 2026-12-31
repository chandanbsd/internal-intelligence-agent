# NgRx SignalStore for state that several components share

## Decision
State that several components share lives in an NgRx SignalStore. State inside one component uses Angular's own signals.

## Why
Every feature is organised the same way. The price is that an Angular upgrade waits until NgRx supports it.
