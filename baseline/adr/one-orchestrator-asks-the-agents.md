# One orchestrator asks the agents, through A2A

## Decision
A combined page has one orchestrator. It asks the agents and joins their answers, but it owns no data and doesn't decide who may see what. Agents talk to each other only through A2A, always with a token for the person who asked. Every agent keeps its own page.

## Why
People can ask anything in one place, and every agent still works alone. With A2A, an agent can answer word by word, ask back and be stopped.

## Diagram or snippet
```mermaid
flowchart TB
    p["Person"] -->|"combined page"| o["Orchestrator<br/>no data, no access rules"]
    p -->|"its own page"| d["Documents agent"]
    o -->|"A2A"| d
    o -->|"A2A"| h["HR agent"]
    d -->|"MCP"| s1["Documents"]
    h -->|"MCP"| s2["HR software"]
```
