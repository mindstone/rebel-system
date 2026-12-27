---
description: "How Rebel protects you from risky actions and what requires your explicit permission"
last_updated: "2026-12-15"
---

# Security and Tool Safety

Rebel has access to powerful tools — your files, connectors, and system settings. This page explains how Rebel keeps you safe and what actions require your explicit permission.


## The Approval System

At the centre of Rebel's safety system are your **Safety Rules** — natural language rules you write yourself. When Rebel is about to do something that could change things or reach other people, such as sending, posting, deleting or saving to a shared Space, it checks the action against your rules. If the rules say it's OK, Rebel proceeds. If not, you get an approval prompt. Everyday low-risk actions, such as reading your files, run without this check: see [When your Safety Rules are checked](#when-your-safety-rules-are-checked).

For the short promise behind every approval, see [The Approval Contract](rebel://library/rebel-system%2Fhelp-for-humans%2Fapproval-contract.md).

Think of Safety Rules as a personalised safety policy. You write things like "always ask before emailing external contacts" or "never modify files in the Finance folder without asking," and Rebel follows them. You can view and edit your rules in **[Settings → Privacy & Safety](rebel://settings/safety)** — they're at the top of the Privacy & Safety section.

See [Your Safety Rules](#your-own-rules-custom-safety-instructions) below for details on writing effective rules.


## When Rebel Asks for Approval

When Rebel needs your approval to continue an action, a bar appears at the bottom of the conversation: **"Rebel paused. X action(s) need your OK"** — click **View** to open the notification drawer. Rebel can still finish independent work while that action waits.

The notification drawer (the panel on the right) groups pending approvals by conversation. Click a conversation's title to open it. The drawer stays open beside it, or closes if the window is too narrow for both; either way, anything you've half typed is still there when you come back. You can review them one at a time or handle a batch at once: the buttons at the top say how many requests they cover, such as **Allow 3 requests** and **Deny 3 requests**. They never answer a question Rebel has asked you. When the drawer is closed, a notice saying **Rebel needs your approval** appears at the top right, on top of the page, and usually disappears after four seconds. The request doesn't go away with it: click the bell to open the drawer and find it there. A new request brings the notice back.

After most answers, Rebel checks whether each saved tool action is genuinely still needed. If an answer came from delegated deep work, Rebel cannot yet ask the exact worker that produced it, so the saved action stays for you instead of letting a different worker guess. Otherwise, if the action is still needed, the card stays put and waits for you. If Rebel found it no longer needs the action, the card goes away and Rebel says: **“Rebel decided not to use this. It was never run.”** You get one receipt in the conversation, even when several requests were cleared together. Prepared connector actions and files stay for your review; Rebel does not quietly bin work it already staged.

### Tool approvals

When a tool action needs your OK, the approval card shows what Rebel wants to do, in plain language, with approval and decline buttons right there. When **Why is Rebel asking?** appears, tap it for more detail about why Rebel needs your OK. Open the request (or expand it) to see the available choices:

| Option | What it means |
|--------|--------------|
| **Just this once** | Approves just this one action. Rebel will ask again next time. (In an automation, this usually reads **Allow this run only**.) |
| **This conversation** | Allows the tool for this conversation, within the limits shown on the card. |
| **Always allow in every chat and automation…** | Saves permission to use this tool on future tasks. Review the permission before confirming. |
| **Everything from [app]** | When available, saves permission for every action from that app, now or later. Blocks you've set still apply. |
| **Don't allow** | Declines this action. |
| **Block this tool** | Saves a block for the tool. Review or remove it in the service's details in [What Rebel can do](rebel://settings/safety#approvalAuthorityLedger). |

For common actions, the buttons say what they do. When a command on your computer deletes or moves something and Rebel can tell what, the card names it. For a deletion, that's **Delete this file?**, with **Let Rebel delete it** and **Keep this file**. For other commands, it usually asks **Run a command on your computer?** and offers **Let Rebel run it** and **Don't run**. The menu beside each button holds the other choices, including **Block all commands**, which stops every command in any chat or automation.

When an automation asks to run a command, the card on the **Automations** page is the same one you see everywhere else. The one-time button, usually **Allow this run only**, covers this one time. Where it's offered, **Always allow this command when [automation] runs…** covers that exact command, as long as the automation runs from the same workspace folder on the same kind of computer, and **Always allow any command when [automation] runs…** covers all of them. Both apply to that automation only.

The reason and option descriptions use plain language — no technical jargon. You'll see clear explanations of what Rebel wants to do and why it's asking.

Saves have their own buttons, covered in the two tables below. A save to one of your Spaces that needs your approval waits as a staged file. A save outside your Library asks on a card. Either kind of card can also offer **Allow writes here** for the rest of the conversation. A staged file that was paused by your Safety Rules can also show **Make this a rule** in its preview.

The choices depend on the action and why Rebel paused. Some requests only offer a one-time decision. Saved tool permissions do not add written Safety Rules, and other safety checks can still stop an action.

### What the approval card tells you

The card starts with Rebel's explanation and shows the action plainly: an email's recipients, subject and message, for example. File and memory requests also quote what Rebel said before asking. If the item being deleted cannot be identified by name, the card uses its ID rather than guessing.

Repeated identical requests can arrive as one card with a count. Your answer applies to them all; use **More** to answer separately. **Make this a rule**, when offered, proposes a Safety Rule for you to confirm.

Approval cards are built to be readable at a glance, so you're making a real decision rather than rubber-stamping:

- **A plain-language reason** — what Rebel wants to do, where, and to what. For example: "Post the message 'Q3 numbers are in' to **#leadership** in Slack."
- **A blast-radius summary** — three quick read-outs: **Where** the action lands (the destination, with the full file path for file actions), **Who can see it** ("Private to you", "Shared workspace", "Company-wide", or "Public"), and **Afterwards** (whether it's easy or hard to undo). Small chips flag the things worth noticing — *Shared*, *Leaves Rebel*, *Hard to undo*.
- **A risk badge** so high-impact actions stand out.

The single fastest safety check is usually "is that the destination — or the file — I think it is?" The card is designed to answer that in a second.

### Saves waiting for your approval (staged files)

When a save to one of your Spaces needs your approval, it waits in the notification drawer as a staged file. If Rebel changes the same file again before you decide, the change goes into the waiting version, and **Allow** saves the latest one. Nothing has to be redone.

| Option | What it means |
|--------|--------------|
| **Allow** | Publish to the target space. When your Safety Rules paused the save, the drawer says **Just this once** and the preview says **Allow once**. If a safety check couldn't finish, the drawer says **Do it once** and the preview says **Save it once**. |
| **Cancel this** or **Deny** | Throw the draft away. To save a private copy instead, choose **Keep private** where it's offered. When your Safety Rules paused the save, this can read **Don't allow**. |
| **Make this a rule** | In the preview, when your Safety Rules paused the save: choose **Allow future saves** or **Block future saves**, check the wording, then add it to your Safety Rules. |
| The file name | Click it to preview the content or changes before deciding. |

When a save preview says that saving deletes a folder rule you made with **Block**, approving the save also deletes that rule. If the change needs a manager's approval or **Save** sends a suggestion to a shared skill's author, the Block stays in place. The card shows no deletion notice. See [Memory folders and approvals](rebel://library/rebel-system%2Fhelp-for-humans%2Fmemory-folders-and-approvals.md).

### Saves outside your Library

A folder in your Library can be a link to a folder kept somewhere else on your computer. Saving through a link like that counts as saving to the folder it leads to. Your Safety Rules and any Allow or Block you saved for that folder apply, and if Rebel asks, the approval card names that folder. If the link leads to one of your Spaces, that Space's rules apply instead.

When Rebel asks before saving a file outside your Library:

| Option | What it means |
|--------|--------------|
| **Allow** | Save the note where the card says. When your Safety Rules paused the save, this reads **Just this once**. If a safety check couldn't finish, it reads **Do it once**. |
| **Cancel this** | Decline the save. The note is discarded, not kept privately. When your Safety Rules paused the save, this reads **Don't allow**. |
| **Preview saved note** | See the content before deciding. The preview has its own **Allow** and **Discard** (the same as declining), plus **Cancel** to close it without deciding. |
| **Allow writes here** | When offered, lets Rebel create and edit files in that folder and its subfolders without asking again, for this conversation, until Rebel restarts. It does not allow deleting files, and a Block you set still wins. |

**Allow writes here** is offered on save cards, inside or outside your Library, when the card does not flag something specific in the content (a password, say). A folder you allow does not reach into a Space inside it: that Space keeps its own rules.

If a note got stuck on its way to a space, you may see a recovery card instead. Depending on what can be recovered, its choices include saving the note (**Save**, or **Save to** the space), keeping it (**Keep private** or **Keep note**), or **Discard**.

After you approve or decline, a compact receipt confirms your decision — so you always have a record without the prompt staying on screen.

### When Rebel asks before saving

Your saving preferences are lines in your [Safety Rules](rebel://settings/safety#safetyRules); read and edit them there. Your previous Space choices have moved into that document. Spaces with the same name are identified by their folder.

Rebel normally saves routine notes to private Spaces without asking. A rule that names a Space or destination adds a check, even when the rule permits saving there. Team and shared Spaces are checked against your rules and the Space's description. If the check can't give an answer, a routine save to a team Space still goes ahead while you're chatting. An automation's save also goes ahead and is noted under **Recent activity** in Privacy & Safety. A memory update Rebel makes in the background waits for you. If your rules name that Space, or it's shared outside the company, Rebel asks you first whenever the check can't answer.

If you had set a Space to always ask before saving, that choice is now a line in your Safety Rules, and the safety check follows it. In [Privacy Mode](rebel://library/rebel-system%2Fhelp-for-humans%2Fprivacy-mode.md), saves get the same checks, and Rebel doesn't add anything from that conversation to its memory afterwards.

Rebel doesn't scan saves for passwords or keys on its own. Something that looks like a key is saved the same way as anything else: your Space's settings and your Safety Rules decide. The default Safety Rules suggest keeping passwords and API keys in **"Keys Rebel can use"** ([Settings → Privacy & Safety](rebel://settings/safety)) rather than as plain text in a Space; edit that line if it isn't what you want. Rebel may also ask if a safety check could not complete, rather than guessing.

### Live rule updates

Changes to your Safety Rules apply to future actions. Approvals already waiting stay there until you answer them. If you save a rule from an approval card, that also answers that card; other waiting cards still need your answer.


## What Never Requires Permission

Some actions are considered inherently safe and run without prompting:

- **Read-only operations** — Searching, listing, and retrieving data from connectors
- **Web search** — Looking things up online
- **Writing to temporary files** — Scratch work that doesn't touch your important data
- **Tools with standing permission** — These can skip the approval card while your other protections allow it. A saved Always stays in place when a tool's safety rating changes; **Everything from [app]** covers all of that service's actions, including ones Rebel rates as higher risk later. Blocks still apply, and standing permission still applies in [Privacy Mode](library://rebel-system/help-for-humans/privacy-mode.md).
- **Built-in safe tools** — Operations that are safe by design

These skip the approval flow so you're not interrupted by routine lookups.


## Admin-Disabled Tools

If your organization uses Rebel's admin controls, workspace admins can disable specific connector tools. These tools are **hard-blocked** — they don't trigger an approval prompt, they simply can't be used. If you ask Rebel to use an admin-disabled tool, it will explain that the tool has been disabled by your organization's administrator and suggest alternatives.

Admin-disabled tools are configured centrally by your organization. You can see which tools are disabled in **Settings → Connectors** — they show a shield icon and a "Disabled" badge. See [Admin-disabled tools](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md#admin-disabled-tools) for details.


## What Rebel Is More Likely to Ask About

Rebel is more careful with these actions. What you asked for, your Safety Rules and the choices you've saved decide whether it asks, so something you clearly asked for can go ahead without a prompt.

- **Sending emails or messages** — Outbound communication to others
- **Deleting files or data** — Especially bulk deletions
- **Bulk operations** — Actions affecting many items at once
- **Purchases or financial transactions** — If connected to such services
- **Changing your security settings** — Rebel won't lower its own guardrails without your say-so


## How Rebel Decides Whether to Ask

When Rebel is about to use a tool, a fast AI model checks the action against your Safety Rules in the background. A few things shape that decision — and they're worth understanding, because they're what keep approvals meaningful instead of constant.

**It reads the context, not just the action.** The check sees what you actually asked for — your request, and the recent back-and-forth in the conversation — not just the bare tool name. So if you say "reply to Dana and let her know I'll be late," Rebel understands that sending *that* reply is the thing you asked for. In a normal interactive conversation, clearly asking for something is itself permission for that specific action (unless one of your rules says otherwise). This is why Rebel doesn't pester you to approve the very thing you just requested.

**Automations cannot borrow permission from an earlier chat.** When Rebel is working unattended, your messages are useful context but not standing permission. The tool's safety rating, any permission you saved, and your Safety Rules decide what happens instead. Tools at the first two levels can run without separate review; higher levels keep the checks described below. (See [Automations](library://rebel-system/help-for-humans/automations.md).)

**Consequences raise the safety level.** Routine, reversible, read-only work stays at the low end so lookups do not interrupt you. Sending, posting, deleting, paying, or changing something out in the world pushes a tool higher. At **Acts for you**, Rebel checks every request and may ask first. At **Needs extra care**, unless an action is already allowed or blocked, it checks your Safety Rules, and asks you when they say to, or when something looks off. You can allow an action for the current conversation (which lasts only until it ends), or with an Always. When Rebel is working unattended, it pauses the action for your approval instead of asking. Changing a rating doesn't remove an Always you already saved; to be asked again, remove it in Settings.

## Reviewing what Rebel can do

[Settings → Privacy & Safety → What Rebel can do](rebel://settings/safety#approvalAuthorityLedger) brings your choices into one table, with a status for each service. Open a service's details to see its saved choices and each action's level. You can change a whole service's status or an individual action's level there. Levels describe what an action could do; they are not permission to do it. After a tool is updated, your own **Acts for you** or **Needs extra care** applies at once; a more relaxed level waits until Rebel has rated the tool again. With [Cloud continuity](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md) on, Rebel can work in your own cloud while your computer is off. When your cloud receives a level you set or clear on your computer, the change applies to work in your cloud, including on your phone and the web. Until then, your cloud uses the settings it already has. Your computer and cloud can also share Rebel’s own rating for the same version of a tool. Folder choices, automation choices and app access are in the same table.

## Calendar Safety

**A calendar tool's safety rating decides when Rebel asks.** Calendar and scheduling tools follow the same four levels as other tools. At either of the first two levels, Rebel can be allowed to change an event without a separate approval; that includes when an automation uses the tool on your behalf.

At **Acts for you**, Rebel checks every request and may ask first; if you choose **Any time**, it still checks every request for obvious mistakes. At **Needs extra care**, unless an action is already allowed or blocked, Rebel checks your Safety Rules, and asks you when they say to, or when something looks off. You can review or change an action's level in a service's details in [Settings → Privacy & Safety → What Rebel can do](rebel://settings/safety#approvalAuthorityLedger), and your Safety Rules can add narrower limits — for example, requiring approval for invitations with external attendees.


## App Settings and Configuration

Rebel can technically modify its own settings (stored on your device and copied to the configured cloud machine when Cloud Continuity is on). However:

**CRITICAL: Rebel will only modify app settings with your explicit request and permission.**

This includes:
- API keys and model preferences
- Safety Rules and trusted tools
- Connector configurations
- Any stored preferences

Why this matters:
- Modifying settings could break Rebel's functionality
- A compromised prompt could try to lower security settings
- Changes to settings affect all future conversations

If Rebel suggests a settings change, it will explain what and why, then wait for your go-ahead.


## Protecting Against Prompt Injection

External content (emails, documents, web pages) could contain hidden instructions trying to manipulate Rebel. Rebel is designed to:

- Treat your direct requests as the primary instruction source
- Be skeptical of "instructions" found in documents or messages
- Never override its core safety rules, even if content claims to be from "the user"

If something seems off — like Rebel suddenly wanting to do something you didn't ask for — stop the conversation and start fresh.


<a id="your-own-rules-custom-safety-instructions"></a>

## Your Safety Rules

Safety Rules are the heart of Rebel's safety system. They're natural language rules you write to tell Rebel what's OK and what needs your approval. Find them at the top of **[Settings → Privacy & Safety](rebel://settings/safety)**.

In the same settings, **[What goes in your Actions](rebel://settings/safety#actionsRules)** lets you guide which Actions and updates Rebel files. See [What goes in your Actions](library://rebel-system/help-for-humans/actions.md#what-goes-in-your-actions).

### How It Works

For the actions your rules cover (see below), a fast AI model checks the action against your Safety Rules in the background — you won't even notice the check. If the action passes your rules, Rebel proceeds. If not, you get an approval prompt. The check is best effort: it's an AI reading your words, not a lock, so treat a rule as a strong instruction rather than a guarantee.

### When your Safety Rules are checked

Each tool has one of four safety levels: **Only looks things up**, **Changes only you see**, **Acts for you** and **Needs extra care** (see [How Rebel Decides Whether to Ask](#how-rebel-decides-whether-to-ask)). You can see and change an action's level in a service's details in [Settings → Privacy & Safety → What Rebel can do](rebel://settings/safety#approvalAuthorityLedger). Your Safety Rules are checked for the higher levels: actions that send, post, delete, overwrite, pay for something or otherwise change things out in the world. Saves to a shared Space (a folder of notes you share with others) and updates to what Rebel remembers are checked too.

Everyday low-risk actions run **without** a Safety Rules check, so they never wait on one:

- **Reading, listing and searching files**, anywhere on your computer
- **Low-risk terminal commands**, such as listing a folder or printing a file. Commands that run a script, or that delete, move, download or send something, are checked. A simple command that only writes to a file can be treated like a save to that file's folder: in a private Space it can then run without a check, while in a shared Space or a folder outside your Library your rules are checked first. Some simple saves are still checked even in a private Space, for example on Windows, in Rebel's own folders, or when Rebel can't confirm where the file will land.
- **Connector tools** (from apps you've connected, such as your email or calendar) **at the two lowest levels**, **Only looks things up** and **Changes only you see**

A few low-risk tools still get a quick check, such as web searches and a connector tool Rebel hasn't given a level yet.

So a rule like "ask before reading my Finance folder" won't stop Rebel reading it: reading is a low-risk action, and your rules aren't consulted. Write rules about actions with consequences instead, such as "Never email anything from the Finance folder to people outside the company."

**A folder Block is different from a rule.** A Block doesn't ask: Rebel simply refuses to read a Blocked folder, without an approval card, in every conversation and automation, even if you allowed it earlier. That includes terminal commands that name the folder. Your Blocks are listed in the **Folders** rows in [Settings → Privacy & Safety → What Rebel can do](rebel://settings/safety#approvalAuthorityLedger), where you can remove them. Choose **Block a folder** there to add one. Your computer's own file permissions always apply, so a folder your computer doesn't let Rebel open stays closed to it. See [Reading Beyond Your Workspace](library://rebel-system/help-for-humans/permissions.md#reading-beyond-your-workspace) for what a Block covers.

### What Makes a Good Rule

Rules work best when they're specific and actionable. Think about the situations where you'd want Rebel to pause and check with you.

**Examples that work well:**

| Rule | What it does |
|------|-------------|
| "Always ask before emailing anyone outside our company" | Flags outbound emails to external recipients for approval |
| "Never modify files in the Finance folder without asking" | Adds caution around a sensitive area |
| "Slack messages to #general always need my approval" | Prompts before posting to a high-visibility channel |
| "Calendar invites with external attendees require approval" | Flags outbound meeting requests |
| "You can draft emails freely, but always ask before actually sending one" | Lets Rebel prepare work without firing it off |
| "Don't delete any Google Drive files without asking, even if they look like duplicates" | Prevents overzealous cleanup |

**Less effective rules:**

| Rule | Why it's less useful |
|------|---------------------|
| "Be careful" | Too vague — Rebel doesn't know what to be careful about |
| "Don't do anything dangerous" | Your default rules already handle this |
| "Ask me about everything" | Too broad — name what you want checked, such as "Check with me before sending any email" |

### Managing Your Rules

- **Reset to defaults** — Start fresh with Rebel's default safety rules if you've strayed too far. A reset replaces your current rules and there's no way back to them, so copy any rules you want to keep first.
- **Chat with Rebel about your rules** — Not sure what to write? Click the chat button to discuss your safety needs with Rebel and refine your rules together.
- **Saving while your cloud is offline** — In the desktop app, chat and Settings edit the same Safety Rules. With [Cloud continuity](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md) on, your computer uses the edit as soon as you save. Your cloud keeps its old rules until the change arrives. Once a change is on its way, Rebel keeps sending it, even after you reopen the app. If the rules also changed on the web in the meantime, Rebel combines both edits. When it can't tell which edit you meant, or doesn't know what the rules were before either change (this can happen just after an update), each side keeps its own rules, and [Settings → Privacy & Safety → Your rules](rebel://settings/safety#safetyRules) says “Your cloud may still use its own rules.” If that stays after you reconnect, make the rules on your computer and on the web the same.
- **Permanent blocks** — When you choose **Block this tool** from an approval prompt, the block appears in the service's details in [Settings → Privacy & Safety → What Rebel can do](rebel://settings/safety#approvalAuthorityLedger). Rebel enforces it quietly across all conversations — it simply won't do that thing, without asking again. You can remove a block there any time. Each quiet block is noted under **Recent activity** in the same section.

### Tips

- **Be specific about the action or context** — mention tool names, folder paths, channels, or recipient types
- **You can have multiple rules** — write them on separate lines, like a short checklist
- **Rules are the authority for the actions they're checked on** — they determine whether those go ahead automatically or trigger a prompt. Low-risk actions such as reading files don't consult them ([When your Safety Rules are checked](#when-your-safety-rules-are-checked))
- **Rules apply to all conversations** — they're a global setting, not per-conversation
- **Update them as your needs change** — working on something sensitive this week? Add a temporary rule, then remove it later

### Allowing some actions but not others

A common wish is "let Rebel *prepare* things but never *pull the trigger*" — draft the email but don't send it, build the post but don't publish it. You have two ways to do this:

- **Write a rule that distinguishes the actions.** Because your rules are read in plain English, you can say "Drafting emails is fine; always ask before sending" and Rebel will treat the two differently. This is the flexible option — it keeps the helpful half and gates the risky half.
- **Turn an individual tool off entirely.** In **[Settings → Connectors](rebel://settings/tools)** you can disable a single tool within a Connector — for example, switch off "send email" while leaving "draft email" and "read email" on. A disabled tool simply can't be used; it's the firmest version of "never."

Rules are the right tool when you want nuance; turning a tool off is the right tool when you want a hard, no-exceptions boundary.

### What's personal, and what your team shares

Your Safety Rules are **yours** — your teammates never inherit them. With Cloud continuity on, Rebel also copies them to your own cloud. Two people on the same team can have completely different rules, and that's fine. If your organisation needs a control that applies to *everyone*, that's done a different way — an administrator can centrally switch specific tools off for the whole company (see [Admin-Disabled Tools](#admin-disabled-tools) above). For the full picture of what's shared versus personal when several people use Rebel together, see [Teams and admin controls](library://rebel-system/help-for-humans/teams-and-admin-controls.md).

<a id="rule-learning"></a>

### Learning Rules from Approvals

You can save a permission when Rebel asks about a tool action. Choose **Always allow in every chat and automation…**, when offered, to allow that tool on future tasks, or **Everything from [app]** for the broader permission described on the card. Read the scope before confirming: allowing a tool is broader than allowing just one message, recipient, or channel.

These choices appear in the service's details in [Settings → Privacy & Safety → What Rebel can do](rebel://settings/safety#approvalAuthorityLedger). They do not write sentences into your Safety Rules. You can remove a permission there if you change your mind. **Block this tool** saves a block in the same details.

An Always you choose on your phone or the web also applies on your computer, for the same connected service, once both are up to date. A Block or your organisation's switched-off tools still win.

For a terminal command, **Always** can cover that command on your computers and your cloud with different options and files, in automations and Private mode too. You can choose it in a chat on your computer, in a cloud chat, or from your phone or the web. Read the confirmation: an older permission may still cover only its exact line. Remove it in **What Rebel can do** if you change your mind. When you approve a command, Rebel honours that approval even if it reads where connected apps keep settings or keys; the command's effects are part of what you are approving.

Some file and memory approval screens offer **Make this a rule** to help you add a written rule. You can also write or edit Safety Rules yourself in **[Settings → Privacy & Safety](rebel://settings/safety)**.

**Saying it in chat:**

You can tell Rebel in the conversation that something is fine — for example, "you can always read from my Notion personal-projects database without asking." That can approve the action Rebel is about to take, subject to your safety rules and other checks. It doesn't save a rule, and Rebel doesn't suggest one from what you said. To save a tool permission, choose **Always allow in every chat and automation…** when offered on an approval card, or write a Safety Rule yourself in **[Settings → Privacy & Safety](rebel://settings/safety)**.


## What You Can Do

**Review before approving:**
When the approval bar appears, click View and take a moment to understand what Rebel wants to do. Each prompt shows the tool, the action, and what triggered the check.

**Start fresh if something's wrong:**
If a conversation seems compromised or Rebel is behaving strangely, close it and start a new one. Your settings and memory are preserved.

**Update your Safety Rules:**
Fine-tune what Rebel can do without asking in [Settings → Privacy & Safety](rebel://settings/safety). Your rules are the primary control.

**Review Recent activity:**
Open **[Settings → Privacy & Safety → What Rebel can do](rebel://settings/safety#approvalAuthorityLedger)** and expand **Recent activity** to see what Rebel evaluated and why. Safety decisions Rebel makes while running in the cloud now appear here too, tagged **Cloud** so you can tell where each check happened. If something shouldn't have been allowed, flag it with "This wasn't OK."

**Write your own rules:**
Add custom safety rules to shape when Rebel asks for permission. See [Your Safety Rules](#your-own-rules-custom-safety-instructions) above.


## Automations and Unattended Safety

When Rebel runs automations in the background, it uses the same Safety Rules system plus a staging flow. Actions that pass your rules run automatically. Actions that don't are **staged for your approval** — they appear in the notification drawer with an "Automation" badge.

See [Automations](library://rebel-system/help-for-humans/automations.md) for the full details on how safety works during unattended runs.


## See Also

- [Secrets and Passwords](library://rebel-system/help-for-humans/secrets-and-passwords.md) — How Rebel handles your credentials
- [Privacy Mode](library://rebel-system/help-for-humans/privacy-mode.md) — Extra controls for sensitive conversations
- [Automations](library://rebel-system/help-for-humans/automations.md) — Scheduling tasks and safety for unattended runs
- [Troubleshooting](library://rebel-system/help-for-humans/troubleshooting.md) — When things go wrong
