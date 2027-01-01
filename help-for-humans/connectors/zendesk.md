---
description: "Connect Zendesk (Beta) to search and manage support tickets — needs a Zendesk admin to set up"
---

# Zendesk (Beta)

Access your support queue from Rebel: search tickets, create and update them, add public replies or
internal notes, apply macros, and browse views, organizations, and Help Center articles.

> **Beta.** Zendesk is newly back and still settling in. If something doesn't work, please tell us via
> **Help → Feedback & bugs** — a quick report genuinely helps us fix it.


## Before you start: you'll need a Zendesk admin

Setting up Zendesk uses an **API token**, and only a **Zendesk admin** can create one. If you're not an
admin, ask yours to enable API token access and create a token for you (or to run the setup steps below).
This is a Zendesk requirement, not a Rebel one — it's the same for any tool that connects to Zendesk.


## What You Can Do

- **Search** tickets and users, and **export** large result sets
- **Create** tickets with priority, type, tags, and custom fields
- **Update** ticket status, priority, assignee, and group
- **Delete** one ticket after checking the account, ticket ID, and subject
- **Comment** on tickets (public replies or internal notes)
- **Apply macros** to tickets, and **list/search** available macros
- **Browse** views, groups, organizations, and ticket fields — and **run a view** to list its tickets
- **Search Help Center** (Guide) articles so replies can be grounded in your own knowledge base
- **Review CSAT** — list customer satisfaction ratings for solved tickets


### Delete a ticket

You can ask Rebel to remove a ticket, such as a duplicate request, by moving it to **Deleted tickets** in Zendesk. The Zendesk agent whose email you connected to Rebel needs permission to delete tickets. If you're unsure, ask your Zendesk admin.

First, ask Rebel to show you the ticket.

> "Show me the full details of ticket 12345 from acme.zendesk.com, including the exact subject. Don't delete it yet."

Check the Zendesk account, ticket ID, and exact subject. If anything looks wrong or you're unsure, stop there. Once you're sure it's the right ticket, include all three in your request.

> "Delete ticket 12345 from acme.zendesk.com. The subject is 'Duplicate login request'."

Rebel checks the ID and subject again in that account just before deleting. If either has changed or the subject is blank, Rebel won't delete the ticket.

Restoring a ticket requires Zendesk permission and isn't always possible. If you might need the ticket again, check with your Zendesk admin before deleting it.

If you stop Rebel partway through or Rebel can't confirm the deletion, look for the ticket in **Deleted tickets** in the same Zendesk account before trying again. If you can't see that list, ask your Zendesk admin to check.


## Setup

1. Open **Settings → Connectors** and find **Zendesk**, then click **Set up with Rebel**
2. Click **Open Zendesk** to go to your Admin Center
3. Go to **Apps and integrations → APIs → Zendesk API**
4. Enable **Token Access** if it isn't already on
5. Click **Add API token** and copy it immediately (Zendesk only shows it once)
6. Back in Rebel, enter your **subdomain** (e.g. `acme` for `acme.zendesk.com`), your **agent email**, and
   the **API token**, then connect

Rebel checks the credentials with Zendesk before saving, so you'll know right away if something's off.
Rebel stores your token on this device. With Cloud Continuity off, it stays here. With your own provider, it is copied to a machine 100% under your control and Mindstone does not get it. With Mindstone Cloud, Mindstone holds a copy and never looks at it. For a manual connection, Rebel cannot verify who operates the configured machine.

> **Desktop only for now.** During Beta, Zendesk is set up and runs on the desktop app. Cloud and mobile
> can't use it yet.


## Tips

- **Quick ticket lookup**: "find ticket #12345" or "show open tickets assigned to me"
- **Search syntax**: Zendesk query syntax works — `status:open priority:high` or `requester:customer@example.com`
- **Large exports**: for datasets beyond 1000 results, Rebel can export and batch-fetch everything
- **Internal notes**: say whether a comment should be a public reply or an internal note
- **Custom fields**: Rebel can discover your custom ticket fields and use them when creating or updating tickets


## See Also

- [MCP-tools-and-other-knowledge-sources](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md) — overview of all connectors
