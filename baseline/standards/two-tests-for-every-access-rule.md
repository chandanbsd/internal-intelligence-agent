# Every access rule has two tests

## End result
For each rule, one test shows that someone who may gets in, and one that someone who may not gets nothing. Both go through the real service and a real database, never one that only lives in memory. The made-up sign-in for these tests exists only in the test project.

## Snippets
```text
The_person_who_asked_can_open_the_conversation
Someone_else_gets_the_same_answer_as_for_a_missing_conversation
```

## Exceptions
None.
