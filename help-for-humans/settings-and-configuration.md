---
description: "Guide to Rebel's Settings destinations: Agent & Voice, Connectors, Meetings, Workspace, Privacy & Safety (Safety Rules and Privacy Mode), Account & Preferences, Usage, and Advanced"
last_updated: "2026-12-01"
---

# Settings and Configuration

How to configure Rebel to work the way you want.

Access Settings via the gear icon in the top-right corner, or use the keyboard shortcut `Cmd+,` / `Ctrl+,`.

Settings is organised into eight destinations:

- **Agent & Voice**: AI models, accounts, API keys, and voice behaviour
- **Connectors** — external tools and MCP integrations
- **Meetings** — notetaker, join behaviour, transcript routing, and meeting imports
- **Workspace** — library folder, scratchpad, spaces, and cloud sync
- **Privacy & Safety** — Safety Rules, trusted tools, Privacy Mode, and activity log
- **Account & Preferences** — profile, appearance, and notifications
- **Usage** — API usage and estimated costs
- **Advanced** — diagnostics, updates, apps, developer tools, and advanced operations

If your window is narrow, the Settings sidebar may collapse. Expand it to see the full destination list.

## See also

- [Where Rebel stores things](library://rebel-system/help-for-humans/where-rebel-stores-things.md) — Where your data lives on disk
- [AI models](library://rebel-system/help-for-humans/AI-models.md) — Choosing the right model for your task
- [MCP tools and other knowledge sources](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md) — Connecting external tools
- [Keyboard shortcuts and hotkeys](library://rebel-system/help-for-humans/keyboard-shortcuts-and-hotkeys.md) — Quick reference for shortcuts
- [Meetings and notetaker](library://rebel-system/help-for-humans/meetings-and-notetaker.md) — Configure meeting capture
- [Spaces](library://rebel-system/help-for-humans/spaces.md) — Understanding workspace spaces
- [Privacy mode](library://rebel-system/help-for-humans/privacy-mode.md) — Extra caution for sensitive work
- [What data can leave Rebel](rebel://library/rebel-system%2Fhelp-for-humans%2Fwhat-data-can-leave-rebel.md) — Every point where data goes out, and which ones you can switch off

---

## Agent & Voice

The place for how Rebel thinks, speaks, and listens.

Inside **Agent & Voice** you'll find accounts and keys, model choices under **Customise**, and **Voice & Audio**.

### AI accounts and models

Use **Settings → Agent & Voice** for:

- **Accounts and API keys**: **AI for everyday work** shows the accounts and plans that can power everyday work, plus your Anthropic key, labelled **API key**. Each row says what it does and who pays. Other keys sit in **Keys for more models**, with the number of models added from each and an **Add model** button. The title becomes **Keys and connections for more models** if you connect TrustedRouter or your own AI service. Use **Add an account or key** below the cards to sign in, add a key, connect your own service, or choose a [Mindstone plan](rebel://library/rebel-system%2Fhelp-for-humans%2Fmindstone-plans-and-billing.md). Your connections stay saved between sessions.
- **Everyday work / Planning / Behind the scenes models** — open **Customise** to choose which model works, plans, and handles behind-the-scenes tasks
- **Company-managed models** — if your company sets your team's models, you'll see a "Set by {your company}" note where a choice was made for you; see [AI models](library://rebel-system/help-for-humans/AI-models.md#if-your-company-manages-your-models)
- **Fallbacks** — in **Customise**, choose backup models if your primary choice is unavailable
- **Permission mode** — whether Rebel runs actions freely or stays in plan-only mode
- **Auto memory updates** — whether Rebel should save useful facts automatically
- **Let Rebel's commands use your AI keys** — lets tools Rebel runs for you use the AI provider keys you've added; leave it off unless a tool needs one
- **File indexing** — GPU acceleration and the quick link to Library indexing controls
- **Learned model limits** — Rebel remembers what it learns about each model's effective context-window limit on your specific setup, so you don't have to re-establish the boundary after restarts or app updates
- **Daily recommendations** — choose **Ask me each time** to show a card on Home and make recommendations when you ask; **Run automatically** to have Rebel make them each morning; or **Off** to stop them. Your selected AI model makes the recommendations, which may cost money.
- **Backups**: in **Settings → Agent & Voice**, choose which connections Rebel can use when your main one is busy or hits a limit, and set their order. There is one Backup list; the separate keys card has none. See [AI models](rebel://library/rebel-system%2Fhelp-for-humans%2FAI-models.md#backup-connections).

See [AI models](library://rebel-system/help-for-humans/AI-models.md) for the full model guide.

### Voice & Audio

Use **Settings → Agent & Voice → Voice & Audio** for:

- **Voice provider** — Local (Moonshine), OpenAI Whisper, ElevenLabs Scribe, or a custom OpenAI-compatible provider
- **Text-to-speech voice** — choose the voice Rebel uses for read-aloud and supported speaking features
- **Voice input language** — Auto or a specific spoken language
- **Custom vocabulary** — names, acronyms, and domain terms that speech recognition often gets wrong
- **Global voice activation hotkey** — launch voice input from anywhere

See [voice-and-audio](library://rebel-system/help-for-humans/voice-and-audio.md) for the full voice guide.

---

## Connectors

Connect Rebel to external services like Slack, Gmail, Calendar, Notion, Linear, email, and more.

At the top you will see **Connectors** with a short description and an **Add a tool** button. From there you can add a custom MCP tool or request a new connector. You can also use the text links for **Connect a custom tool**, **Request a connector**, and **Connection issues? Diagnostics** when you need troubleshooting help.

Below that, use the search field (**Search connectors...**), optional category filter, and sort (**A-Z** or **Recent**) to browse the catalogue.

The page is organised into two main areas:

- **Connected** — tools you have already set up. Use the tabs **All**, **Needs attention**, and **Not connected** to focus on healthy connections, ones that need a fix, or ones you have turned off. Inactive connectors stay here so you can turn them back on.
- **Available** — tools you have not connected yet, including a short **Recommended** list when your organisation suggests picks. Categories group similar tools; **Developer tools** is optional and aimed at technical work.

**To connect a service:** click the connector and follow the authentication or setup steps.

At the bottom of the Connectors page, open **Advanced** if you need connector *platform* settings (for example letting other desktop apps use Rebel as an MCP server, interactive views, or file paths for configuration). This is different from **Settings → Advanced**, which covers app-wide diagnostics, updates, and apps.

See [MCP tools and other knowledge sources](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md) for the full guide.

---

## Meetings

Configure the Rebel Notetaker for automatic meeting transcription.

Use **Settings → Meetings** for:

- **Choosing a notetaker avatar**
- **Join behaviour** — ask first, auto-join, or don't join
- **Transcript storage** — where 1:1 and group meeting notes are saved
- **Trigger phrase and meeting-coach speech**
- **Paste a meeting link** workflows
- **External meeting providers** like Fireflies and Fathom
- **Meeting unlock / experimental notetaker controls** when available

See [meetings-and-notetaker](library://rebel-system/help-for-humans/meetings-and-notetaker.md) for the full guide.

---

## Workspace

Everything about where Rebel stores and organises your work.

Use **Settings → Workspace** for:

- **Core Directory** — your library root, where your files, spaces, and the `rebel-system/` folder live
- **Scratchpad** — choose folders to hide from recent scratchpad suggestions
- **Spaces** — view, add, and organise your current spaces
- **Cloud Sync** — desktop/cloud continuity and cross-device access settings. **Private network** lets your Rebel cloud join your Tailscale network to reach your own devices and services. See [Connect your cloud to your private network (Tailscale)](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md#connect-your-cloud-to-your-private-network-tailscale).

See [spaces](library://rebel-system/help-for-humans/spaces.md), [scratchpad](library://rebel-system/help-for-humans/scratchpad.md), and [cloud-continuity-and-mobile](library://rebel-system/help-for-humans/cloud-continuity-and-mobile.md) for deeper guides.

---

## Privacy & Safety

Everything about what Rebel is allowed to do and how it handles your data.

Use **Settings → Privacy & Safety** for:

- **Safety Rules** — natural-language rules that tell Rebel what's OK and what needs your approval
- **What Rebel can do → Never allowed** — your permanent blocks from **Always block** approvals; enforced quietly across all conversations
- **What Rebel can do → Allowed without asking** — saved permissions, including tools you've allowed to run without asking
- **Saving to Spaces** — your saving preferences are lines in [Safety Rules](rebel://settings/safety#safetyRules); edit them there.
- **Saved folder choices** — folders you've allowed or blocked for reading, listed under **What Rebel can do**; they apply on the computer where you made them
- **Privacy Mode** — a temporary master switch for extra caution on sensitive work
- **What Rebel can do → Recent activity** — a record of what Rebel has done
- **Privacy and data cards** — how your data is stored and used
- **Share usage analytics / Share crash & error reports** — two switches for what Rebel sends back to us. Both on by default; both take effect straight away, and follow to your other devices when those next connect — but only if you use Cloud Continuity, which is what carries the choice between them

If you want the full safety breakdown, see [security-and-tool-safety](library://rebel-system/help-for-humans/security-and-tool-safety.md). For the complete list of where data can go — including everything those two switches don't cover — see [what data can leave Rebel](rebel://library/rebel-system%2Fhelp-for-humans%2Fwhat-data-can-leave-rebel.md).

---

## Account & Preferences

Your personal setup: who you are, and how the app looks and notifies you.

Use **Settings → Account & Preferences** for:

- **Profile** — avatar, name, account details, and sign out / guest-mode exit
- **Appearance** — theme, UI personalisation, time saved visibility, and streaming preference
- **Notifications** — desktop notifications and dock/taskbar badge behaviour

---

## Usage

Track your API usage and estimated costs.

Use **Settings → Usage** for:

- **Period selector** — **Last 24h** (rolling window), **Last 7 days**, **Last 30 days**, or **All time**. On the 24h view, peak-day and per-active-day cards are hidden since they don't add signal at that resolution; projection and prior-24h comparison remain
- **You paid** — an honest headline showing only what actually left your wallet (out-of-pocket). If you have a subscription, the coverage it absorbed is shown as context, not as money you owe
- **The Records** — your most expensive conversation and costliest single turn, each a click away to open
- **Cost breakdown** — conversations, automations, file intelligence, safety checks, memory & notes, and more
- **Per-model costs** — when Rebel uses multiple AI models during a task (e.g., one for planning, another for execution), each model's cost is tracked separately so you can see exactly where your spend goes
- **Insights** — top conversation, average cost per turn, trend comparison, projected monthly cost
- **Coverage ratio** — if you have a subscription, a coverage bar shows how much of your usage is covered by your plan versus paid per-token
- **Export** — download usage data as CSV

---

## Advanced

Troubleshooting, updates, apps, and power-user controls.

Use **Settings → Advanced** for:

- **Support & Diagnostics** — system health checks, diagnostics exports, safe mode, onboarding actions
- **App updates** — current version, changelog, and update checks
- **Apps** — earlier app management tools (browse your apps in Library → Apps)
- **Prevent sleep** — keeps your computer awake while Rebel is working on a task, so long-running jobs aren't interrupted by your machine going to sleep (off by default)
- **Context management** — toggle automatic context management on or off. When enabled, Rebel automatically keeps long conversations within the AI model's limits by summarising earlier context. Disable it if you prefer to manage conversation length manually
- **Developer Tools** — available when Developer Mode is enabled
- **Advanced operations** — workspace rename and similar maintenance tasks


If you're troubleshooting, start with [troubleshooting](library://rebel-system/help-for-humans/troubleshooting.md) and [diagnostics-logging](library://rebel-system/help-for-humans/diagnostics-logging.md).

---

## Where is everything stored?

Rebel keeps your data in two places:

**Inside your workspace:**
- Your files and folders
- The `rebel-system/` folder (read-only, contains skills and help docs)
- Spaces you've created

**On your computer (outside the workspace):**
- App settings
- Conversation history
- Logs

**Platform locations for app data:**
- **Mac:** `~/Library/Application Support/mindstone-rebel/`
- **Windows:** `%APPDATA%\mindstone-rebel\`
- **Linux:** `~/.config/mindstone-rebel/`

See [where-rebel-stores-things](library://rebel-system/help-for-humans/where-rebel-stores-things.md) for the full breakdown.

---

## Troubleshooting

**Settings not saving?**
- Make sure Rebel has write access to its data folder
- Try closing and reopening the app

**Voice not working?**
- Check microphone permissions in your system settings
- **For Local (Moonshine):** make sure the model is downloaded in **Settings → Agent & Voice → Voice & Audio**
- **For cloud providers (OpenAI, ElevenLabs):** verify your API key is correct in **Settings → Agent & Voice**

**Connectors not connecting?**
- Check your internet connection
- Try disconnecting and reconnecting the service
- Go to **Settings → Advanced** and run the system check

**Need to start fresh?**
- **Settings → Advanced** → restart onboarding
- Or delete the app data folder (locations above) for a complete reset

For more help, see [troubleshooting](library://rebel-system/help-for-humans/troubleshooting.md).
