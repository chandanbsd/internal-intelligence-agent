# Every text in the app is marked for translation

## End result
Every sentence, label and tooltip, and every text that only a screen reader reads, is marked for Angular's translation. A text that isn't marked fails the checks.

## Snippets
```html
<h1 i18n>Your conversations</h1>
<button mat-icon-button i18n-aria-label aria-label="Stop the reply">...</button>
```

```ts
const title = $localize`New conversation`;
```

## Checked by
ESLint finds unmarked texts in templates with `@angular-eslint/template/i18n`, and the build fails when a translation is missing. Sentences in TypeScript without `$localize` are for the reviewer.

## Exceptions
None. The name and title of a system aren't texts of the app: they come from its settings file.
