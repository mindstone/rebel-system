---
description: "Choose Your Browser, Rebel's Browser or Browserbase for the web task you need."
last_updated: "2026-12-28"
---

# Browser tools

Control web browsers directly from Rebel for tasks like data collection, form filling, research, and workflow automation.

Rebel uses a browser when a task needs a web page, including when its web search is blocked; then it goes straight to the sites that matter rather than a search engine, which tends to greet browsers with a captcha. Your [Safety Rules](rebel://settings/safety#safetyRules) decide what it may do on each site.

If a browser can't do a step, Rebel tells you what failed and which browser it would try next. If you named the browser, it asks before switching.

## See also

- [MCP connectors, tools, and integrations](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md) - General connector setup and configuration
- [Your Browser](rebel://library/rebel-system%2Fhelp-for-humans%2Fbrowser-extension.md) - The Rebel extension, working in tabs it opens inside the browser you already use

## Which browser?

| Connector | What it does | When to use it |
|-----------|--------------|----------------|
| **Your Browser** | Uses the Rebel extension in the browser you already use, signed in as you | Work on sites you're already signed in to, in background tabs Rebel opens inside your browser, in the Rebel tab group: open pages, read, type, fill forms, click and take screenshots. Asks you when it needs you, for example to sign in |
| **Rebel's Browser** | A separate browser on this computer that works out of sight and keeps its own sign-ins | Web tasks on sites none of your other connectors cover: forms, screenshots and collecting information |
| **Browserbase** | Runs browsers online through Browserbase; billed per session with a one-minute minimum | Web tasks that run while you're away, such as scheduled automations |

When a connector covers a task, Rebel uses the connector. If that connector fails, Rebel may do the task in a browser instead, tells you which connector failed and which browser it used, and goes back to the connector next time.

Choose Your Browser for work in accounts you're already signed in to. Choose Rebel's Browser when you want separate sign-ins; it won't use the accounts signed in to Your Browser.

Name the browser in your request: “Use Your Browser”, “Use Rebel's Browser” or “Use Browserbase”.

**Shared Browser Tab** is no longer offered for new connections. **Your Browser** handles web tasks in background tabs Rebel opens inside your browser. If you already use Shared Browser Tab, it keeps working until you remove it.

## Rebel's Browser

Rebel's Browser is a separate browser on this computer that works out of sight. A window opens when a site needs you, such as to sign in. A scheduled task may also open one briefly, to read a page that won't load out of sight. It keeps its own sign-ins between uses.

### Setup

1. In Settings, open **Connectors**.
2. In **Available**, select **Rebel's Browser** to open its settings.
3. Leave **Show the browser window** off to let Rebel work without showing a window. Turn it on if you want to watch Rebel work.
4. Click **Set up with Rebel**.

Rebel's Browser runs on Google Chrome or Brave, so one of them must be installed on this computer.

### Show the browser window

Tick **Show the browser window** in **Settings → Connectors → Rebel's Browser** if you'd like to watch. This takes effect the next time Rebel's Browser opens. Pages it has open now stay open.

### First-Time Login

To sign in to a site for the first time:

1. Ask Rebel to sign in to the website. A window opens for that step.
2. Sign in there.
3. Leave the window open and tell Rebel you're signed in. Rebel saves your sign-in and closes the window.

### Example Uses

Ask Rebel:
- "Take a screenshot of my LinkedIn profile"
- "Fill out this web form with data from my CRM"
- "Extract the pricing table from this page"
- "Check if this URL is working"

## Browserbase

Browserbase is a paid service you sign up for yourself. It runs browsers online, for tasks that run in [Rebel's cloud](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md) while your computer is off. Browserbase bills you for each session, meaning each time Rebel opens a browser there.

### Setup

You'll need an API key that lets Rebel use your Browserbase account.

1. In Settings, open **Connectors** and select **Browserbase** in **Available**.
2. Click **Open Browserbase** to open Browserbase's settings page in your web browser.
3. Sign in if needed, then copy your API key or create a new one.
4. Paste the key into **Browserbase API Key**, then click **Set up with Rebel**.

Enter the key in Settings, not in the conversation.

## Shared Browser Tab (no longer offered)

Shared Browser Tab is no longer offered for new connections. **Your Browser** handles new web tasks in background tabs Rebel opens inside the browser you already use. If you already have it connected, it keeps working until you remove it in **Settings → Connectors**.
