# Services send codes, and the app turns them into sentences

## End result
A service answers with a fixed code and the values a sentence needs, never with text for people. The app has the sentence for each code, in every language.

## Snippets
```jsonc
{ "code": "replyFailed", "questionSaved": true }            // yes
{ "message": "The answer stopped halfway. Try again." }     // no
```

## Checked by
A test of every error answer: it holds a code from the service's list and no sentence.

## Exceptions
From part 5 on, the notification service holds the texts of its emails, because nobody has the app open when an email arrives. An agent's reply is content and is sent as text.
