---
description: "Connect Google Workspace for Gmail, Calendar, Drive, Docs, Sheets, Slides, Contacts, and Forms"
last_updated: "2026-08-07"
---

# Google Workspace

Access your Google suite: read and send emails, manage calendar events, search Drive files, work with Docs, Sheets, and Slides, and review Google Forms.


## What You Can Do

- **Gmail**: Search inbox, read and send emails, manage drafts, set your vacation responder
- **Calendar**: View and create events, check availability, respond to invites
- **Drive**: Search and access files across your Drive
- **Docs/Sheets/Slides**: Read and reference document content
- **Contacts**: Look up, add, and update people in your organization
- **Forms**: Read forms and review responses


## What Makes This Different

- **All 8 services in one place**: Gmail, Calendar, Drive, Docs, Sheets, Slides, Contacts, and Forms — including Contacts and Forms, which many alternatives skip
- **Simple setup**: Connect once through Rebel's settings, no Google Cloud project or local credential files needed
- **Multiple accounts**: Add personal and work accounts side by side
- **Direct calendar sync**: Calendar events sync directly via API for faster, more reliable scheduling — no MCP round-trip needed
- **Open connector package**: The Google Workspace connector now ships from Rebel's open connector package, which makes fixes easier to audit and ship. Paperwork, but useful paperwork.

Most community Google integrations require creating your own Google Cloud project, configuring credentials, and running a separate authorization server. Rebel handles this for you.

**What we don't cover**: Chat, Tasks, or Google Search. Some community servers include these.


## Setup

1. Open **Settings → Connectors**
2. Find **Google Workspace** and click **Set up with Rebel**
3. Sign in with your Google account
4. Authorize Rebel to access your Google services

> **Enterprise accounts**: Some organizations require admin approval before you can connect third-party apps. Check with your IT team if authorization fails.


## Multiple Accounts

Connect additional Google accounts (personal + work, or multiple workspaces) by clicking **Set up with Rebel** again.


## Faster mail search

Open **Settings → Connectors**, then expand your connected **Google Workspace** card to find **Faster mail search**.

**Keep a copy of my mail** starts off. With it off, Rebel searches Gmail directly. Turn it on to keep recent Gmail messages from each connected account on this computer. The copy helps Rebel find the right emails faster and use them in its answers.

Rebel searches the copy on this computer without asking Gmail. If the copy finds nothing, or you ask for mail older than the copy holds, Rebel searches Gmail instead, which also looks inside attachments. When the copy does find emails, words that appear only inside an attachment aren't searched. If few or no emails match your words, Rebel may also suggest emails related by meaning, under **Related by meaning**.

While the copy is made, the card shows how many emails are copied and, once Rebel can tell, roughly how long is left. You can leave the page and carry on: if Rebel closes, the copy picks up where it left off. When it’s done, the card says **Ready**.

The copy starts with the last 12 months of mail. Use **Months of mail to keep** to change how far back the copy goes. A shorter period removes older messages from the copy.

**Cloud Continuity** lets you use Rebel on your phone or in a browser. When Cloud Continuity and mail copying are both on, Rebel also keeps a copy on your own Rebel cloud computer by default. Check Cloud Continuity in **Settings → Workspace → Cloud sync**.

The copy includes message details such as the sender, recipients, subject, and date, plus message text and attachment names. Attached files stay in Gmail. Who can access the copy and whether it is encrypted depend on the protections for the computer or cloud storage where it lives.

Turn off **Also keep a copy in your Rebel cloud** to remove the cloud copy. Rebel can still search Gmail directly from your cloud, and those searches may take longer.

Turning off **Keep a copy of my mail** removes Rebel’s copies from this computer and your cloud. Disconnecting one Google account removes that account’s copies. Your original mail stays in Gmail.


## Tips

- **Email search**: Use Gmail syntax: `from:alice`, `subject:invoice`, `has:attachment`, `newer_than:7d`
- **Calendar context**: Rebel can see your calendar to help with scheduling and meeting prep. Rebel detects timezone differences between you, your calendar events, and your device — so times are always shown correctly, even when you're travelling or scheduling across zones
- **Drive access**: Searches files you own or have access to, including shared/Team Drives you're a direct member of
- **Shared/Team Drives**: If you need to browse a large shared drive, search across a shared drive you're not a direct member of, or reliably index shared content for the Library, sync it locally with Google Drive Desktop instead — see [Local File Sync Alternative](#local-file-sync-alternative) below


## Local File Sync Alternative

For offline access, IDE integration, or **reliable access to shared/Team Drives** (a large shared drive can be slower or less complete to browse via the connector than one you're a direct member of), you can also use Google Drive Desktop to sync files locally. This is the recommended way to make a shared drive's contents — skills, memories, documents — available to Rebel as regular files, including for Library semantic search. See [Google-Drive](library://rebel-system/help-for-humans/google-drive-desktop-local-sync.md) for setup.


## See Also

- [Google-Drive](library://rebel-system/help-for-humans/google-drive-desktop-local-sync.md) — local file sync with Google Drive Desktop
- [MCP-tools-and-other-knowledge-sources](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md) — overview of all connectors
