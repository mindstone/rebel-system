---
description: "Connect your n8n instance to run, build, and manage workflow automations from Rebel"
---

# n8n

Run and manage your n8n workflows from inside Rebel. n8n is a workflow automation platform — connect it once and ask Rebel to trigger automations, draft new ones, or check on recent runs.


In **Settings → Connectors**, look for **n8n (Community)**. This community connector helps you build workflows, validate them, and manage them on your n8n instance. The official n8n connector isn't currently offered for new connections.


## What You Can Do

- **Test an automation** — "Test my 'Notify on new lead' workflow with this contact data"
- **Build a new workflow** — "Build a workflow that watches my Gmail inbox for invoices and posts them to Slack"
- **Manage workflows** — Create, update, list, or delete workflows on your n8n instance
- **Check on recent runs** — "Did the nightly sync finish? Show me the last 5 executions"
- **Templates & guidance** — "Find a template that turns webhook events into CRM updates"
- **Validate before deploying** — "Validate my new workflow JSON"
- **Data tables** — Create tables and manage their rows


## Setup

You'll need an **n8n API key** (any n8n version 0.183+ works, including older self-hosted instances).

1. **Generate an API key in n8n** — Sign in to n8n, click your avatar (bottom-left), go to **Settings → n8n API**, then **Create an API key**. Copy it immediately — n8n only shows it once.
2. In Rebel, open **Settings → Connectors**
3. Find **n8n (Community)** and click **Set up**
4. Fill in:
   - **n8n Base URL** — your n8n root URL (e.g. `https://your-tenant.app.n8n.cloud`)
   - **n8n API Key** — the key you just copied
5. Click **Set up with Rebel**

The connector runs on your computer, using the Node.js that comes with Rebel, so there's nothing extra to install.


## Tips

- **Permissions are inherited**: Your API key has your n8n account's permissions.
- **Start from a template**: Ask Rebel to find a workflow template, then adapt and validate it before deploying.


## Troubleshooting

- **"npx command not found"**: Rebel brings its own Node.js, so this shouldn't happen. Quit and reopen Rebel; if it keeps happening, install the latest Rebel.
- **"Invalid API key"**: Double-check the key — copy errors are common. If unsure, generate a fresh one in n8n.


## See Also

- [MCP-tools-and-other-knowledge-sources](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md) — overview of all connectors
- [n8n.io](https://n8n.io) — the n8n platform itself
