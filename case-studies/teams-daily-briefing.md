# Morning briefing in Microsoft Teams

A 40-person US CPA and registered investment advisory firm. I designed and built this using n8n Cloud, Microsoft Graph, Microsoft Entra ID, Exchange Online, Anthropic Claude, Power Automate, Copilot Studio, Microsoft Teams, Zoho Projects, Adaptive Cards and JavaScript.

## The problem

People started each day checking their calendar, inbox and project tasks in separate places. Leadership wanted one Teams message each morning with the day's meetings, any schedule conflicts, the emails that actually need that person to do something, and the project tasks that are ready to work on.

## How it works

A scheduled n8n workflow builds a briefing for each enabled user and sends it as one Adaptive Card from the firm's internal Copilot Studio agent in Teams.

```text
Schedule trigger
      |
Enabled users (n8n Data Table)
      |
Loop, one user at a time
      |
      +----------------------+-----------------------+
      |                      |                       |
Graph calendar          Graph inbox             Zoho Ready Tasks
      |                 (previews only)          digest email
      |                      |                       |
Deterministic           Dedupe threads          HTML table
conflict checks              |                  extraction
      |                 Claude Haiku                 |
      |                 first-pass triage            |
      |                      |                       |
      |                 Fetch full body for          |
      |                 selected emails only         |
      |                      |                       |
      |                 Claude Sonnet                |
      |                 action analysis              |
      +----------+-----------+-----------------------+
                 |
        Build Adaptive Card
                 |
        Power Automate bridge
                 |
        Posted in Teams by the internal agent
```

## Design decisions

### Claude only handles judgment calls

Claude decides whether an email needs the recipient to act, how urgent it is, and what the next step is. Everything else, including calendar conflicts, task parsing, routing, authentication and building the card, is regular logic. Those have one right answer, so running them through a model would only add cost and another way to get them wrong.

### Two passes to keep token costs down

The workflow pulls message previews first and collapses duplicate threads. Claude Haiku screens the previews and leans toward including borderline emails. Only the emails that pass get their full body fetched, and only those go to Claude Sonnet for the final call. My first version sent whole inboxes to the model. This cut token use a lot, and full email content stays out of the pipeline unless it's needed.

### Mailbox access limited to approved users

Graph uses application permissions, which on their own would let the app read every mailbox in the tenant. An Exchange Online application access policy tied to a mail-enabled security group limits it to approved users.

### One credential per API

Graph and Power Automate each have their own OAuth credentials and scopes. An early run failed because it sent a Power Automate token to Graph. The token was valid, but it had been issued for Power Automate.

### Reusing what already existed

Zoho Projects already emails a daily Ready Tasks digest, so the briefing reads that email instead of adding a second Zoho integration. If the digest arrived with no tasks, the card says so. If it hasn't arrived yet, the card says that instead, so a late email doesn't look like an empty task list.

### Set up for more than one user

It started as a pilot for one partner. I moved the user settings (delivery address, time zone, lookback window, priority threshold) into an n8n Data Table so anyone can be added. Users run one at a time, which avoids mailbox concurrency limits and Graph throttling and keeps each person's data separate.

### Each layer on the platform that handles it best

I started building in Power Automate and moved the orchestration to n8n, which handles HTTP calls, loops and data transformation better. Power Automate is still there as a small delivery step, because it can post as the Copilot Studio agent and n8n can't.

## Problems I diagnosed along the way

- `403 ErrorAccessDenied` from the Exchange access policy, which I had to tell apart from Entra group membership issues and policy propagation delays
- `InvalidAuthenticationToken` from a token issued for the wrong audience
- Mailbox concurrency limits and Graph pagination
- False calendar conflicts from holds, buffers and room reservations being counted as meetings
- Claude flagging FYI emails as action items
- Adaptive Cards going over the Teams size limit, fixed by trimming schema fields, repeated action sets and table markup

## Where the data goes

Previews of candidate emails, and full bodies of the ones selected, go to Anthropic's API through n8n Cloud. Anthropic never holds mailbox credentials. The Graph application does the retrieval, and the access policy limits which mailboxes it can reach.

## My role

I owned the requirements, architecture, security model, testing and deployment decisions. Parts of the implementation, including the Graph request syntax, n8n code nodes and the Adaptive Card JSON, were written with AI help.

## Still to do

Isolating failures so one user's error doesn't stop everyone else's briefing, retries with backoff, alerts before credentials expire, and a run log.
