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

## What it doesn't do

Privacy Mode doesn't change what Rebel can *see*. It controls what Rebel can *do*.

- Rebel still reads files you share
- Rebel still accesses tools you've configured
- Rebel still uses its normal judgment to answer questions
- Your messages and files still go to the same AI provider as in any chat; Privacy Mode doesn't keep them on your computer. [What data can leave Rebel](what-data-can-leave-rebel.md) lists where data goes.

So Rebel still sees your client data in a Private chat; what changes is what it does and keeps afterwards.

## When to turn it off

Once you're done with the sensitive work, turn Privacy Mode off to go back to your normal settings.

---

**See also:**
- [Settings and configuration](settings-and-configuration.md) — where to find all the safety and privacy controls
- [Permissions](permissions.md) — how Rebel handles file and shell access
