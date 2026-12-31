# Each reply records how it came about

## Decision
Each reply records its outcome, how long it took and its tokens. From part 4 on, it also records every document the LLM was given, with the exact version and whether it was cited. Documents behind earlier answers in the same conversation count too. Reports use only these records, never names or chat text.

## Why
Nobody can tell for certain which document led an LLM to its answer, only which ones it was given. That list finds every answer a leaked document may have influenced.
