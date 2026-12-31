# 00001 Sign-in and chat page
date: 2026-12-31

The company gets one intelligence that grows agent by agent. Every application that should be intelligent gets its own agent, with its own page and data. Most of them we build, others already exist and get connected, such as Snowflake's. Later, an orchestrator asks all of them on one combined page.

The first agent answers questions from company documents. It's built in six parts:

1. **Sign-in and chat page** (this file)
2. Departments and documents
3. Regular search
4. AI answers, with a local LLM
5. Notifications
6. Compliance

After that come a second agent, the ready-made agent of Snowflake or Databricks for business numbers, and the orchestrator. Each part gets its own file here, and a later one may change what an earlier one built.

This part builds everything a question passes through, with a fixed test reply where the LLM will be. Every later agent uses the same pieces.

## End state

A made-up employee signs in, asks a question and sees a test reply arrive word by word. They find the conversation again later, and nobody else can open it.

```mermaid
flowchart TB
    entra["Entra ID<br/>development tenant"]
    app["Angular app"]
    subgraph sys["One system"]
        bff["BFF<br/>sign-in and session"]
        chat["Chat service<br/>conversations, all rules"]
        agent["Agent library<br/>fixed test reply"]
        db[("Chats database<br/>conversations,<br/>audit entries")]
        bff -->|"person's token"| chat
        chat --> agent
        chat --> db
    end
    app -->|"session cookie"| bff
    entra -->|"who it is"| bff
```

*The chat service checks every request itself. Later services stand next to it, each with its own database. A second system is the same picture once more, with another name.*

```mermaid
sequenceDiagram
    actor P as Person
    participant B as BFF
    participant C as Chat service
    participant D as Chats database
    P->>B: The new question,<br/>nothing else
    B->>C: Question with the<br/>person's token
    C->>D: Save the question
    loop word by word
        C-->>B: Next words
        B-->>P: Next words,<br/>unchanged
    end
    C->>D: Save the reply
```

*The question is saved before the reply starts. If the person presses Stop, the words so far are saved and marked as stopped.*

```mermaid
erDiagram
    CONVERSATION ||--o{ MESSAGE : contains
    MESSAGE ||--|{ BLOCK : "is made of"
    CONVERSATION {
        guid tenant_id
        guid person_id
        string title
        datetime started_at
    }
    MESSAGE {
        string author
        datetime at
        string outcome
        int duration
        int tokens
    }
    BLOCK {
        int number
        string kind
        json content
    }
    AUDIT_ENTRY {
        guid number
        datetime at
        string system
        guid person_id
        string action
        guid subject_id
    }
```

*A conversation grows by new rows, and the old ones stay as they are. People are only IDs here: their names stay in Entra, and an audit entry never holds chat text.*

**Signing in**

- [ ] Someone from the development tenant signs in with Entra ID and lands on the chat page, which shows their name. Without signing in, nobody gets any data from the BFF or the chat service.
- [ ] The browser never gets a token. It has a session cookie that scripts can't read.
- [ ] A request that another website sends in the person's name is refused.
- [ ] Guest accounts are refused with a clear message.
- [ ] A session ends when the person signs out, and after 8 hours at the latest.

**Chatting**

- [ ] The person starts a conversation, asks a question and sees the reply arrive word by word. The reply says that no LLM is connected yet.
- [ ] Stop ends the reply at once, in the chat service too. The words so far stay in the conversation, marked as stopped. Closing the tab counts as Stop.
- [ ] After a reload or a new sign-in, the person's conversations are still there, newest first, each named after its first question.
- [ ] The page sends only the new question. Everything said before comes from the database, so nobody can change it.
- [ ] When something fails, the page says what happened and what to do. The question isn't lost.
- [ ] Every reply is stored as a list of blocks. So far there's one kind of block: text.
- [ ] Every message has its time. Every reply also records whether it was completed, stopped or failed, how long it took and how many tokens it used.

**Who can see what**

- [ ] Only the person who started a conversation can list, open or continue it. For everyone else, the answer is the same as for a conversation that doesn't exist.
- [ ] Sign-ins, refused sign-ins, new conversations and refused attempts to open one each leave an audit entry. A change and its entry are saved together or not at all.
- [ ] The chat service can add messages and audit entries, but it can't change or delete them.

**The page**

- [ ] The conversations are on the left and the open one is on the right. On a phone, the list is behind a menu button.
- [ ] The page follows the design system in light and dark. It meets WCAG 2.2 AA and works with the keyboard alone. A screen reader reads a reply once it's complete, not word by word.
- [ ] A fixed line says: "Answers come from an AI and can be wrong. Chats are kept and can be reviewed."
- [ ] All texts are in English and marked for translation. A text that isn't marked fails the checks.
- [ ] The page loads nothing from other servers, not even fonts. HTML in a question or a reply is shown as plain text.

**Ready for more systems**

- [ ] The system's name and title come from a settings file. If the file is wrong or incomplete, nothing starts and the message says why.
- [ ] The tests run two systems with different names next to each other. A session, a token or a conversation from one is worthless in the other.

**Seeing what happens**

- [ ] In the Aspire dashboard, one question can be followed from the BFF through the chat service to the database, with the time to the first word, the total time and the tokens.
- [ ] Telemetry and logs never contain questions, replies, names or access tokens.
- [ ] A stopped reply doesn't count as an error, and tokens are counted once.

**Running and checking it**

- [ ] One command starts everything on a developer's computer. It needs no paid service, and only the sign-in needs the internet.
- [ ] A script sets up a development tenant with the app registrations and made-up people, for one system or for two. Running it again changes nothing.
- [ ] Every pull request is built and tested. That includes the access rules against a real database, every rule that a tool can check, accessibility, vulnerable packages and secrets.
- [ ] On the development Mac, 28 questions a second for ten minutes and then 80 a second for ten minutes are all answered word by word. That's the average and the peak of 10,000 people. For 95 of 100 questions, our own programs add less than 0.2 seconds before the first word.
- [ ] Changes reach `main` only through a pull request whose checks pass.
- [ ] The repository contains no secrets and nothing about the company.

**Not in this part:** documents, departments and levels, search, an LLM, notifications, compliance monitoring, a second agent, deleting conversations, languages other than English, and running in Azure.

## Arrival decisions

### D1. The documents agent comes first, in six parts
Why: documents are the simplest data, because we store them ourselves. Each part ends with something to try, and each file may improve what came before. Search comes before the LLM, because an answer can only be as good as the passages behind it.
Not taken: one file for the whole foundation, too big to review. Testing answer quality before anything else: who may see what shapes every part and is the hardest thing to add later, so it goes first. Notifications before the LLM: until real people use the app, a list of waiting documents is enough.

### D2. The same programs run as many systems
Why: every application that should be intelligent gets its own agent, page and data. If the name and everything else that differs comes from settings, the next system needs no new code, and a failure stays in one system. The tests run two from the start, because code that has only ever seen one system quietly assumes that there is only one.
Not taken: one large system for the whole company, where one wrong setting shows everything to everyone. A copy of the code for each system, where every fix has to be made many times. Making it general later, when every such assumption has to be found again.

### D3. The BFF signs people in, and the services behind it hold every rule
Why: tokens stay out of the browser, and each rule exists once. A service has a controller, a business and a data layer. The BFF has controllers and a library that calls the services, because more of them will follow. Since the browser sends the session cookie by itself, the BFF refuses requests from other websites.
Not taken: the browser calling the services directly, which puts tokens within reach of scripts. BFF and chat service in one program, which gives the program with the public address access to the database.

### D4. The chat service is a service of its own, with its own database
Why: chats, documents, search and compliance change for different reasons and need different protection. No service ever reads the database of another one. This is the first of them, and the others arrive with their parts.
Not taken: one API and one database for everything, our first plan. One wrong setting there would open all data at once, and every change of a table would touch everything.

### D5. The BFF forwards replies unchanged, word by word
Why: a reply can take a while, so people should see it grow. It only flows from the server to the browser, so server-sent events are enough. In a test, Stop in the browser ended the work in the service behind the BFF at the same moment. Closing the tab looks the same to the server, so it counts as Stop.
Not taken: WebSockets or SignalR, which also carry messages the other way and add parts we don't need here.

### D6. The page sends only the new question
Why: the chat service keeps the conversation. Otherwise someone could change what was said before, or bring back an answer that they may no longer see.
Not taken: AG-UI, an open standard for chat pages. There, the page sends the whole conversation each time, and the server has to believe it.

### D7. A reply is a list of blocks
Why: later replies hold sources, tables and numbers next to text. With blocks from the start, no old conversation ever has to be converted. The page draws only kinds of blocks it knows, so a reply can't put anything else on it.
Not taken: one text per message. HTML inside a reply, where one trick could show a false sign-in form. Choosing the format for tables now, because the first one arrives with the second agent.

### D8. Entra ID for sign-in, with a separate development tenant
Why: it's what the company will use, and made-up people keep real employees out of development. Each system has its own app registrations, so a token for one is worthless in another. The setup is a script, so it can be repeated for the next system and for the company's tenant.
Not taken: Keycloak, one more server to run. The company's tenant from the start, which would put real people into development. A fake sign-in for development, because one that reached production would let anyone in.

### D9. The chat service knows people only by their IDs
Why: it needs nothing else. The page takes the person's name from their sign-in. Tenant ID and object ID never change, while names and email addresses do. A table of people comes with part 2, because departments and documents need one.
Not taken: storing names next to the chats, a second copy that can be out of date. A background job that copies all users from Entra, which holds data the app doesn't need.

### D10. Conversations live in Azure SQL, one row per message
Why: compliance will ask across everyone's chats, for example which answers used a leaked document. In a test with 50 million answers, about three months' worth, one index found the 2,500 that used one document in about 2 ms. Rights are set per table, so the chat service can only add messages and audit entries, never change them, and still saves both together. The same engine runs on a developer's computer, so access rules and load can be tested there. On the development Mac, it saved 4,585 questions with replies a second in this layout. We plan for 80 at peak.
Not taken: Cosmos DB, which would also work. But a question across all chats goes to every part of it, which Microsoft [advises against above 100 GB](https://learn.microsoft.com/azure/cosmos-db/how-to-query-container), and we expect 300 GB a year. Rights are set for [a whole container](https://learn.microsoft.com/azure/cosmos-db/how-to-connect-role-based-access-control), so a service that can rename a conversation could also change its messages and its audit entries. The [emulator](https://learn.microsoft.com/azure/cosmos-db/emulator-linux) checks no rights and has no normal indexes yet. Cosmos DB becomes the better choice once one database can't take all the writes, or several regions have to write at the same time. PostgreSQL, because Azure SQL covers both kinds of search we plan and fits the rest of Azure. One growing JSON document per conversation, because each new message would change what's already stored instead of only adding to it.

### D11. A stand-in gives a fixed test reply
Why: every layer can be built and tested before an LLM adds its own uncertainty. The stand-in sits behind the same interface as the LLM, so only the stand-in is replaced later. It writes about as fast as a quick LLM, so the load tests are realistic.
Not taken: a reply made up in the page, which tests nothing behind it. A local LLM from the start, because wrong answers and broken plumbing would be hard to tell apart.

### D12. The agent is a library of its own inside the chat service
Why: it's built with Microsoft Agent Framework and can't reach the database, so it can't bypass the access rules. A build check enforces this. Later it gets data only through tools that check the person again. The chat service only knows "ask the agent, get its reply piece by piece". So in another system, a ready-made agent can take its place.
Not taken: agent code in the business layer, where nothing would keep it away from the data. One more service just for the agent, because the chat service already is that service: every later agent runs in its own copy of it.

### D13. Only the person who asked can open a conversation
Why: people ask about personal matters. A refused request looks like a missing conversation, so nobody can find out that it exists. Compliance gets a way in with part 6, through a case that a second member approves.
Not taken: access for administrators of the app, who don't need chats for their work.

### D14. Every change saves its audit entry in the same step
Why: a log that starts later has a hole at the beginning, and this way no change can happen without its entry. The BFF has no database, so it reports sign-ins to the chat service. With part 6, all entries travel into one log shared by all systems, which nobody can change, not even an administrator. That's early enough, because real employees only come after part 6. Entries hold IDs only, because that shared log can never forget a name.
Not taken: a table in each service that can only grow, our first plan. It could never get smaller, and with 10,000 people it would gain hundreds of millions of rows a year. Writing straight into a shared log, because then nobody could chat while it's down. Starting with part 6.

### D15. Telemetry gets numbers and IDs, never texts
Why: every access to a chat then follows our rules and shows up in the audit log. From part 4 on, everything the LLM gets and returns is kept in our own storage, and telemetry points to it.
Not taken: the texts in Azure Monitor's protected table, a second way to the chats that can't ask for a reason and doesn't show up in our audit log.

### D16. Access rules are tested through the real service and database
Why: each rule is tested with a made-up person who may and one who may not. In a trial, this caught a filter broken on purpose, and 240 checks took 0.3 seconds. The test sign-in exists only in the test project.
Not taken: an in-memory database, which behaves differently from Azure SQL. Real sign-ins in automated tests, which need stored passwords. Real sign-in is checked by hand before a release.

### D17. Everything runs on one computer first, also at full size
Why: one command starts everything. Our own programs run directly on the computer, where a change shows up quickly and can be debugged. The database and other helpers run in containers with rootless Podman. The database engine is the same as in Azure, and no paid service is needed. In a test, the development Mac carried 80 questions a second with a stand-in for the LLM. That test left out the BFF and the sign-in, so this part repeats it with them. Each later part can prove early that it's still fast enough.
Not taken: starting each program by hand. Our own programs in containers too, which is closer to Azure, but every change would need a new image first. A shared development database in Azure, which needs a connection. Load tests only before go-live, when a slow design is expensive to change.

### D18. The page uses Angular Material with a calm, neutral look
Why: black, white and grey, with colour only where it means something. Material comes from the Angular team and has the forms, lists and dialogs the app will need. The wording is plain. Fonts come from our own server, so no employee's browser contacts Google.
Not taken: Material's standard look, and a look close to Microsoft 365.

### D19. English now, ready for French and Kannada
Why: other languages are required later, and marking texts from the first page is cheap. A missing translation stops the build.
Not taken: Transloco, which switches the language without a reload but puts keys instead of sentences into the code. Marking texts later, which means going through every page again.

### D20. The conversation list stays visible on the left
Why: people know this layout from Teams and other chat tools, and going back to an earlier question takes one click.
Not taken: the list behind a button on every screen, which gives the chat more room but hides that earlier conversations exist.

### D21. Every member of the tenant can sign in, guests can't
Why: the documents agent is for all employees. Guests are people from outside, and the app will hold internal documents.
Not taken: a list of allowed people, which someone has to keep up to date. Entra can still switch it on for a pilot, or for a later agent that isn't for everyone.

### D22. A session lasts 8 hours at most
Why: that covers a working day, and signing in again rarely needs a password because Entra remembers the person.
Not taken: sessions that are renewed without end, which stay open on a forgotten computer.

### D23. Conversations can't be deleted or renamed yet
Why: deleting has to respect retention and holds, which come with part 6. The first question is a good enough name.
Not taken: a delete button now, which would remove what the company may have to keep.

### D24. Messages are only added, never changed
Why: what was asked and answered has to stay as it was, or nobody could check it later. The database doesn't let the chat service change them, so not even a mistake in our code can rewrite a conversation. In a test, saving worked, while every attempt to change or delete a message was refused. Each message has its own time, because a conversation can go on for weeks and a compliance case covers a certain period. Deleting old chats, from part 6 on, is a separate job with its own rights.
Not taken: a rule that exists only in our code, where one mistake is enough to break it. A table that not even an administrator can change, because nothing in it could ever be deleted, and chats have to go once their time is over.

### D25. Each answer keeps the list of documents behind it
Why: nobody can tell for certain which document led an LLM to its answer, only which ones it was given. So from part 4 on, each answer keeps all of them with their exact version, and marks the ones the LLM cited. That's how we find every answer a leaked document may have influenced, and how we hide old answers when someone loses access. Documents behind earlier answers in the conversation count too, because the LLM gets those answers again with a follow-up question. In a test, 2 of 24 follow-up answers repeated a fact from an earlier one without naming its source. The list gets its own table, so nothing saved before has to change.
Not taken: only the documents the LLM cites, because the others may have influenced the answer as well. Only the full record of each LLM call, because that's one file per answer, and nobody can search hundreds of millions of files for one document.

### D26. What a tool can check, a tool checks
Why: for an agent, a written rule is only a request. In a test with a local LLM, an Angular component still broke our written rules about four times. The LLM fixed what a check reported, and what the check missed stayed wrong. So each standard names its check, and a second agent reviews every change before the engineer does. Rules for later parts wait until those parts are designed, because they're the likeliest to change, and agents follow an outdated rule too.
Not taken: written rules alone. All ADRs at once, including those for later parts.

## Settles

The ADRs, the standards and the design system go into the decisions pull request. What's agreed for later parts becomes an ADR when that part is designed.

**ADRs this part needs**

- One design runs as many systems: every application that should be intelligent gets its own agent, page and data
- Everything is developed and load-tested on one computer first. Aspire starts our own programs directly, and the database and other helpers in containers with rootless Podman.
- Angular for the app
- .NET 11 for all services
- The BFF signs people in, and the services behind it hold every rule
- Each service has its own database, and no service reads another one's
- Entra ID for sign-in, departments and levels from linked Entra groups, and the app roles Administrator and Compliance
- Azure SQL for the data of the services, Blob Storage for files and full LLM records, Cosmos DB for an agent's own working data once it needs some
- EF Core 11 for all access to Azure SQL
- NgRx SignalStore for state that several components share
- Angular's own translation from the first page on
- The agent is a library inside the chat service, built with Microsoft Agent Framework, without direct access to a database. A ready-made agent can take its place.
- The page sends only the new question, and the chat service keeps the conversation. It can add messages, but never change or delete them.
- An answer is a list of blocks, and the page draws only the kinds it knows
- Only the person who asked can open a conversation, except for a compliance case that a second member has approved
- Every LLM call is recorded in full in our own storage, and telemetry gets numbers and an ID
- Each reply records its outcome, its time, its tokens and every document the LLM was given, cited or not, and reports use these numbers
- Every change saves its audit entry in the same step, and one shared log that nobody can change collects them from all systems
- A public repository, and a separate private one for deployment

**For `AGENTS.md`**

- What counts when designs compete, in this order: who may see what, right answers, easy to extend, speed, easy to look after. Cost doesn't decide.
- Before the engineer sees a change, all checks pass, and a second agent that hasn't seen it being written has reviewed it

**Agreed for later parts, not ADRs yet**

- A document's place decides who approves it, and its chosen audience decides who can open it
- The owner of a file decides who may read it, and our search can work for files that live in another application
- A translation belongs to its original, and search and the agent read only the original
- A separate background service reads and vectorizes uploaded files
- Regular search and AI mode use one search service, and people choose for each question
- Services tell each other what happened through events, with Dapr over Azure Service Bus, and save each event together with the change
- A notification service owns emails and alerts in the app
- Emails go through SharpMail, which we improve at its source instead of working around it
- Nothing is really deleted until the retention period ends, and a hold blocks deletion beyond that
- One monitoring service of our own for compliance, shared by all systems
- Agents reach data only through MCP, with tools that only read
- Nobody connects to the database of a company application
- Ready-made agents join our own ones where they know their data better, first the one of Snowflake or Databricks for business numbers
- A2UI describes tables and everything after them, in three steps: first showing data, then sorting and filtering, later forms
- One orchestrator asks the agents, owns no data and decides about no access, and agents talk to each other through A2A
- Azure Container Apps for hosting, with only the BFF reachable from outside

**Standards, each with what checks it**

| Standard | Checked by |
|---|---|
| Controllers contain no logic | an architecture test, and a reviewer |
| Every access rule has two tests: one person who may, and one who may not | a test that finds endpoints without them, and a reviewer |
| Services send codes, and the app turns them into sentences. Emails are the only exception. | a test of all error answers |
| "Not allowed" gets the same answer as "not found" | an analyzer that bans the 403 answer, and the access tests |
| Every text in the app is marked for translation | ESLint and the build |
| Colours, fonts and sizes come from the theme, and Material is changed only through its supported settings | Stylelint |
| RxJS only for things that arrive over time | ESLint |
| No secrets and nothing about the company in the repository | GitHub and a scan of every pull request, and a reviewer |

**Design system**

- A new design system of level `guidelines`: Angular Material, the calm and neutral look in light and dark, Public Sans and Noto Sans Kannada, the plain voice, and WCAG 2.2 AA
