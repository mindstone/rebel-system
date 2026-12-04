---
description: "Overview of the Rebel desktop app interface: layout, unified voice mic buttons, Homepage, file attachments, and workspace integration"
last_updated: "2026-12-03"
---

# Rebel Interface (Mindstone Rebel desktop app)

Short guide for humans on how Mindstone Rebel desktop app fits into Mindstone Rebel.

Rebel is a user-friendly, voice-first desktop app. For Mindstone Rebel v3, it is the **primary UI for non-technical users**, complementing developer IDEs like Cursor and Claude Code.

**Supported platforms:** macOS, Windows, and Linux (beta).

## Current layout

Rebel's main window is now organised into four working zones:

- **Left conversation sidebar**: your conversation history, filters, and starred chats. The filter's **Show** choice starts on **Your conversations**. Choose **Messages** for Slack threads, **Automations** for automation runs, **Meeting recaps** for recaps, or **All conversations** to see them together. A count beside a choice shows how many conversations need you.
- **Main surface area** — the part you're actively using: a conversation, Homepage, Calendar, Library, Actions, or another surface
- **Right-side drawer** — extra context such as **Behind the scenes**, document preview, or approvals
- **Bottom interaction strip** — the composer, voice controls, attachments, mode toggle, and per-conversation settings

In other words: navigation on the left, work in the middle, extra context on the right, and "tell Rebel what to do next" along the bottom.


## Key Features

### Voice Interaction

Rebel supports independent **Speak** and **Listen** modes—use either separately or combine them for full voice interaction:

- **Listen mode** — Rebel transcribes your speech. Use the global voice hotkey (default: Ctrl+Alt+Space) or click any mic button.
- **Speak mode** — Rebel reads responses aloud using text-to-speech.
- **Custom vocabulary** — Teach Rebel your domain-specific terms for better transcription accuracy (Settings → Agent & Voice → Voice & Audio).

**Unified mic buttons** — Microphone buttons across Rebel (main conversation, Home page, question cards, Actions/Today) now look and behave the same. Only one records at a time; if another is already listening, the rest grey out with "Finish the other recording first." On the **Home page**, double-tap the mic while recording to stop and send immediately.

See [Voice and Audio](library://rebel-system/help-for-humans/voice-and-audio.md) for providers (including OpenRouter and Mindstone transcription), permissions, and troubleshooting. See [voice-dictation-apps](voice-dictation-apps.md) for alternative dictation options.

### File Attachments

Attach files directly to your conversations:

- **Text files** — Markdown, code files (.py, .js, .ts, etc.), plain text
- **Documents** — PDF, DOC, DOCX, XLS, XLSX
- **Images** — Screenshots, photos (paste or drag)

Drag files into the composer or paste from clipboard.

### Library & Skills

- **Library** — One place for four kinds of work: **Files**, **Skills**, **Apps**, and **Memory**. Choose a Space from the header and search within the section you're using.
- **Skills** — **Worth your time** lists the skills you use most that could get better, with a next step for each, followed by **Ways to put me to work**. **By kind** holds the full list.
- **Apps** — **Gallery** previews each app's own content; **List** shows its name, Space, update time and refresh schedule.
- **Memory** — Memories waiting for your yes come first. The rest appear as rows **By date**, or **By space** when all Spaces are shown, with four memories per Space and **See all**.
- **Files** — **Folders** keeps deep trees shallow and folds long breadcrumbs; **List** shows files newest first.
- **Remove and restore** — On your computer, **Remove** takes an item out of the Library without deleting it. Use **Undo** immediately or **Library → Removed from Rebel → Restore** later. Linked and synced Spaces only disconnect. See [Remove and restore Library items](rebel://library/rebel-system%2Fhelp-for-humans%2Fremove-and-restore-library-items.md).
- **Document Editor** — A unified editor for viewing and editing files inline without leaving Rebel. Files open in edit mode by default, with annotated markdown support and document actions. Seamlessly transitions between Library and conversation views.
- **Document outline** — Long documents show a navigable outline sidebar in the editor. Click any heading to jump directly to that section.
- **Share files** — Share a dated, read-only copy of a Library file with a public link, with optional password protection and expiry. Text files are readable in the browser; other files get a download link. Only this file is included; other files in the folder stay private. Later edits don't change the shared copy: choose **Update link** to replace it. Find file, conversation and app links together under **Shared links** in **Settings** → **Workspace**, with **Copy link**, **Update link** and **Stop sharing**. The meeting map pictured in your meeting recap emails is listed there too, as **Meeting map**. It stays as it was, so it has no **Update link**; **Stop sharing** ends it.
- **Content search** — Search across your workspace to find files quickly
- **File search** — Find files by meaning, not just keywords. Use `@files` in the composer

### Conversations

- **Auto-save** — Conversations save automatically; no more lost work
- **Message navigator** — Jump between your messages in long conversations
- **Edit messages** — Click any of your previous messages to edit and branch the conversation
- **Export** — In a conversation's **…** menu, choose **Export → Copy text** to copy it as Markdown, or **Export → Save file…** to save it as a Markdown file. In the sidebar, right-click a conversation and choose **Copy as Markdown**.
- **Conversation menu** — The **…** menu groups its actions: **Share…**, **Export**, **View**, **Organise** (rename, move to a folder, star, mark as done and the like), **Open in new window**, **Help with this conversation** and **Delete**. Right-clicking a conversation in the sidebar gives a flat list of conversation actions.
- **Reply & Comment** — Select text in Rebel's responses to copy, ask a follow-up question, or add inline comments. Collect multiple comments and send them all at once. See [Reply, Comment & Annotations](library://rebel-system/help-for-humans/reply-comment-annotations.md).
- **Sidebar tabs & folders**: switch between **Active**, **Starred** (the star), **Done**, and **All**. Your **Show** choice applies in each tab, so choose **Show → Automations** to include automation runs or **Show → All conversations** to include every source. You can group related conversations into folders, and mark finished ones **done** to clear them out of Active without deleting them. See [Organising your conversations](rebel://library/rebel-system%2Fhelp-for-humans%2Forganising-conversations.md).
- **Context menus** — Right-click in the conversation area for cut/copy/paste options. Right-click conversations in the sidebar for quick actions like mark as done, star, move to folder, or delete.
- **Privacy Mode toggle** — Flip **Private mode** on from the session settings menu in the message box: Rebel won't learn from the chat automatically, and riskier actions ask whenever the safety check can't give a clear answer. See [Privacy Mode](library://rebel-system/help-for-humans/privacy-mode.md) and [Session Modes](library://rebel-system/help-for-humans/session-modes.md).
- **Composer settings** — Click the settings menu in the composer to adjust model, thinking effort, and context settings per session. A file indicator button shows attached files at a glance.
- **Model switcher** — A toggle button in the top-right corner opens the conversation's model controls. The Working and Thinking model menus list every model. Models you can't use are greyed out under a heading that says what to connect or set up. See [AI models](rebel://library/rebel-system%2Fhelp-for-humans%2FAI-models.md) for the choices.
- **Auto review** — In the composer's settings menu, turn on **Auto review** to catch mistakes. It adds time and usage. Choose a **Reviewer** there; its menu also lists every model, with unusable choices greyed out under what to connect or set up.
- **Share conversations** — In a conversation's **…** menu, choose **Share…** to make a public link to a dated, read-only snapshot, with optional password protection and expiry. **Latest result**, chosen first, shares your last finished reply, its views and the files you choose, with the request that led to it. **The whole conversation** shares every message so far, with its views; files aren't included. Form cards and answers submitted through their fields are left out of public conversation copies. Ordinary messages or results that repeat those answers can still be shared, so check what will be shared and untick any files you want to leave out. Recipients see charts, tables and other views in their browser, no app needed. Future messages don't change the copy; choose **Update link** to replace it. Manage conversation, file and app links together under **Shared links** in **Settings** → **Workspace**.
- **Edit shared views** — For a conversation containing a supported editable view, choose **People with the link can → Can edit**. Named visitors can change that view, and you can see their changes. Switching back to **View only** keeps changes already made. Conversation text and files remain a snapshot, and file and app links never let anyone change your file or app.
- **Share apps** — On an app’s page, or from **Library** → **Apps**, choose **Share** to make a public link, with optional password protection and expiry. People open it in any browser without Rebel, and nothing they do changes your app or uses your accounts. Moving, renaming or deleting the app stops the link, and **Stop sharing** ends it at once. For most apps, people see what the app shows but can’t make changes, and drafts, forms, automations and source details aren’t included. Links to these apps update automatically when the app refreshes or changes, and a page someone already has open catches up by itself. Form-only apps cannot be shared by public link; save or share them in a Space instead, using that Space’s existing permissions. Other shared app views, such as charts or tables, may contain information from form answers. An app that runs its own code is shared as a dated copy of the app and everything it has saved, and the Share dialog says so before you make the link. People with the link can use it: dropdowns, buttons and boxes work, but their changes stay on their own screen and are gone when they reload. It can’t reach your accounts, your Library or Rebel, so parts that need those say they aren’t available. The link doesn’t update by itself: choose **Share** on the app again, then **Update link**, to replace the copy with the latest one at the same address. Links made before guests could use apps show a picture of the app until you share it again from its page.
- **Notification drawer** — Approvals live in a notification drawer accessible from the badge icon in the top bar. Pending approvals are grouped by conversation, and compact receipt bubbles confirm each action after you approve. When actions need your approval mid-conversation, a bar appears at the bottom of the conversation: "Rebel paused. X action(s) need your OK" — click **View** to open the notification drawer.
- **Structured questions** — When Rebel needs clarification, it presents multiple-choice options inline in the conversation. Pick an option or type your own answer — no more back-and-forth confusion about what's being asked.
- **Questions with blanks** — Rebel can also ask a sentence with blanks to fill. Select a blank to choose an answer, use a small grid for two choices together, or type your own. You can change filled blanks before confirming them all. On ordinary question cards, typing in **Something else** selects that answer.
- **Forms and checklists** — Ask Rebel for a form or checklist and fill it in or correct it in your conversation with familiar controls such as calendars, sliders and validation. The form points out answers that need fixing. Press **Submit** to send the answers to Rebel as one unit; any approval and results stay in the conversation. Pin a form or save it as an app to reuse it. A saved app starts with the answers shown when you save it. If you save it in a Space, anyone with access to the file can see those answers under the Space’s existing permissions. Answers kept from an earlier version of this form appear under **Earlier answers**. They aren’t included when you press **Submit** or save the current form. **Discard earlier answers** below those answers removes them.
- **Rebel's thinking card** — While Rebel works, you usually see a compact progress bar rather than a wall of logs. Expand it to see the plan, what Rebel is doing right now, and optional technical details if you want them.
- **Rebel's own notes** — While it works on something long, the notes Rebel keeps for itself appear in the transcript and in the conversation outline, and they stay there when the task is done, so you can see what it was thinking and where it changed course.
- **Making room in a long conversation** — A quiet note tells you when Rebel has condensed earlier messages to make room. Those messages remain here for you to read.
- **Tool activity** — Even when Rebel hasn't answered yet, you still get visible progress instead of the app staring at you in silence.
- **A failed step** — Rebel names the reason when it knows it. Open **Details** to read the error on your computer, phone or browser.
- **Stop button** — Click the stop button once to immediately halt the agent mid-turn. It works reliably every time.
- **End-of-turn status** — After each turn, a status indicator shows what happened: "Stopped by you" (you clicked Stop), "Waiting for you" (Rebel is ready for your next message), or an error message if something went wrong. When Rebel stops before finishing a task, a **Continue** button appears so you can resume from where it left off.
- **Summary of the work** — After an answer involving research or actions, a summary card shows the outcome and what Rebel delivered, on your computer, web and phone. Choose **See the work** to inspect the files read and actions taken. Simple, short answers get a compact card; stopped work says **Work stopped** with the steps recorded so far, and plain replies have no card.
- **Desktop notifications** — When a conversation finishes while you're in another app, Rebel sends a native notification linking back to the completed conversation. Opt in from Settings. A red badge also appears on the dock/taskbar icon so you never miss a completed task.
- **Full-width conversations** — Toggle from the actions menu to expand conversations edge-to-edge, giving you more room for long documents and detailed responses.
- **Auto-archive (fire & forget)** — Enable the archive toggle next to Send to automatically archive conversations when complete. Click to toggle the mode (green = enabled); long-press to archive immediately. Rebel evaluates whether a task completed successfully before archiving—unfinished work stays visible. See [Autonomous Work](library://rebel-system/help-for-humans/running-big-jobs-unleashed-auto-archive.md) for the async workflow this enables.
- **Conversation titles** — Rebel automatically gives each conversation a short, descriptive title (2–3 words) so the sidebar stays scannable. The title refreshes once around turn 5, so a quick greeting won't lock in an unhelpful label. You can rename any conversation manually at any time if you'd rather use your own title.

### Review and send a draft

Emails, messages and invitations can appear as editable draft cards. Check recipients, the subject, text and attachments before sending. **Feedback** lets you describe a change or choose **Warmer**, **More formal** or **Shorter**; Rebel updates the same draft. Links can be opened before sending; while editing, use **Ctrl/Cmd-click**.

Email cards have a **Signature** box. Rebel starts with the last signature you used, or your Gmail signature the first time, and remembers changes when you press **Send** or **Feedback**. When several connected services can send it, **Delivery** lets you choose which.

Press **Send**, or tell Rebel “send it” beneath an email draft to send what the card shows, including your edits. Once you press **Send**, only that button sends the card; asking in chat won't send it again. The card records **Sent** or **Sent by Rebel** rather than offering to send that version again. If you changed it after Rebel sent it, the card says only the original went. If Rebel cannot confirm a send, check your Sent folder before trying again. A draft still waiting for you to send has not been sent.

### Views you can work with

Ask Rebel to show a comparison as a chart, figures as a table, or ideas as a mind map. It may offer a view when that makes an answer clearer. Ask for changes and the view updates in place; its **Updated** time reflects a real data change. New and changed items, or a whole changed section, briefly glow, and a small note by the title says how many things changed ("3 changed"). This works the same on laptop, web and phone; with reduce motion turned on, nothing glows but the note still appears.

- **Mind maps and diagrams** — Drag and zoom around ideas, fold branches, or use **Fit** and **Read as text** on diagrams.
- **Tracked changes** — Ask “tighten this draft and show what changed” to read removed words struck through and new words underlined. This is a comparison to read, with nothing to accept or reject.
- **Outlines, timelines and tables** — Click an item and change it. Changes apply as you leave a field; **Undo** puts them back. An outline that mirrors a document or folder sends each change to that source and shows it once accepted.
- **Kanban boards** — Move tasks between columns by dragging a card or choosing **Move**. A board linked to a connected service changes that service under your usual permissions. Shared boards remain read-only.
- **Progress cards** — Show goals or budgets as bars or rings. **Update** changes a linked spreadsheet; **Refresh** reads it again. If an Update cannot be confirmed, Refresh before trying again to avoid changing it twice.
- **Picture galleries** — Compare Library images, pick a favourite or ask for more like it.

Use **Pin** to keep a view beside or above the conversation. Drag its edge to resize it. On phone and web, open a pinned view from the bar at the top. The full-screen button gives a larger view, with zoom from 25% to 400%; **Esc** closes it on your computer. Choose **Save as app** to keep it in [Library → Apps](rebel://library?filter=apps).

Click or tap a chart bar, point, slice or table row to see its value. Choose a suggested question to ask Rebel about that item. Shared views let you inspect the value only.

See [Amount flow views](rebel://library/rebel-system%2Fhelp-for-humans%2Famount-views.md) and [Maps and place lists](rebel://library/rebel-system%2Fhelp-for-humans%2Fmaps-and-place-lists.md) for other ways to explore data.

### Quick Capture

- **Scratchpad** — Press **⌘/Ctrl+Shift+N** to open the quick-capture modal. Notes live on the left, tasks live on the right, and **New Note** turns selected text into a proper memory file.

### Homepage

The Homepage is your landing surface — the screen you see when you open Rebel, start a new conversation, or come back after a break. It organises what matters into three sections:

- **Today** — Surfaces what needs your attention right now: calendar events, upcoming meetings, and actionable items from your connected tools. Context fields on Today and Actions cards auto-expand for longer notes, so you can add detailed context without cramping. Each card has the same mic button as everywhere else in Rebel — greyed out while another recording is in progress. Refreshes automatically while visible.
- **Chat** — Shows your recent conversations so you can pick up where you left off. The Home chat input includes a mic button; **double-tap while recording** to send your message straight away.
- **Coach** — A carousel of insights and suggestions based on your previous conversations and connected tools, including a hero card highlighting what to work on next. Insights expire after 3 days and prioritise by how often you act on them.

At the bottom, find quick links to "What's New", the community, and help. See [Homepage](library://rebel-system/help-for-humans/homepage.md) for the full guide.

### Calendar

**Calendar** shows your meetings across all your calendars by **Day**, **Week**, **Month**, **List** or **Table** on your computer and the web. On your phone it shows **Day**, **Week** and **Month**; adding, moving and resizing events, and hiding calendars, are done on your computer or the web.

- **Open a meeting** — one click (or tap) anywhere on a meeting opens its meeting file
- **Your own events** — add, move or resize them right on the Calendar; rename or delete one in its meeting file's header, with Undo for a moment after deleting. Other people's meetings stay theirs
- **Notetaker** — choose whether the notetaker joins each meeting
- **Hide a calendar** — press the eye beside it in the list; bring it back from **Hidden calendars** at the end of the list
- **Briefings and goals** — in Week, a weekly and monthly briefing sit next to your goals, so you can see how your time lines up with what you said mattered
- **How it went** — the morning after a meeting, Rebel adds a private note to its meeting file

### What's New Widget

A sidebar widget shows recent updates and features. The badge clears automatically once you've seen new items. Click to open the full What's New dialog with detailed release notes.


## App Navigation Links (`rebel://`)

Use `rebel://` links in conversations to direct users to specific parts of the app. Clicking these links navigates directly to the relevant screen.

| Link | Destination |
|------|-------------|
| `rebel://library` | Library tab |
| `rebel://settings` | Settings |
| `rebel://settings/system` | Settings → Workspace (compatibility route) |
| `rebel://settings/spaces` | Settings → Workspace → Spaces |
| `rebel://settings/tools` | Settings → Connectors (alias: `rebel://settings/connectors`) |
| `rebel://settings/plugins` | Settings → Advanced → Apps |
| `rebel://settings/agents` | Settings → Agent & Voice |
| `rebel://settings/voice` | Settings → Agent & Voice → Voice & Audio |
| `rebel://settings/meetings` | Settings → Meetings |
| `rebel://settings/safety` | Settings → Privacy & Safety |
| `rebel://settings/diagnostics` | Settings → Advanced → Support (alias: `rebel://settings/support`) |
| `rebel://settings/usage` | Settings → Usage |
| `rebel://settings/cloud` | Settings → Workspace → Cloud sync |
| `rebel://automations` | Automations panel |
| `rebel://usecases` | Library › Skills (Ways to put me to work) |
| `rebel://tasks` | Actions |
| `rebel://feedback/bug` | Bug report form |
| `rebel://feedback/improvement` | Feedback/idea form |
| `rebel://feedback/bug?description=...` | Bug report with pre-filled description (URL-encode the text) |
| `rebel://feedback/bug?stepsToReproduce=...` | Bug report with pre-filled steps to reproduce |
| `rebel://feedback/bug?expectedBehavior=...` | Bug report with pre-filled expected behavior |

**Usage:** Format as standard Markdown links: `[Settings](rebel://settings)`, `[Report a Bug](rebel://feedback/bug?description=Calendar%20sync%20fails&stepsToReproduce=1.%20Open%20calendar%0A2.%20Click%20sync&expectedBehavior=Calendar%20should%20sync)`.

When users want to report a bug or share feedback, always use the `rebel://feedback` link to open the form directly — summarise the issue in the `description` query param so the form is pre-filled, and include `stepsToReproduce` and `expectedBehavior` when available. Never tell users to manually navigate to Help > Feedback.


## See also

- [reply-comment-annotations](library://rebel-system/help-for-humans/reply-comment-annotations.md) – Select text to reply, comment, and annotate conversations and documents
- [file-attachments](library://rebel-system/help-for-humans/file-attachments.md) – Supported file types, size limits, and tips for document analysis
- [keyboard-shortcuts-and-hotkeys](keyboard-shortcuts-and-hotkeys.md) – Quick reference for all shortcuts
- [actions](actions.md) – Save tasks for later and execute them on demand
- [architecture-technical-description](architecture-technical-description.md) – How Rebel, Cursor, and Claude Code sit in the Interface layer
- [secrets-and-passwords](secrets-and-passwords.md) – Where API keys and credentials should live
- [Cursor](external-IDE-OBSOLETE/Cursor.md) – IDE-based interface setup and configuration
- [where-rebel-stores-things](where-rebel-stores-things.md) – Where the core folder lives and per-user data is stored

### Additional Features

- **Actions** — Save actionable items for later and execute them when ready (see [actions](actions.md))
- **Automations** — Schedule recurring tasks like daily briefings ([Automations](rebel://automations))
- **Time Saved** — Track how much time Rebel saves you. Weekly stats show in the header; click for detailed breakdowns including all-time totals. Toggle in Settings → Account & Preferences → Appearance.
- **Usage & Insights** — View your API usage, costs, and session statistics in Settings → Usage


## How Rebel connects to Mindstone Rebel

- You point Rebel at a **single workspace folder**, which should be the root that contains your spaces (`Chief-of-Staff/`, `Company/`, `Exec/`, etc.).  
- Rebel reads and writes files inside that workspace only, applying the same sharing boundaries you set up via spaces.  
- Secrets (API keys, tokens) follow the general rules in `secrets-and-passwords.md`: high-risk keys live in per-user settings or environment variables; low-risk communal keys can use workspace-local `.secrets/.env` when appropriate and clearly documented.  


