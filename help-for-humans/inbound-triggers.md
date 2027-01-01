---
description: "How Rebel monitors Slack @-mentions and responds automatically to messages directed at it"
last_updated: "2026-12-25"
---

# Inbound Triggers

Inbound triggers let Rebel respond to messages directed at it from your connected tools — no need to switch to the app. Currently, Rebel can monitor your Slack @-mentions and respond automatically.


## See Also

- [connectors/slack.md](library://rebel-system/help-for-humans/connectors/slack.md) — Full Slack connector setup and capabilities
- [automations.md](library://rebel-system/help-for-humans/automations.md) — Schedule recurring tasks (different from inbound triggers)
- [security-and-tool-safety.md](library://rebel-system/help-for-humans/security-and-tool-safety.md) — How Rebel evaluates tool risk


## How It Works

When you @-mention Rebel in Slack, it picks up your message, opens a new conversation in the app, and responds — automatically. Think of it as leaving Rebel a note in Slack and having it get back to you.

**What happens step by step:**

1. You @-mention your Rebel in a Slack message: its own name if it has its own Slack app, otherwise **Mindstone Rebel**
2. Rebel detects the mention within 1–3 minutes (Slack search indexing + polling interval)
3. Rebel usually adds an 👀 reaction to your message, so you know it has seen it
4. A new conversation appears in Rebel with the response
5. Rebel's reply is posted back to the Slack thread


## Privacy

- **Who Rebel listens to** — With the shared app, only messages where *you* @-mention it. With your Rebel's own Slack app, colleagues can ask too: see [Who can message Rebel](library://rebel-system/help-for-humans/who-can-message-rebel.md).
- **Public channel protection** — Rebel applies additional safety checks when responding to messages in public channels to avoid exposing sensitive information.
- **Your Slack messages stay yours** — Rebel sends the AI model the messages that call it and the thread around them. If you turn on answers to mentions of you, that includes those messages and their threads.


## Setting It Up

### Prerequisites

You need an active Slack connection in **Settings → Connectors**. Some older Slack connections may need to be reconnected to enable this feature — you'll see a prompt if that's the case.

### Enabling @-Mention Monitoring

1. Open **Settings → Connectors → Slack**.
2. Connect Slack. Rebel starts answering your @-mentions; there is nothing else to switch on.

Under **Answering in Slack**, the same card shows whether Rebel is answering, and whether it still answers when your computer is off.


## Tips

- **Response time is 1–3 minutes** — This is due to how quickly Slack indexes messages for search, plus Rebel's polling interval. It's not instant, but it's hands-free.
- **A follow-up mid-reply waits its turn** — If you mention Rebel again in a thread it's still answering, the new message waits and starts as soon as the reply finishes. Nothing is dropped, even if Rebel restarts in between.
- **You'll hear if a reply may not have arrived** — Rebel usually says so in the Slack thread. If it can't, it warns you in Rebel, and the warning waits in your Inbox under **For you to know**.
- **Works in channels Rebel is in** — With its own Slack app, you can also message Rebel directly.
- **Conversations appear in the sidebar** — Each triggered conversation shows a clean summary of the Slack message that started it.
- **Your full toolkit is available** — Rebel responds with access to all your connected tools and files, just like a regular conversation.
- **Colleagues can ask too** — If your Rebel has its own Slack app, look-ups a colleague asks for run straight away, anything else is checked against your Safety Rules unless you've allowed that tool for anyone in your workspace, and Rebel's answer in the thread always waits for your OK. If you let a colleague's requests use your usual permissions, that choice applies to requests and follow-up steps Rebel can trace to that colleague in the thread. See [When a colleague asks in Slack](library://rebel-system/help-for-humans/permissions.md#when-a-colleague-asks-in-slack).
- **You can say how Rebel answers** — Type it in **How Rebel should answer**, on the Slack card in Settings: see [What Rebel does in your threads](library://rebel-system/help-for-humans/talking-to-rebel-from-slack.md#what-rebel-does-in-your-threads).
- **It can answer mentions of you too** — With your own Rebel Slack app, Rebel can answer when a colleague mentions you: see [Answer when someone mentions you](library://rebel-system/help-for-humans/talking-to-rebel-from-slack.md#answer-when-someone-mentions-you).


## Troubleshooting

| Problem | Solution |
|---------|----------|
| The Slack card says Rebel isn't answering until you sign in | Choose **Sign in again** on the card |
| Mentions not being detected | Check that Slack is connected and Rebel is running. Detection takes 1–3 minutes |
| "Can't check Slack right now" | Usually a temporary Slack problem. Rebel checks again by itself |
| Feature not showing up | Make sure you have a Slack workspace connected in Settings → Connectors |


## How It's Different from Automations

**Inbound triggers** respond to external events (someone @-mentions Rebel in Slack). **Automations** run on a schedule or when specific events occur (like a meeting transcript arriving). They're complementary — automations are proactive, inbound triggers are reactive.
