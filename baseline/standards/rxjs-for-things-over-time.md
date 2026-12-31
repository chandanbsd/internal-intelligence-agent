# RxJS only for things that arrive over time

## End result
RxJS handles what arrives piece by piece or depends on timing, such as a reply that comes word by word or a search while someone types. Everything else, above all state, uses signals.

## Snippets
```ts
readonly words$ = this.chat.ask(question);        // yes: arrives word by word
readonly menuOpen = signal(false);                // yes: state inside one component
readonly menuOpen$ = new BehaviorSubject(false);  // no: state in RxJS
```

## Checked by
ESLint refuses `BehaviorSubject` and `ReplaySubject`, because they hold state.

## Exceptions
None.
