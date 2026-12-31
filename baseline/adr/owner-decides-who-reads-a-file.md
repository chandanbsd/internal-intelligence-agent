# The owner of a file decides who may read it

## Decision
The system that owns a file has the last word on who may read it: our main API for our own PDFs, and the application itself for files that live elsewhere. Our search can work for both, and it asks the owner before it shows anything.

## Why
Applications keep their files and their rules, and nothing has to be uploaded twice. Our search needs a copy of the rules to find enough, but a copy is always a little late.
