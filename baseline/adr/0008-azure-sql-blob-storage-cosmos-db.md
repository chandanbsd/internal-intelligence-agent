# Azure SQL for data, Blob Storage for files, Cosmos DB for an agent's working data

## Decision
The services keep their data in Azure SQL, including chats, passages and vectors. Files and the full records of LLM calls go to Blob Storage. An agent's own working data goes to Cosmos DB, once an agent needs to keep some.

## Why
Azure SQL answers questions across all chats quickly, sets rights per table and runs on a developer's computer. Blob Storage can lock files against changes. Working data looks different for every agent, which suits Cosmos DB.
