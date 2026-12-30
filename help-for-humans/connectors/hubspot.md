---
description: "Connect HubSpot CRM to search contacts, companies, deals, tickets, products, forms, conversations, Knowledge Base articles, and more"
last_updated: "2026-12-30"
---

# HubSpot

Access your full HubSpot CRM: search and manage contacts, companies, deals, tickets, products, forms, and conversations. Log calls and meetings. View marketing email stats and website analytics. Read and search Knowledge Base articles.


## What You Can Do

**CRM Data**
- **Search** contacts, companies, deals, tickets, tasks, products, and line items
- **Read** detailed records, associations, engagement history and how a record’s fields changed
- **Create** and **update** records across all object types
- **Log** calls and meetings linked to contacts and deals
- **Trace** line items back to their deals, so revenue details don't wander off unsupervised

**Support conversations**
- **Read** Inbox and Help Desk threads alongside related CRM records
- **Reply** by email in a conversation in your HubSpot Inbox
- **Add private notes** to the Inbox thread or its associated Help Desk ticket
- **Manage** supported conversation status and assignments
- Help Desk replies require Service Hub Professional or Enterprise and the signed-in person’s Service or Sales access. We haven’t yet seen a Help Desk reply go through on an account with that plan. If HubSpot denies permission to send a reply, Rebel shows the unsent draft to copy and offers the associated ticket link when available.

**Knowledge Base (requires Service Hub Professional or Enterprise)**
- **Browse** your Knowledge Bases to see what's published and what's in draft
- **Search** articles by keyword or phrase
- **Read** the full content of any article

**Marketing (availability depends on your HubSpot plan and permissions)**
- **Forms**: View form configurations and recent submissions
- **Analytics**: Get website traffic reports by source, location, or campaign
- **Email stats**: Review marketing email performance (opens, clicks, bounces)
- **Email drafts**: Draft and edit unsent marketing emails
- **List campaigns**: Ask Rebel to send a campaign you’ve reviewed to the lists you choose, if your HubSpot plan and permissions allow it. Paid campaign delivery has yet to be verified.

**Sales Operations**
- **Products**: Manage your product catalog (name, SKU, pricing)
- **Line items**: Add products to deals and trace existing line items back to the deals they belong to
- **Pipelines**: View deal and ticket pipeline stages
- **Auto-attribution**: Records created through Rebel are automatically tagged with Rebel attribution and the deal owner


## Setup

1. Open **Settings → Connectors**
2. Find **HubSpot** and click **Set up with Rebel**
3. Sign in to your HubSpot account
4. Authorize Rebel to access your CRM

**More than one HubSpot account?** Add the next one from the same place and choose that account when HubSpot asks. Both stay connected, even if they share a sign-in email. Rebel labels each with HubSpot's name for the account or its account number, so check the label when you approve something.

> **Access level**: Choose read-only or full access in Rebel. HubSpot offers the same available permissions when you connect either mode. You can skip new optional permissions, and Rebel keeps read-only connections read-only. Reconnect once if your older connection lacks newly available permissions.

> **Marketing features**: Some capabilities require a paid Marketing Hub plan. HubSpot may permit draft work on accounts that cannot send campaigns.

> **Knowledge Base features**: Knowledge Base tools require Service Hub Professional or Enterprise. If your account doesn't include this, you'll see a clear message explaining what's needed.


## Tips

- **Natural language search**: Ask "find contacts at Acme Corp" or "show deals closing this month"
- **Add products to deals**: "Add the Enterprise License to the Acme deal" — creates a line item linked to the deal. You can also ask which deal an existing line item belongs to
- **Conversations Inbox**: "Show recent customer conversations about billing" or "Summarise this week's support inbox themes"
- **Form submissions**: "Show me the last 10 submissions for our Contact Us form"
- **Call logging**: "Log a 15-minute call with John about the proposal"
- **Knowledge Base**: "Show me all draft KB articles" or "Find Knowledge Base articles about account setup"


## Troubleshooting

- If HubSpot denies an action, check whether you granted the relevant permission during setup. An older connection may need one reconnect if that permission is now available. If it is already granted, check your account plan and ask your administrator whether the signed-in user and app have access to that action.


## See Also

- [Connectors & Integrations](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md) — overview of all connectors
