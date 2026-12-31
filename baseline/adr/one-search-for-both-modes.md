# One search service for regular search and AI mode

## Decision
People choose for each question: regular search lists the passages it found, and AI mode lets the LLM word an answer from them. Both use the same search service, which looks for words and for meaning, only in documents this person may read.

## Why
Whatever improves the search improves both modes, and each access rule exists once. Much can be found without an LLM.
