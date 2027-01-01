---
description: "Overview of the Rebel desktop app interface: layout, unified voice mic buttons, Homepage, file attachments, and workspace integration"
last_updated: "2026-12-28"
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

### Suggested next step

When Rebel finishes a reply and has a strong idea of what you might ask next, it suggests it, written as your own instruction (for example "Draft the reply to Sam and keep it short"). On your computer it appears as grey text in the empty message box; on your phone, as a suggestion just above the box. Nothing is sent for you:

- **Use it**: press **Tab** on your computer, or tap the suggestion on your phone. The text goes into the message box, where you can change it before you send it.
- **Ignore it**: just start typing. Your words replace the suggestion.

There isn't always a suggestion. Rebel stays quiet when there is no clear next step, when its reply ends with a question for you, or when an action is waiting for you to approve it.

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
- **Memory** — Saved memories appear as rows **By date**, or **By space** when all Spaces are shown, with four memories per Space and **See all**. A memory waiting for your yes is in the notification drawer, with your other approvals.
- **Files** — **Folders** keeps deep trees shallow and folds long breadcrumbs; **List** shows files newest first.
- **Remove and restore** — On your computer, **Remove** takes an item out of the Library without deleting it. Use **Undo** immediately or **Library → Removed from Rebel → Restore** later. Linked and synced Spaces only disconnect. See [Remove and restore Library items](rebel://library/rebel-system%2Fhelp-for-humans%2Fremove-and-restore-library-items.md).
- **Document Editor** — A unified editor for viewing and editing files inline without leaving Rebel. Files open in edit mode by default, with annotated markdown support and document actions. Seamlessly transitions between Library and conversation views.
- **Document outline** — Long documents show a navigable outline sidebar in the editor. Click any heading to jump directly to that section.
- **Share files** — Ask Rebel to share a file with a password you give it or one it chooses, set an expiry and put the link in a draft. Share a dated, read-only copy of a Library file with a public link, with optional password protection and expiry. Text files are readable in the browser; other files get a download link. Only this file is included; other files in the folder stay private. Later edits don't change the shared copy: choose **Update link** to replace it at the same address. An open file has **Share** in its header, which reads **Update link** once the file is shared; you can also ask Rebel to share a file publicly or update its link. Find file, conversation and app links together under **Shared links** in **Settings** → **Workspace**, with **Copy link**, **Update link** and **Stop sharing**. The meeting map pictured in your meeting recap emails is listed there too, as **Meeting map**. It stays as it was, so it has no **Update link**; **Stop sharing** ends it.
- **Content search** — Search across your workspace to find files quickly
- **File search** — Find files by meaning, not just keywords. Use `@files` in the composer

### Conversations

- **Meeting conversations** — Choose **Prep me** from a calendar meeting to open its conversation. Come back to the same conversation for the recording, transcript and follow-up.
- **Auto-save** — Conversations save automatically; no more lost work
- **Message navigator** — Jump between your messages in long conversations
- **Edit messages** — Click any of your previous messages to edit and branch the conversation
- **Export** — In a conversation's **…** menu, choose **Export → Copy text** to copy it as Markdown, or **Export → Save file…** to save it as a Markdown file. The same works from a conversation's menu in the sidebar.
- **Conversation menu** — The **…** menu groups its actions: **Share…**, **Export**, **View**, **Organise** (rename, move to a folder, star, mark as done and the like), **Open in new window**, **Help with this conversation** and **Delete**. A conversation in the sidebar opens the same menu from its **…** or a right-click; only **View** and **Show in sidebar** are just inside the conversation.
- **Reply & Comment** — Select text in Rebel's responses to copy, ask a follow-up question, or add inline comments. Collect multiple comments and send them all at once. See [Reply, Comment & Annotations](library://rebel-system/help-for-humans/reply-comment-annotations.md).
- **Sidebar tabs & folders**: switch between **Active**, **Starred** (the star), **Done**, and **All**. Your **Show** choice applies in each tab, so choose **Show → Automations** to include automation runs or **Show → All conversations** to include every source. You can group related conversations into folders, and mark finished ones **done** to clear them out of Active without deleting them. See [Organising your conversations](rebel://library/rebel-system%2Fhelp-for-humans%2Forganising-conversations.md).
- **Context menus** — Right-click in the conversation area for cut/copy/paste options. Right-click conversations in the sidebar for quick actions like mark as done, star, move to folder, or delete.
- **Privacy Mode toggle** — Flip **Private mode** on from the session settings menu in the message box: Rebel won't learn from the chat automatically, background jobs such as time estimates and suggestions leave the chat out, and riskier actions ask whenever the safety check can't give a clear answer. See [Privacy Mode](library://rebel-system/help-for-humans/privacy-mode.md) and [Session Modes](library://rebel-system/help-for-humans/session-modes.md).
- **Composer settings** — Click the settings menu in the composer to adjust model, thinking effort, and context settings per session.
- **In this conversation** — Look for the pencil-on-a-page icon to the right of Send, or at the top on a phone, in a narrow window, or in a read-only conversation. The number on it counts drafts, Apps, files and other cards made or changed here. Files Rebel read are at the bottom of the list. Pick a card to jump to it or a file to open it. In a long list, search by name or person.
- **Model on this computer** — Once you've set one up, the composer's settings menu has **Use the model on this computer**. While it's on, an **On this computer** pill sits above the message box (click it to go back to online models) and a short note in the conversation says Rebel is working on your computer. See [The model on this computer](rebel://library/rebel-system%2Fhelp-for-humans%2Fmodel-on-this-computer.md).
- **Model switcher** — A toggle button in the top-right corner opens the conversation's model controls. The Working and Thinking model menus list every model. Models you can't use are greyed out under a heading that says what to connect or set up. See [AI models](rebel://library/rebel-system%2Fhelp-for-humans%2FAI-models.md) for the choices.
- **Auto review** — In the composer's settings menu, turn on **Auto review** to catch mistakes. It adds time and usage. Choose a **Reviewer** there; its menu also lists every model, with unusable choices greyed out under what to connect or set up.
- **Share conversations** — Ask Rebel to share a conversation with a password you give it or one it chooses, set an expiry and put the link in a draft. A new link Rebel makes this way shares the whole conversation, including your messages. In a conversation's **…** menu, choose **Share…** to make a public link to a dated, read-only snapshot, with optional password protection and expiry. **Latest result**, chosen first, shares your last finished reply, its views and the files you choose, with the request that led to it. **The whole conversation** shares every message so far, with its views; files aren't included. Form cards and answers submitted through their fields are left out of public conversation copies. Ordinary messages or results that repeat those answers can still be shared, so check what will be shared and untick any files you want to leave out. Recipients see charts, tables and other views in their browser, no app needed. Future messages don't change the copy; choose **Update link** to replace it. Manage conversation, file and app links together under **Shared links** in **Settings** → **Workspace**.
- **Stories** — Ask Rebel to turn several charts, tables or other views into a story, then page through it with **Previous step** and **Next step**, choose **Present** for full screen, or choose **Show in meeting** to put the current step on screen for everyone in a call your notetaker has joined. See [Show a story in the meeting](rebel://library/rebel-system%2Fhelp-for-humans%2Fmeetings-and-notetaker.md#show-a-story-in-the-meeting).
- **Carry on and send back** — On a conversation someone shared with you, choose **Carry on in my Rebel** to get your own private copy, each message dated when it was written, and keep working on it on your computer, the web or your phone. On a finished answer of yours in that copy, choose **Send back**: Rebel shows exactly what will go (the answer, an optional note and your Rebel account name), and once it arrives you see **Reply sent** and **Done**. It appears in the sharer's conversation as a reply under your name. Nothing else from your copy goes back.
- **Edit shared views** — For a conversation containing a supported editable view, choose **People with the link can → Can edit**. Named visitors can change that view, and you can see their changes. Switching back to **View only** keeps changes already made. Conversation text and files remain a snapshot, and file and app links never let anyone change your file or app.
- **Share apps** — Ask Rebel to share an app with a password you give it or one it chooses, set an expiry and put the link in a draft. On an app’s page, or from **Library** → **Apps**, choose **Share** to make a public link, with optional password protection and expiry. People open it in any browser without Rebel, and they can’t change your app or use your accounts, unless you let them send a form that starts one of your automations (below). If you move or rename the app, the link follows it. **Stop sharing** ends the link, and so does deleting the app once your Library has finished syncing it. On your computer or the web, the link is a dated copy of the app with the data it showed you and everything it has saved, and the Share box says what goes along before you make the link. Data Rebel gave the app stays out if you’ve since blocked, disconnected or deleted it; what the app saved for itself goes along. For most apps, people see what the app shows but can’t make changes, and drafts, automations and source details aren’t included. Forms are left out too, unless you choose one people can send. The link doesn’t update by itself: choose **Share** on the app again, then **Update link**, to replace the copy with the latest one at the same address. A link you create on your phone follows the app instead. To let people send a form, set **People with the link can** to **Can send the form**, then pick the **Automation to start**. Each form sent starts that automation in its own conversation, in your cloud, even with your computer closed. It can use the apps you’ve connected, except any that only work on your computer. Rebel asks for your OK more often on these, because the answers come from someone else. If the automation can’t run, the form shows as closed. An app that is only a form needs an automation before you can share it by link. Other shared app views, such as charts or tables, may contain information from form answers. People with the link can use an app that runs its own code: dropdowns, buttons and boxes work, but their changes stay on their own screen and are gone when they reload. It can’t reach your accounts, your Library or Rebel: it shows what it had already loaded for you, and parts that need anything more say they aren’t available. Links made before guests could use apps show a picture of the app until you share it again from its page.
- **Notification drawer** — Approvals live in a notification drawer accessible from the badge icon in the top bar. Pending approvals are grouped by conversation, and compact receipt bubbles confirm each action after you approve. When actions need your approval mid-conversation, a bar appears at the bottom of the conversation: "Rebel paused. X action(s) need your OK" — click **View** to open the notification drawer.
- **Several lookups at once** — When Rebel checks several sources in one step, the conversation shows them as one row for the group. Lookups that depend on an earlier one appear as steps; the rest appear side by side. If any need your OK, they share one approval card (see [The Approval Contract](approval-contract.md)).
- **Structured questions** — When only you know something that would clearly change the result, Rebel asks before it starts, with multiple-choice options inline in the conversation. If it can look the answer up, it does that instead. Pick an option or type your own answer. If you send an ordinary message while a question is open, the question closes; anything you had typed on it goes back in the message box, with a note that it wasn't sent.
- **Questions with blanks** — Rebel can also ask a sentence with blanks to fill. Select a blank to choose an answer, use a small grid for two choices together, or type your own. You can change filled blanks before confirming them all. On ordinary question cards, typing in **Something else** selects that answer.
- **Forms and checklists** — Ask Rebel for a form or checklist and fill it in or correct it in your conversation with familiar controls such as calendars, sliders and validation. The form points out answers that need fixing. Press **Submit** to send the answers to Rebel as one unit; any approval and results stay in the conversation. Pin a form or save it as an app to reuse it. A saved app starts with the answers shown when you save it. If you save it in a Space, anyone with access to the file can see those answers under the Space’s existing permissions. Answers kept from an earlier version of this form appear under **Earlier answers**. They aren’t included when you press **Submit** or save the current form. **Discard earlier answers** below those answers removes them.
- **Rebel's thinking card** — While Rebel works, you usually see a compact progress bar rather than a wall of logs. Expand it to see the plan, what Rebel is doing right now, and optional technical details if you want them. When you work with a Squadron Role, you may see notes from its [lenses](library://rebel-system/help-for-humans/operators.md) under the plan, such as a simpler way to do the task: **Use this** stops the work and starts again that way, and **Keep plan** puts the note away. If a step goes three minutes without any news, the card says “Still on this step, longer than usual.” Rebel keeps waiting and stops nothing by itself: you can let it carry on, or stop the reply yourself.
- **The little town** — When a reply uses more than one kind of tool, or brings in helpers, the thinking card on your computer shows a small town. Each building stands for a kind of tool, such as Messages, Calendar, Files or Web, with the number of steps taken there; press one to see those steps. The figures are Rebel and its helpers, and each helper has a row below the town that opens its work. Click the top of the card to fold it away, and choose **See the work** on a finished reply to see its town again. The town takes the place of Workshop, so there's no longer a setting for the view while Rebel works.
- **Rebel's own notes** — While it works on something long, the notes Rebel keeps for itself appear in the transcript and in the conversation outline, and they stay there when the task is done, so you can see what it was thinking and where it changed course.
- **Making room in a long conversation** — A quiet note tells you when Rebel has condensed earlier messages to make room. Those messages remain here for you to read.
- **Tool activity** — Even when Rebel hasn't answered yet, you still get visible progress instead of the app staring at you in silence.
- **Thinking levels by step** — Expand the work to see the model and thinking level Rebel sent for a step when that was recorded. If the model turned down a level and Rebel tried again, **Earlier requests** shows the first try. An older step may only have its original note.
- **A failed step** — If some look-ups fail, the answer shows one short line, **What didn’t work along the way**. Choose it to see what failed and why, with **Technical details** where recorded. Steps that need your attention, like signing in again or checking whether a message went out, stay in plain view on your computer, phone and browser.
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

Press **Send**, or tell Rebel “send it” beneath an email draft to send what the card shows, including your edits. **Send** sends straight from the card, without Rebel writing a reply first. If the button says **Ask Rebel to send**, the card can't send on its own, so pressing it asks Rebel to send it in the conversation. Once you press **Send**, only that button sends the card; asking in chat won't send it again. The card records **Sent** or **Sent by Rebel** rather than offering to send that version again. If you changed it after Rebel sent it, the card says only the original went. If Rebel cannot confirm a send, check your Sent folder before trying again. When you reopen an email, Rebel first checks how the last send ended, so **Send** can take a moment to appear. It stays away if the email may already have gone out. A draft still waiting for you to send has not been sent.

### Views you can work with

Ask Rebel to show a comparison as a chart, figures as a table, or ideas as a mind map. It may offer a view when that makes an answer clearer. Ask for changes and the view updates in place; its **Updated** time reflects a real data change. New and changed items, or a whole changed section, briefly glow, and a small note by the title says how many things changed ("3 changed"). This works the same on laptop, web and phone; with reduce motion turned on, nothing glows but the note still appears.

- **What-if controls** — Sliders change numbers; tick boxes turn assumptions on or off. Ask “What if we hired two more people?” or “Show our cash runway with sliders for hiring and price changes.” Release a slider or change a tick box to ask Rebel to redraw the chart, table or dashboard. **Asking Rebel to redraw…** appears while the previous result stays visible; wait for the redraw before changing another control. Decision comparisons have the same behavior through switches under **This depends on**. Controls work in conversations, pinned views and [saved Apps](rebel://library/rebel-system%2Fhelp-for-humans%2Fapps.md#try-a-what-if), on your computer, phone and web.
- **Mind maps and diagrams** — Drag and zoom around ideas, fold branches, or use **Fit** and **Read as text** on diagrams.
- **Tracked changes** — In a conversation, ask “tighten this draft and show what changed” to see a comparison. Removed words are struck through and new words are underlined. You can also see these markings when you open a request to edit text in the notification drawer, before you decide whether to approve it.
- **Outlines, timelines and tables** — Click an item and change it. Changes apply as you leave a field; **Undo** in the view's header puts back your last change across the view, and appears when you have a change to undo. An outline that mirrors a document or folder sends each change to that source and shows it once accepted. An outline can also be a checklist: tick the round box beside a row to mark it done, and a ring under the title fills as rows are done, with a count such as "2 of 5 done". Ticks stay through restarts and when Rebel updates the view, and **Undo** takes back your last tick. A checklist from a file or connected source shows the progress recorded there. To update it, edit the source or ask Rebel to tick things off.
- **Kanban boards** — Move tasks between columns by dragging a card or choosing **Move**. A board linked to a connected service changes that service under your usual permissions. Shared boards remain read-only.
- **Action lists** — Press a button beside an item, such as **Draft reminder** or **Snooze until Friday**, to ask Rebel to do it. The button shows **Asked** once Rebel receives the request. After checking the result, Rebel ticks the item off and shows what happened. A Draft button leaves the list as it is: the drafts appear in the conversation, and in a conversation the button comes back once Rebel has finished.
- **Progress cards** — Show goals or budgets as bars or rings. **Update** changes a linked spreadsheet; **Refresh** reads it again. If an Update cannot be confirmed, Refresh before trying again to avoid changing it twice.
- **Galleries** — See posts, pictures, videos, slides and documents side by side. Open one, compare a few, pick a favourite or ask for more like it.

Use **Pin** to keep a view beside or above the conversation. Drag its edge to resize it. On phone and web, open a pinned view from the bar at the top. Choose **Full screen** for a larger view; on your computer and on the web, zoom ranges from 25% to 400%. **Close full screen** takes you back, as does **Esc** on your computer. Choose **Save as app** to keep it in [Library → Apps](rebel://library?filter=apps).

On your computer, on the web and on your phone, a view has one header for **Undo** when available, **Share** when available, **Full screen** and **⋯** (**View actions**). **Share** opens the conversation's sharing options, where you choose what the link includes: the latest result or the whole conversation. An existing link keeps what it shares; a new link made on your phone shares the whole conversation, messages included. A saved App uses its own sharing action. Open **⋯** for **Copy as picture**, **Save as PDF** (a one-page picture with no selectable text), and **Download the data (CSV)** when the view has data in rows. Only supported actions appear. On your computer, a meeting board holds these exports in its existing **App actions** menu. On iOS, file exports open the share sheet; on Android, you pick a folder. See [View controls on phone and web](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md#what-works-on-mobile-and-browser).

Click or tap a chart bar, point, slice or table row to see its value. Choose a suggested question to ask Rebel about that item. Shared views let you inspect the value only.

In a table in the conversation or in **Full screen**, on your computer or the web, drag the line between two headings to widen or narrow a column, or press **Tab** to reach that line and use the arrow keys. Double-click the line, or press **Home**, to put that column back to its normal width. Rebel remembers your widths for that table on that device. On your computer, the web and your phone, a long web address in a table shows as the site's name. Choose it to see the full address, then use **Copy** or **Open** when they appear.

On your computer and on the web, long entries in answer tables show the first four lines. Choose Show more to read the whole entry or Show less to close it. When you search in the desktop app, Rebel opens the entry that contains the match. On the web, your browser can count a match below the fourth line without showing it. Choose Show more in that entry to see the rest.

Wide answer tables with sorting and filtering scroll sideways in the conversation and when you open the view in **Full screen**. On a phone, the first column stays in view as you swipe. In the Rebel phone app with VoiceOver or TalkBack on, all columns scroll together.

See [Amount flow views](rebel://library/rebel-system%2Fhelp-for-humans%2Famount-views.md) and [Maps and place lists](rebel://library/rebel-system%2Fhelp-for-humans%2Fmaps-and-place-lists.md) for other ways to explore data.

### Quick Capture

- **Scratchpad** — Press **⌘/Ctrl+Shift+N** to open the quick-capture modal. Notes live on the left, tasks live on the right, and **New Note** turns selected text into a proper memory file.

### Homepage

The Homepage is your landing surface — the screen you see when you open Rebel, start a new conversation, or come back after a break. It organises what matters into three sections:

- **Today** — Surfaces what needs your attention right now: calendar events, upcoming meetings, and actionable items from your connected tools. Context fields on Today and Actions cards auto-expand for longer notes, so you can add detailed context without cramping. Each card has the same mic button as everywhere else in Rebel — greyed out while another recording is in progress. Refreshes automatically while visible.
- **Chat** — Shows your recent conversations so you can pick up where you left off. The Home chat input includes a mic button; **double-tap while recording** to send your message straight away.
- **Coach** — A carousel of insights and suggestions based on your previous conversations (Private ones left out) and connected tools, including a hero card highlighting what to work on next. Insights expire after 3 days and prioritise by how often you act on them.

At the bottom, find quick links to "What's New", the community, and help. See [Homepage](library://rebel-system/help-for-humans/homepage.md) for the full guide.

When a saved app on Home reads from a connected account, it asks for access if it needs it. See [Keep an app current](rebel://library/rebel-system%2Fhelp-for-humans%2Fapps.md#keep-it-current).

### Calendar

**Calendar** shows your meetings across all your calendars by **Day**, **Week**, **Month**, **List** or **Table** on your computer and the web. On your phone it shows **Day**, **Week** and **Month**; adding, moving and resizing events, and hiding calendars, are done on your computer or the web.

- **Open a meeting** — one click (or tap) anywhere on a meeting opens its meeting file
- **Your own events** — add, move or resize them right on the Calendar; rename or delete one in its meeting file's header, with Undo for a moment after deleting. Other people's meetings stay theirs
- **Notetaker** — choose whether the notetaker joins each meeting
- **Hide a calendar** — open **Calendars** in the top bar and press the eye beside it in the list; bring it back from **Hidden calendars** at the end of the list
- **Briefings and goals** — in Week, a weekly and monthly briefing sit next to your goals, so you can see how your time lines up with what you said mattered
- **How it went** — the morning after a meeting, Rebel adds a private note to its meeting file

### What's New Widget

A sidebar widget shows recent updates and features. The badge clears automatically once you've seen new items. Click to open the full What's New dialog with detailed release notes.

### Ideas for Rebel

**Ideas** is a tab in the **Feedback** window (the **Feedback** button at the top of the window, or **Feedback & bugs** in the Help menu). It's a shared board of what people want Rebel to do next. Anyone signed in to Rebel can see it, and the name you use in Rebel shows on every idea, vote and comment you add: nothing on the board is anonymous.

- **Vote** — press up or down on an idea. Voting up switches on **Tell me when it's available**, so a note reaches your Actions list when the idea is built and ready for you to use. You can switch it off, or on without voting.
- **Suggest an idea** — opens a conversation called "Idea for Rebel". Rebel helps you put the idea into words and checks the board for a similar one first, so you can add your vote and reasons to that instead. It may ask a question or two first; to skip them, press **Post it now**. It then shows you exactly what would be posted. Nothing goes on the board until you press **Post**.
- **Comment** — open an idea to read its comments and add your own. You can edit or delete what you wrote.

The board is on your computer only for now. On your phone or the web, a note about an idea points you to Rebel on your computer.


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
| `rebel://tasks` | Base, on List (your Actions) |
| `rebel://team` | Base, on Squadron (your Roles) |
| `rebel://feedback/bug` | A new conversation to report a problem |
| `rebel://feedback/improvement` | Ideas board, to suggest an idea |
| `rebel://feedback/ideas` | Ideas board |
| `rebel://feedback/ideas/<id>` | One idea on the Ideas board |
| `rebel://feedback/bug?description=...` | A new conversation with what happened written in, ready to check and send (URL-encode the text) |
| `rebel://feedback/bug?stepsToReproduce=...` | The same, with the steps that led to it written in |
| `rebel://feedback/bug?expectedBehavior=...` | The same, with what should have happened written in |

**Usage:** Format as standard Markdown links: `[Settings](rebel://settings)`, `[Report a problem](rebel://feedback/bug?description=Calendar%20sync%20fails&stepsToReproduce=1.%20Open%20calendar%0A2.%20Click%20sync&expectedBehavior=Calendar%20should%20sync)`.

When users tell you in a conversation that they want to report a problem with Rebel, use the `report-a-problem` skill: you write the report with them, and it appears as a card in the conversation that they check, change and send themselves. Nothing goes until they press **Send**. The card works in Rebel on their computer. The `rebel://feedback/bug` link starts the same thing in a new conversation. Summarise the issue in the `description` query param, and include `stepsToReproduce` and `expectedBehavior` when available: your words wait in the message box for the person to check and send, so Rebel doesn't ask again.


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
- **Time Saved** — Track how much time Rebel saves you. Private conversations aren't counted. Weekly stats show in the header; click for detailed breakdowns including all-time totals. Toggle in Settings → Account & Preferences → Appearance.
- **Usage & Insights** — View your API usage, costs, and session statistics in Settings → Usage


## How Rebel connects to Mindstone Rebel

- You point Rebel at a **single workspace folder**, which should be the root that contains your spaces (`Chief-of-Staff/`, `Company/`, `Exec/`, etc.).  
- Rebel reads and writes files inside that workspace only, applying the same sharing boundaries you set up via spaces.  
- Secrets (API keys, tokens) follow the general rules in `secrets-and-passwords.md`: high-risk keys live in per-user settings or environment variables; low-risk communal keys can use workspace-local `.secrets/.env` when appropriate and clearly documented.  


