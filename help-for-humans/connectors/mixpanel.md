---
description: "Connect Mixpanel so Rebel can answer questions about product analytics — user events, cohorts, retention, funnels, and saved insights"
---

# Mixpanel

Connect Mixpanel so Rebel can answer questions about your product analytics — what individual users did, how cohorts retain, how funnels convert, what your saved insights say — without you logging into the Mixpanel dashboard.

Rebel connects through Mixpanel's official connector. Sign in through your browser; no service account credentials are needed. The connector can both read and edit data in projects you already have access to.


## What You Can Do

- **Analytics queries** — insights, funnels, retention, and how people move through your product
- **Events and properties** — browse names and values, and edit their descriptions and definitions
- **Dashboards and saved reports** — read results, create or update dashboards, duplicate them, or delete them
- **Metrics and experiments** — create, update, and review them
- **Session replays** — fetch replay data for a user


## Setup

1. Make sure your Mixpanel organisation allows MCP connections. If sign-in fails, ask your Mixpanel admin whether MCP is turned on for your organisation; the change can take a few minutes to apply.
2. In Rebel, open **Settings → Connectors → Mixpanel** and choose your region: **US**, **EU**, or **India**.
3. Click **Set up with Rebel**. Your browser opens Mixpanel sign-in.
4. Sign in, review the permissions, click **Allow**, and return to Rebel.

**Which region am I on?** US uses `mixpanel.com`, EU uses `eu.mixpanel.com`, and India uses `in.mixpanel.com`.


## Example Questions

- "How many distinct users signed up between May 1 and May 15?"
- "Show me the activation funnel for last quarter"
- "What's the week-2 retention for our March signup cohort?"
- "Create a dashboard for signups"
- "What country codes have we seen on Purchase events?"


## Good to Know

This connection can change your Mixpanel project. Deleting a dashboard permanently removes it. Your existing Mixpanel permissions still apply.


## Troubleshooting

- **Can't connect?** Ask your Mixpanel admin whether MCP is turned on for your organisation, give a recent change a few minutes, and confirm you selected the right region.
- **A project is missing?** Check that your Mixpanel account has access to it.


## See Also

- [Connectors guide](rebel://library/rebel-system%2Fhelp-for-humans%2Fmcp-connectors-tools-and-integrations.md)
- [Python-script approach](rebel://library/rebel-system%2Fhelp-for-humans%2FMixpanel-API-access.md) — for when you'd rather script your own queries
