# Everything runs on one computer first, at full size

## Decision
One command starts the whole app with Aspire: our own programs directly on the computer, and the database and other helpers in containers under rootless Podman. The database engine is the same as in Azure, and no paid service is needed. Only the sign-in needs the internet. Load tests run there too, with 28 questions a second on average and 80 at peak.

## Why
Ideas can be tried without paying for them, and a slow design shows up before it's expensive to change. The numbers stand for 10,000 people with 10 questions an hour each.
