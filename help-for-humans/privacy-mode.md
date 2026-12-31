---
description: "Privacy Mode keeps a conversation out of Rebel's memory and makes Rebel ask before riskier actions whenever its safety check is unsure — ideal for sensitive conversations or client work."
---

# Privacy Mode

Privacy Mode is a switch for sensitive work that applies to one conversation at a time. Rebel doesn't learn from the conversation automatically, and it's more cautious with riskier actions. Everyday things, like reading files and searching, carry on without interruptions.

## When to use it

Turn on Privacy Mode when you're working with:
- **Sensitive information** — client data, contracts, confidential projects
- **Unfamiliar territory** — new tools or integrations you want to understand first
- **Shared workspaces** — when you want extra control over what gets written or modified

## How to enable it

In the message box where you type, click the **Session settings** button (the sliders icon), then switch on **Private mode**.

The first time you turn it on, Rebel confirms: "Private mode on. Rebel uses its strictest safety checks and won't learn from this chat automatically."

## What happens when it's on

- **Nothing learned automatically.** Rebel doesn't save anything from the conversation to its memory afterwards. If you ask it to save or remember something, it saves that like any other file, with the same checks.
- **Riskier actions get a second look.** Before a riskier action, such as sending an email, Rebel automatically checks it against your Safety Rules (the instructions you write in Settings → Privacy & Safety), as it always does. Sometimes that check can't give a clear answer. A normal chat can then let a medium-risk action go ahead; a Private chat asks you first. [Security and Tool Safety](security-and-tool-safety.md) explains the risk levels.
- **Everyday actions still just happen.** Low-risk actions, like reading, listing and searching files or looking things up, run without asking or a Safety Rules check, as in any chat; naming them in a rule doesn't change that.
- **Your earlier choices still count.** Permissions you've already given, such as **Always** or **for this chat**, still apply, and so do blocks.
- **The conversation stays yours.** You can't share a link to a Private conversation. You can still [ask a teammate's Rebel in Slack](talking-to-rebel-from-slack.md#ask-a-teammates-rebel) from it; that request follows your permissions and Safety Rules, as in any chat.

### You can still approve actions

When Rebel asks to run a tool, the approval card offers the usual choices: allow once, allow for this conversation, always allow, or Block. Always allow and Block for tools are saved until you remove them in Settings → Privacy & Safety, exactly as in a normal chat, commands on your computer included.

File saves follow the usual [memory approval rules](rebel://library/rebel-system%2Fhelp-for-humans%2Fmemory-folders-and-approvals.md), including the **Save** button that can delete a folder rule made with **Block**.
If the change needs a manager's approval or **Save** sends a suggestion to a shared skill's author, the Block stays in place. The card shows no deletion notice.

## What Rebel does in the background

Rebel does some work by itself, after a reply or later, such as estimating the hours it saved you. These jobs skip a conversation that is Private when they check, so Rebel doesn't use it to:

- save memories
- estimate the hours it saved you, or rate how you work with AI
- make suggestions on Home, including [Daily Spark](daily-spark.md), the small morning note
- collect insights, tips or stories, for you or for your company

A few things to know:

- **Your own search.** You can find a Private conversation by its title or its messages, like any other. Only you can search it.
- **Conversation tools.** Rebel doesn't list, search, summarise or export Private conversations through its conversation tools in chats or automations. You can still ask Rebel to use a Private conversation in that chat itself.
- **Pictures of Rebel's window.** Another chat or an automation can take a picture of Rebel's own window, for example when you ask what's on a page. It can show a Private conversation or its title.
- **The conversation's own helpers still run.** Some small jobs serve only this conversation: its title and summary, the line saying what Rebel is doing, a suggested next step, a guess at how long a task will take, a check that the work is finished, and the safety check before riskier actions. Rebel still does these, using the AI model it uses for background work, which can differ from the one you chat with.
- **Meetings.** Rebel still prepares for a meeting and goes over it afterwards. It leaves out the chat beside the meeting if that chat is Private. If you turn Private mode on while Rebel is using that chat, the next check stops that part of the work. You can retry the notes after the meeting without the chat. The preparation may be missing. If live coaching (tips during a meeting) is on for that meeting, including through your default coach, the coach does see that chat, because it works in it.
- **What counts is the switch as it is now.** Turn Private mode on and jobs that start after that leave out the whole conversation, earlier messages included. Turn it off and Rebel's background work can use the whole conversation again, including what you wrote while it was on. If Rebel has finished rating old conversations, it can rate this one the next time you use it. Some companies [get a report on time saved, tips and success stories](what-data-can-leave-rebel.md); those still leave out the messages you sent while it was on.
- **Rebel can't call back what has already gone.** Turning Private mode on doesn't stop every job already under way, and it doesn't undo what Rebel made or sent earlier, such as a memory or a suggestion.
- **Hours are hidden, not erased.** While a conversation is Private, your totals leave out any hours already estimated for it. Your yearly recap leaves those hours out too, but can still count the conversation in its other numbers. If you delete the conversation permanently, its earlier hours can reappear in your own total, because the setting is deleted with it. Your yearly recap then drops the conversation.
- **On another device, the switch counts once it has synced,** that is, once that device has received the change.

## What it doesn't do

Privacy Mode doesn't change what Rebel can *see*. It controls what Rebel can *do*.

- Rebel still reads files you share
- Rebel still accesses tools you've configured
- Rebel still uses its normal judgment to answer questions
- Your messages and files still go to the same AI provider as in any chat; Privacy Mode doesn't keep them on your computer. [What data can leave Rebel](what-data-can-leave-rebel.md) lists where data goes.

So Rebel still sees your client data in a Private chat; what changes is what it does and keeps afterwards.

## When to turn it off

Leave Private mode on for as long as you want the conversation kept out of those background jobs. If you turn it off, they can use the whole conversation. For other work, start a new chat.

---

**See also:**
- [Settings and configuration](settings-and-configuration.md) — where to find all the safety and privacy controls
- [Permissions](permissions.md) — how Rebel handles file and shell access
