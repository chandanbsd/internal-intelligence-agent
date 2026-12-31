# Services tell each other what happened through events

## Decision
If someone is waiting for the answer, a service calls the other one directly. Otherwise it sends an event through Dapr, over Azure Service Bus. It saves the event together with the change and sends it afterwards. Events carry IDs only, and a receiver copes with getting one twice.

## Why
A new listener needs no change anywhere else. An event isn't lost while the broker is down, and the broker never holds a second copy of our data.
