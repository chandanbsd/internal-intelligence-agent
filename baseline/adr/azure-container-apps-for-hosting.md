# Azure Container Apps for hosting

## Decision
Every program runs as a container in Azure Container Apps, and only the BFF can be reached from outside. The engineer decides when we deploy.

## Why
There's no cluster to look after, our services stay internal, and Dapr is built in.
