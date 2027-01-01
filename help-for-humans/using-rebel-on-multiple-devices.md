---
description: "What syncs — and what does not — when you use Rebel on more than one computer, or with the web and mobile companions"
last_updated: "2026-12-28"
---

# Using Rebel on Multiple Devices

There are **two different ways** to use Rebel on more than one device:

1. **Install Rebel on another computer**
2. **Turn on cloud continuity** so the web and mobile companions can join in

They solve different problems. Mixing them up is a reliable way to have an unnecessarily philosophical afternoon.

> **Note:** The web and mobile companions are currently in **beta**.

## See also

- [Cloud continuity and mobile](library://rebel-system/help-for-humans/cloud-continuity-and-mobile.md) — Full setup guide for the web and mobile companions
- [Moving Rebel to a New Computer](library://rebel-system/help-for-humans/moving-rebel-to-a-new-computer.md) — Full migration guide (preserves conversations, actions, memories, and settings)
- [Where Rebel Stores Things](library://rebel-system/help-for-humans/where-rebel-stores-things.md) — What lives where on your computer
- [Getting Started](library://rebel-system/help-for-humans/getting-started.md) — First-time setup guide
- [Spaces](library://rebel-system/help-for-humans/spaces.md) — Understanding workspaces and spaces


## Option 1: Use Rebel on another computer

If you install Rebel on a second computer, that second app is its **own desktop installation**.

### What this is good for

- Working from a home laptop and an office laptop
- Reusing the same AI account or API keys on more than one machine
- Sharing workspace files through Dropbox, Google Drive, OneDrive, or similar

### What you need to do on each computer

1. Install Rebel
2. Add your AI provider again (you can reuse the same key or account)
3. Choose the workspace folder for that machine
4. Reconnect your connectors (Google, Slack, and similar sign-ins are per device)

### What can sync between computers

If both computers point at the **same cloud-synced workspace folder**, or both use the same shared Spaces, then these can carry over:

- Workspace files
- Shared Spaces
- Chief-of-Staff files and memories **if** they live inside that synced workspace

That syncing is handled by **your storage provider**, not by Rebel itself.

### If your workspace is in Google Drive

With **Cloud continuity** turned on in **Settings → Workspace → Cloud sync**, new files and edits made on your phone, on the web or by Rebel in your cloud reach your computer automatically when its copy has not also been edited since the last sync. This also works for Dropbox, iCloud, OneDrive and Box folders.

Your computer needs to be running and connected; if your cloud hasn't updated yet, follow any **Update to newest** prompt.

Deleting a file on your phone, on the web or in Rebel's cloud removes the unchanged laptop copy when it next syncs, and deleting it on the laptop removes the cloud copy too. If the copies disagree, Rebel keeps both for review. You can choose from your laptop or from **Actions** on your phone or the web; a saved choice waits for the device that holds the file to apply it. See [File Conflict Resolution](cloud-continuity-and-mobile.md#file-conflict-resolution).

If Rebel can't confirm a deletion — for example, because your cloud's storage changed or your cloud hasn't updated yet — it puts the file back rather than risk losing it.

See [Google Drive Desktop: how files come down from the cloud](library://rebel-system/help-for-humans/google-drive-desktop-local-sync.md#how-files-come-down-from-the-cloud).

### Scratchpad tasks

With **Cloud continuity** on, your Scratchpad tasks are the same on each of your computers. If you change the same task on two computers while one is offline, Rebel keeps one version, usually the one you changed more often. A task you delete is deleted everywhere.

### Streak, badges and level

With **Cloud continuity** on, your streak, badges, level and first-weeks journey are the same on each of your computers. A day counts if you finished a conversation on any of them. If both computers already had chat counts before they first shared them, Rebel keeps the higher count rather than adding them up. Conversations on your phone or the web don't count towards these yet.

### The tools you use most

With **Cloud continuity** on, Rebel can suggest your usual connector tools in new chats on your computers and in your cloud. It uses tools connected where the chat runs and shares that list with supported models only when Rebel can verify who receives the request. Custom gateways don’t get the shared list.

The shared list starts with new uses Rebel can link to your account. Old local counts stay on that computer. Tool use in **Private** mode stays out of the shared ranking. **Remove from cloud** separately controls whether the conversation stays in your cloud.

Settings shows usage on this computer, including Private use here. Resetting while signed in to the account that owns the shared statistics clears both local and shared counts up to the reset. Other computers keep their own Settings counts. If you’re signed out or using another account, you clear only this computer’s counts.

### What stays per computer

These are local to each desktop installation:

- Conversations kept off the cloud
- Computer-specific settings and preferences
- Connector sign-ins
- Device permissions

Your conversation history lives in Rebel's local app data, not in the workspace. So changing or syncing the workspace does **not** automatically sync your full desktop history.

## Option 2: Use cloud continuity for web and mobile

Cloud continuity is the bridge between desktop and the companion clients.

Turn it on in **[Settings → Workspace → Cloud sync](rebel://settings/cloud)**, choose **Cloud continuity**, and then pair your phone, tablet, or browser.

With **Enable cloud auto-update** turned on, Rebel can install its own updates in your cloud. While this computer is on, Rebel can start a troubleshooting chat on its own if it detects a problem that persists. The chat appears in **Conversations** and starts with what Rebel found. If your cloud keeps running short of room, **Cloud sync** can tell you what’s running short and show you the options. See [Let Rebel look after your cloud](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md#let-rebel-look-after-your-cloud).

### What the companions can do now

- Open the **Conversations** tab on mobile
- Continue existing conversations
- See the same [summary of the work](rebel://library/rebel-system%2Fhelp-for-humans%2FRebel-interface.md#conversations) after research or actions, with **See the work** to open the recorded steps
- Start a **new** conversation
- Use the message composer to **type and send** messages (including voice input and attachments on mobile)
- Manage **Actions** — the tab for requests and files needing your attention
- Change what goes in your **Actions** and **For you to know**: **Your guidance** at the top of the tab shows its first lines; type what to change and Rebel starts a chat, suggests the change and saves it once you agree ([What goes in your Actions](actions.md#what-goes-in-your-actions))
- Use **Who does this** on an Action to choose the Role that handles the task. See [how to let a Role start its tasks automatically](cloud-continuity-and-mobile.md#what-works-on-mobile-and-browser).
- Review conflicting file copies in **Actions**, choose either version or keep both, even while your laptop is off
- Read an Action's **Earlier draft**, kept when you edited its draft on two devices that couldn't sync and the newer edit won ([Editing an item](actions.md#editing-an-item))
- Read Chief of Staff's weekly review of your Actions under **This week's review**
- Edit and send drafts in the **Ready to go** section, the same cards as on your computer ([Actions](actions.md#viewing-and-executing)). Choose **Drafts** and review one message at a time. Your other drafts wait under Ready to go. Only a confirmed **Send** advances to the next draft. A draft stays in **Drafts** when sending needs approval or fails. If Rebel says it may already have been sent, check the original app before trying again. **Remove** takes a draft out of Drafts without sending it, and **Undo** brings it back. A draft also steps aside, unsent, once Rebel sends a different message to the same person or chat; **Undo** brings it back too.
- Tick off your own Actions from a document that lists them ([Tick an Action in a document](actions.md#tick-an-action-in-a-document))
- Read and post to a shared Space's **Board**, reply in threads and add pictures ([The Space board](spaces.md#the-space-board))
- Browse your **Examples**, what good and bad work look like to you, and add another
- Open saved apps and read fresh data from your connected accounts. See [Apps](rebel://library/rebel-system%2Fhelp-for-humans%2Fapps.md#keep-it-current).
- Respond to **approval requests** (tool safety, memory writes, "Ask Rebel a question" moments)
- Answer Rebel's questions under **Questions** in **Needs you**, without opening each conversation. Each question shows its conversation's title; tap it to open the conversation. Once you answer, Rebel carries on; if your answer starts a new conversation, such as picking which step of your plan to begin, Rebel opens it for you.
- Use Rebel from a browser as well as the mobile app

On desktop, web and phone, **Actions** has a **List / Board** switch. Your choice is remembered per device, so choosing Board in your browser leaves your computer's choice alone. Board has **Needs you**, **To do**, **Under way** and **Recently done** columns; Recently done shows the newest finished Actions with their **Activity**, and **See all in List** opens the full Done list. See [Actions](rebel://library/rebel-system%2Fhelp-for-humans%2Factions.md#viewing-and-executing).

### What still requires desktop

- Full settings management
- Workspace / library browsing
- Space and memory management
- Connector setup and deeper admin-style controls

Cloud continuity is what makes the web and mobile companions work. A shared workspace folder alone is **not** enough.

### Finding conversations on mobile

With Cloud Continuity on for a computer, Rebel syncs all your conversations from that computer to your cloud, including conversations marked done. Conversations you've removed with **Remove from cloud** stay out of syncing until you choose **Keep in cloud** on desktop. Conversations belonging to another account aren't sent to your cloud.

Mobile and browser may organise or filter the list differently from desktop. If a conversation seems missing, check the current filter, refresh, and give the desktop that last changed it time to finish syncing. You don't need to pin a conversation for it to sync.

See [Which Conversations Show Up On Mobile?](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md#which-conversations-show-up-on-mobile) for details.

## Quick comparison

| What you want | Second desktop install | Cloud continuity |
|---|---|---|
| Work from another computer with the full desktop app | Yes | Not the main purpose |
| Use Rebel from your phone or browser | No | Yes |
| Sync workspace files | Yes, through your storage provider | Yes, through cloud continuity |
| Sync full desktop conversation history automatically | No | Not as a second desktop archive |
| Start and send conversations away from your main computer | Only on that second desktop | Yes |
| Manage full app settings | Yes | Desktop still required |

## Quick Reference

| | Shared/synced workspace on two desktops | Cloud continuity companions | Per-device only |
|--|:-:|:-:|:-:|
| Workspace files / shared spaces | Yes | Yes | |
| Chief of Staff files and memories | If the workspace itself is synced | Yes | |
| Web / mobile conversations | | Yes | |
| Start new conversations on mobile / web | | Yes | |
| Message composer on mobile / web | | Yes | |
| Conversation history as a full desktop archive | | | Always |
| Settings and preferences | | | Always |
| Connector sign-ins | | | Always |
