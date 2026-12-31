# No secrets and nothing about the company in the repository

## End result
Code, settings, tests, commit messages, issues and pull requests contain no password, key or token. They also tell strangers nothing about the company: no tenant or client ID, no internal address, no real person and no text from its documents. Examples use made-up people and documents. Real values live in user secrets on a developer's computer, and later in the private deployment.

## Snippets
```jsonc
{ "Entra": { "TenantId": "" } }    // the real value is in user secrets
```

## Checked by
GitHub refuses a push with a known kind of secret, and every pull request is scanned once more. Whether a text gives something away about the company is for the reviewer: a public list of forbidden words would give it away too.

## Exceptions
None.
