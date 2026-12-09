# Discovery: read every system of record you can

A system of record is any place a team treats as the truth for its work. Companies use different tools for the same job, and new tools appear all the time, so classify by what a system holds and who relies on it, never by brand.

## The principles to classify by

For each connected tool or data source, decide which of these it serves. One tool can serve several.

| Principle | What it holds | What it tells you |
|---|---|---|
| Conversation | Chat workspaces, channels, direct messages, email, shared inboxes, text | Which teams exist, who leads, what they talk about, which surfaces are busy, which bots already post |
| Customers and revenue | Customer records, leads, deals, renewals, quotes, contracts | Sales and success motions, deal owners, where revenue work stalls |
| People and employment | Org charts, titles, managers, hiring pipelines, onboarding | Functions, roles and owners. Treat as confidential |
| Pay and money | Payroll, expenses, invoices, accounting, banking, budgets | Finance and operations work. Treat as confidential. Read structure, never amounts tied to people |
| Documents and knowledge | Shared drives, document sites, wikis, policies, playbooks | Strategy, processes, company policies the guardrails must respect |
| Work tracking | Task trackers, project boards, issue trackers, ticket queues | Engineering, operations and project work, and where each team files work |
| Product and usage | Product analytics, usage data, sign-ups, feature flags | Adoption, churn signals, product health |
| Support | Help desks, support inboxes, chat widgets, community forums | Repeat questions, customer pain, response times |
| Calendar and meetings | Calendars, meeting notes, call recordings and transcripts | Recurring team rhythms, owners, decisions made in meetings |
| Code and engineering | Repositories, deploys, alerts, incident tools | Engineering functions and the feeds an engineering agent reads |
| Marketing and the public web | Websites, content tools, social accounts, ad accounts, search data | Marketing functions and what the public sees |
| Field and operations | Scheduling, dispatch, inventory, fleet, facilities, clinical or case systems | The real work of businesses that are not software companies |

If a tool fits none of these, it still counts. Name the principle it serves in plain words and add it.

## How to read

1. **Inventory access first.** List every connector, integration, tool and file source available to you. Note which ones fail and the exact error.
2. **Start with conversation.** List every channel in every chat workspace with its purpose, visibility, member count, and activity over the last 14 days. Mark which channels have a person posting and which have only bots. Note every automated poster and how often it posts. Do the same for shared inboxes and role addresses.
3. **Fan out.** Every channel, inbox and document names people, teams, customers, tools and projects. Search those next, across every source. Use many phrasings, not one keyword. Do at least three rounds and stop after a round that finds nothing new. Keep a short log of what you searched and why.
4. **Read the policies.** Find the company's own rules for chat, data classification, acceptable use and AI use. The guardrails and the placement decisions must respect them.
5. **Find live agents.** Look for scheduled AI agents, recurring bot posts and automations already running. These get tune-ups and get folded into the one daily update.
6. **Respect confidentiality while you read.** Read people, pay and money systems only for structure (which functions exist, who owns what). Never copy personal or financial detail into your notes or the document.

## When you cannot read something

Record it in the document's "How we built this" section: the system's principle (not a guess at its contents), why you could not read it, and who probably owns access. Each affected prompt tells Dash to ask that owner for access on its first run. Never treat "could not read" as "does not exist".
