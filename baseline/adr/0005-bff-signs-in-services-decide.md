# The BFF signs people in, and the services behind it hold every rule

## Decision
The browser talks only to the BFF (backend for frontend). The BFF signs people in, keeps their tokens and refuses requests that another website sends. It forwards every other request with the person's token. Every service behind it checks that token itself and holds its own rules, in three layers: controllers, business and data.

## Why
Tokens stay out of reach of scripts in the browser. Each rule exists exactly once, next to the data it protects.

## Diagram or snippet
```mermaid
flowchart LR
    app["Angular app"] -->|"session cookie"| bff["BFF<br/>sign-in, no access rules"]
    bff -->|"person's token"| svc["Service<br/>controllers, business, data"]
```
