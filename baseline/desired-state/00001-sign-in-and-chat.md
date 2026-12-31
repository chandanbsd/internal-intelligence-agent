# 00001 Sign-in and chat page
date: 2026-12-30

The first of five parts of an internal assistant that will answer employees' questions from company documents:

1. **Sign-in and chat page** (this file)
2. Departments and documents
3. Answers from documents, with a local LLM
4. Notifications
5. Compliance monitoring

Each part gets its own file here. This one builds everything a question passes through, with a fixed test reply where the LLM will be.

## End state

A made-up employee signs in, asks a question and sees a test reply arrive word by word. They find the conversation again later, and nobody else can open it.

```mermaid
flowchart TB
    app["Angular app"] --> bff["BFF<br/>sign-in and session"]
    entra["Entra ID<br/>development tenant"] -->|identity| bff
    bff --> api["API<br/>all rules"]
    api --> bot["Assistant library<br/>fixed test reply"]
    api --> sql[("Azure SQL<br/>people, conversations,<br/>audit log")]
```

*Everything goes through the API, so each rule lives in one place.*

```mermaid
sequenceDiagram
    actor P as Person
    participant B as BFF
    participant A as API
    participant D as Azure SQL
    P->>B: Question
    B->>A: Question with the<br/>person's token
    A->>D: Save the question
    loop word by word
        A-->>B: Next word
        B-->>P: Next word,<br/>unchanged
    end
    A->>D: Save the reply
```

*The question is saved before the reply starts. If the person presses Stop, the words so far are saved and marked as stopped.*

```mermaid
erDiagram
    PERSON ||--o{ CONVERSATION : owns
    CONVERSATION ||--o{ MESSAGE : contains
    PERSON |o--o{ AUDIT_ENTRY : causes
    PERSON {
        guid tenant_id
        guid object_id
        string name
    }
    CONVERSATION {
        string title
        datetime started_at
    }
    MESSAGE {
        string author
        string text
        string outcome
        int duration
        int tokens
    }
    AUDIT_ENTRY {
        datetime at
        string action
        guid subject_id
    }
```

*An audit entry holds IDs only: no names and no chat text.*

**Signing in**

- [ ] Someone from the development tenant signs in with Entra ID and lands on the chat page. Without signing in, nobody gets any data from the BFF or the API.
- [ ] The first sign-in creates one row for the person, identified by tenant ID and object ID.
- [ ] The browser never gets a token. It has a session cookie that scripts can't read.
- [ ] Guest accounts are refused with a clear message.
- [ ] A session ends when the person signs out, and after 8 hours at the latest.

**Chatting**

- [ ] The person starts a conversation, asks a question and sees the reply arrive word by word. The reply says that no LLM is connected yet.
- [ ] Stop ends the reply at once. The words so far stay in the conversation, marked as stopped.
- [ ] After a reload or a new sign-in, the person's conversations are still there, newest first, each named after its first question.
- [ ] When something fails, the page says what happened and what to do. The question isn't lost.
- [ ] Every reply records whether it was completed, stopped or failed, how long it took and how many tokens it used.

**Who can see what**

- [ ] Only the person who started a conversation can list or open it. For everyone else, the answer is the same as for a conversation that doesn't exist.
- [ ] The audit log records sign-ins, refused sign-ins, new conversations and refused attempts to open one.
- [ ] The database refuses to change or delete an audit entry, even for its administrator.

**The page**

- [ ] The conversations are on the left and the open one is on the right. On a phone, the list is behind a menu button.
- [ ] The page follows the design system in light and dark. It meets WCAG 2.2 AA and works with the keyboard alone.
- [ ] A fixed line says: "Answers come from an AI and can be wrong. Chats are kept and can be reviewed."
- [ ] All texts are in English and marked for translation. A text that isn't marked fails the checks.

**Seeing what happens**

- [ ] In the Aspire dashboard, one question can be followed from the BFF through the API to the database, with the time to the first word, the total time and the tokens.
- [ ] Telemetry and logs never contain questions, replies, names or access tokens.
- [ ] A stopped reply doesn't count as an error, and tokens are counted once.

**Running and checking it**

- [ ] One command starts everything on a developer's computer. It needs no paid service.
- [ ] A script sets up a development tenant with the app registrations and made-up people. Running it again changes nothing.
- [ ] Every pull request is built and tested. That includes the access rules against a real database, translation marks, accessibility, vulnerable packages and secrets.
- [ ] Changes reach `main` only through a pull request whose checks pass.
- [ ] The repository contains no secrets and nothing about the company.

**Not in this part:** documents, departments and levels, an LLM, notifications, compliance monitoring, deleting conversations, languages other than English, and running in Azure.

## Arrival decisions

### D1. Build in five parts, with the LLM third
Why: each part ends with something to try. How good the answers are is the biggest unknown, so the LLM comes as soon as there are documents to answer from.
Not taken: notifications before the LLM, because until real people use the app a list of waiting documents is enough. One file for the whole foundation, too big to review. Testing answer quality before anything else, because the engineer wants the foundation first.

### D2. The BFF signs people in and the API holds every rule
Why: tokens stay out of the browser, and each rule exists once. The API has a controller, a business and a data layer. The BFF has controllers and a library that calls the APIs, because more APIs will follow.
Not taken: the browser calling the API directly, which puts tokens within reach of scripts. BFF and API in one program, which mixes sign-in with the rules.

### D3. The BFF forwards replies unchanged, word by word
Why: a reply can take a while, so people should see it grow. It only flows from the server to the browser, so server-sent events are enough. Tested, including that Stop in the browser ends the work in the API.
Not taken: WebSockets or SignalR, which also carry messages the other way and add parts we don't need here.

### D4. Entra ID for sign-in, with a separate development tenant
Why: it's what the company will use, and made-up people keep real employees out of development. The setup is a script, so it can be repeated for the company's tenant.
Not taken: Keycloak, one more server to run. The company's tenant from the start, which would put real people into development.

### D5. A person's row is created on their first sign-in
Why: the app needs only people who use it. Tenant ID and object ID never change, while names and email addresses do.
Not taken: a background service that copies all users from Entra, which holds data the app doesn't need and can be out of date.

### D6. Conversations live in Azure SQL, one row per message
Why: conversations, access rules and later the text passages for search belong together. In a test with 5 million messages, a year for 1,000 people, opening a conversation took under a millisecond.
Not taken: Cosmos DB with one growing item per conversation, which slowed from 5 to 60 ms after 1,000 messages. PostgreSQL, because Azure SQL covers both kinds of search we plan and fits the rest of Azure.

### D7. A stand-in gives a fixed test reply
Why: every layer can be built and tested before an LLM adds its own uncertainty. The stand-in sits behind the same interface as the LLM, so only the stand-in is replaced later.
Not taken: a reply made up in the page, which tests nothing behind it. A local LLM from the start, because wrong answers and broken plumbing would be hard to tell apart.

### D8. The assistant is its own library inside the API
Why: it's built with Microsoft Agent Framework and gets data only through the API's business layer, so it can't bypass the access rules. A build check enforces this. More agents can be added next to it.
Not taken: a separate service now. An agent gets one when it has its own secrets, its own team or its own load.

### D9. Only the person who asked can open a conversation
Why: people ask about personal matters. A refused request looks like a missing conversation, so nobody can find out that it exists. Compliance gets a way in with part 5, through a case that a second member approves.
Not taken: access for administrators of the app, who don't need chats for their work.

### D10. The audit log starts now and can't be edited
Why: a log that starts later has a hole at the beginning. Azure SQL can refuse changes to a table even for its administrator, and in a test this cost no speed. Because entries can never be deleted, they hold IDs only. Later, only columns that may stay empty can be added, so the ones every entry needs are planned for all five parts now.
Not taken: a normal table, which an administrator could edit. Event Hubs as the log, because it forgets events after days. Starting with part 5.

### D11. Chats are kept in full in our database, and telemetry points to them
Why: every access to a chat then follows our rules and shows up in our audit log. Telemetry gets the numbers and an ID that leads to the full record. With part 3, that record also holds everything the LLM was given.
Not taken: the text in Azure Monitor's protected table, a second way to the chats that can't ask for a reason and doesn't show up in our audit log.

### D12. Access rules are tested through the real API and database
Why: each rule is tested with a made-up person who may and one who may not. In a trial, this caught a filter broken on purpose, and 240 checks took 0.3 seconds. The test sign-in exists only in the test project.
Not taken: an in-memory database, which behaves differently from Azure SQL. Real sign-ins in automated tests, which need stored passwords. Real sign-in is checked by hand before a release.

### D13. The page uses Angular Material with a calm, neutral look
Why: black, white and grey, with colour only where it means something. Material comes from the Angular team and has the forms, lists and dialogs the app will need. The wording is plain.
Not taken: Material's standard look, and a look close to Microsoft 365.

### D14. English now, ready for French and Kannada
Why: other languages are required later, and marking texts from the first page is cheap. A missing translation stops the build.
Not taken: Transloco, which switches the language without a reload but puts keys instead of sentences into the code. Marking texts later, which means going through every page again.

### D15. Aspire starts everything locally with rootless Podman
Why: one command, no paid service, and the same database engine as in Azure.
Not taken: starting each program by hand. A shared development database in Azure, which costs money and needs a connection.

### D16. The conversation list stays visible on the left
Why: people know this layout from Teams and other chat tools, and going back to an earlier question takes one click.
Not taken: the list behind a button on every screen, which gives the chat more room but hides that earlier conversations exist.

### D17. Every member of the tenant can sign in, guests can't
Why: the tool is for all employees. Guests are people from outside, and the app will hold internal documents.
Not taken: a list of allowed people, which someone has to keep up to date. It can still be switched on in Entra for a pilot.

### D18. A session lasts 8 hours at most
Why: that covers a working day, and signing in again rarely needs a password because Entra remembers the person.
Not taken: sessions that are renewed without end, which stay open on a forgotten computer.

### D19. Conversations can't be deleted or renamed yet
Why: deleting has to respect retention and holds, which come with part 5. The first question is a good enough name.
Not taken: a delete button now, which would remove what the company may have to keep.

## Settles

All decisions below were made in the same brainstorm. They go into the decisions pull request together, including those for later parts. While a later part is being designed, it can still challenge them.

**ADRs this part needs**

- Angular for the app
- .NET 11 for the BFF, the API and all other services
- Aspire with rootless Podman runs everything locally
- The BFF signs people in, and the API holds every rule
- Entra ID for sign-in, departments and levels from linked Entra groups, and the app roles Administrator and Compliance
- Azure SQL for people, access rules, conversations and document information, Blob Storage for PDF files, Cosmos DB for an agent's own working data once it needs some
- EF Core 11 for all access to Azure SQL
- NgRx SignalStore for state that several components share
- Angular's own translation from the first page on
- The assistant is a library inside the API, built with Microsoft Agent Framework, without direct access to the database
- Only the person who asked can open a conversation, except for a compliance case that a second member has approved
- Every LLM call is recorded in full in our database, and telemetry gets numbers and an ID
- Each reply records its outcome, documents, time and tokens, and reports use these numbers
- An append-only audit log from the first day
- A public repository, and a separate private one for deployment

**ADRs for later parts**

- A document's place decides who approves it, and its chosen audience decides who can open it
- A translation belongs to its original, and the chatbot reads only the original
- A separate background service reads and vectorizes uploaded files
- Services tell each other what happened through events, with Dapr over Azure Service Bus, and save each event together with the change
- A notification service owns emails and alerts in the app
- Emails go through SharpMail, which we improve at its source instead of working around it
- Nothing is really deleted until the retention period ends, and a hold blocks deletion beyond that
- A separate monitoring service for compliance
- Azure Container Apps for hosting, with only the BFF reachable from outside

**Standards**

- Controllers contain no logic
- Every access rule has two tests: one person who may, and one who may not
- The API sends codes, and the app turns them into sentences
- "Not allowed" gets the same answer as "not found"
- Every text in the app is marked for translation
- Colours, fonts and sizes come from the theme, and Material is changed only through its supported settings
- RxJS only for things that arrive over time
- No secrets and nothing about the company in the repository

**Design system**

- A new design system of level `guidelines`: Angular Material, the calm and neutral look in light and dark, Public Sans and Noto Sans Kannada, the plain voice, and WCAG 2.2 AA
