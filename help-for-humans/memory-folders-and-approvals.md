---
description: "User-facing guide to where memory belongs, how sensitivity markers work, and what approval buttons mean when Rebel wants to save something"
last_updated: "2026-12-27"
---

# Memory Folders and Approvals

Rebel remembers useful things by saving them into the right place inside each space.

The short version:
- **`README.md`** = the most important context Rebel should keep top-of-mind
- **`memory/topics/`** = reusable notes and background knowledge
- **`memory/sources/`** = original material like transcripts, captured docs, and raw source files

## See also

- [Spaces](rebel://library/rebel-system%2Fhelp-for-humans%2Fspaces.md)
- [Privacy Mode](rebel://library/rebel-system%2Fhelp-for-humans%2Fprivacy-mode.md)
- [Where Rebel stores things](rebel://library/rebel-system%2Fhelp-for-humans%2Fwhere-rebel-stores-things.md)
- [Memory System Tutorial](rebel://library/rebel-system%2Fhelp-for-humans%2Ftutorials%2F251216a_rebel-memory-system-tutorial.html)

## First-time setup: what goes where?

If you are new to Rebel, this is the easiest way to think about it:

| Put it here | Use it for | Good examples |
|---|---|---|
| **Space `README.md`** | Short, high-value context Rebel should remember often | who you are, how you like to work, team norms, current priorities |
| **`memory/topics/`** | Reusable knowledge that matters, but does not need to load every single time | project notes, people profiles, recurring decisions, research summaries |
| **`memory/sources/`** | Original material Rebel may want to cite or revisit later | meeting transcripts, imported docs, captured web pages, raw notes |

### A simple rule of thumb
- Put the **headline version** in `README.md`
- Put the **fuller reusable version** in `memory/topics/`
- Put the **original source material** in `memory/sources/`

If you only remember one thing: keep `README.md` short and useful. It is the front door, not the garage.

## Change or forget a memory

Ask Rebel to correct a memory, remove a fact or forget it altogether. A forgotten memory stops appearing in search, and Rebel stops repeating it from earlier chats (unless you ask what was said back then); if you tell Rebel the fact again later, it can remember it again.

You can also edit memory pages yourself in Library. Your edits take priority over older background updates. They do not lock the page: when you ask Rebel to change it, it can use your edited version as its starting point, with the usual save permissions.

## Memory sensitivity markers

Inside a memory topic file, you can use headings to make sharing boundaries obvious.

### `## PERSONAL`
Use this for information that should stay private to you.

Examples:
- salary, equity, or finances
- health or family matters
- private reflections
- sensitive personal preferences

### `## SPACE-SHAREABLE`
Use this for information that is safe to share with the people who already have access to that space.

Examples:
- project status
- meeting takeaways for that team
- client facts that are appropriate for that shared space
- working decisions the space should remember

### When to use these markers
Use them when one file contains a mix of private and shareable material.

If everything in the file has the same sensitivity, keep it simple — you do not need headings just for the theatre of it.

If you are unsure, treat it as private first and share later on purpose.

## How automatic memory updates work

Rebel can update memory after a conversation when it spots something genuinely worth keeping. You do not have to save every note by hand.

Your saving preferences are lines in your [Safety Rules](rebel://settings/safety#safetyRules); read and edit them there. Your previous Space choices have moved into that document. Spaces with the same name are identified by their folder.

Rebel normally saves routine notes to private Spaces without asking. A rule that names a Space or destination adds a check, even when the rule permits saving there. Team and shared Spaces are checked against your rules and the Space's description. If the check can't give an answer, a routine save to a team Space still goes ahead while you're chatting. An automation's save also goes ahead and is noted under **Recent activity** in Privacy & Safety. A memory update Rebel makes in the background waits for you. If your rules name that Space, or it's shared outside the company, Rebel asks you first whenever the check can't answer.

If you had set a Space to always ask before saving, that choice is now a line in your Safety Rules, and the safety check follows it. In [Privacy Mode](rebel://library/rebel-system%2Fhelp-for-humans%2Fprivacy-mode.md), saves get the same checks, and Rebel doesn't add anything from that conversation to its memory afterwards.

### What something specific looks like

When Rebel spots something specific, the approval card says **what** it is worried about — for example, something that looks like a password or key, personal details, or account and security information. You get a reason to review, not a vague raised eyebrow.

There is no separate built-in check for passwords and keys: a save that contains one is decided by your Space's settings and your Safety Rules, like any other save.

A later change to the same file from the same conversation replaces the draft waiting for review. If you press **Save** and see “Rebel updated this draft after you opened it,” your answer wasn't used. Open the latest draft from the list of files waiting for approval in Base's **List** and review it before saving.

A save from another conversation gets its own card, so the two wait side by side. This includes drafts from conversations on your phone or the web. Approve one, and Rebel shows you how the other differs from what just landed before you decide on it.

## Where approvals appear now

When Rebel needs your OK, you will usually see a bar at the bottom of the conversation saying:

**"Rebel paused. X actions need your OK"**

Click **View** to open the notification drawer and review the pending items.

## The button labels you will see

There are two common memory approval flows.

### 1) Staged memory files
This is the most common cautious path. Rebel saves the draft safely first, then asks you what to do with it.

Buttons you may see:
- **Save** or **Save to [space]** — save the memory to the space it was meant for, named on the card
- **Keep private** — save it to your private space instead, when offered
- **Discard** — delete the waiting draft without saving it anywhere; this can't be undone
- **Preview** — open the full diff before deciding

If a draft is waiting because you blocked its folder with the **Block** button, the save card can say “If you save, this rule is deleted from your Safety Rules, so it won't block future saves to this folder.” Pressing **Save** on that card deletes the rule after the file is saved. A rule you wrote in your own words stays in place, and the card gives no deletion notice for it.

If the change needs a manager's approval or **Save** sends a suggestion to a shared skill's author, the Block stays in place. The card shows no deletion notice.

Buttons that answer several requests at once (such as **Allow 3 requests** in the notification drawer, or **Save all** on your phone or the web), and buttons you press directly on a notification, leave the Block in place. If Rebel saves the file and can't delete the rule, it says “File saved, but the rule blocking this folder is still in place. You can delete it in Settings, under Safety Rules.”

In the notification drawer, a card that shows the line about deleting the rule has a **Save** button. **Discard** removes the draft.

In some shared Spaces, a Space manager has to approve a change before it's shared. If Rebel has already sent your change to a manager, **Discard** and **Keep private** first take that request back. If Rebel can't take it back, it keeps your draft and tells you why. The copy it sent may still be shared, or may have been shared already, and removing your draft doesn't undo that.

### 2) Direct memory approvals
Sometimes Rebel needs an immediate yes/no decision instead of the staged-file route.

Buttons you may see:
- **Save** — save it to the target memory location
- **Keep private** — save it privately instead
- **Discard** — do not save it anywhere
- **Preview** — inspect the content first

## Getting too many approval cards?

- **Edit your saving preferences.** Open [Safety Rules](rebel://settings/safety#safetyRules) and change the line for the Space. Settings → Workspace → Spaces also links there.
- **Allow saves to a Space for this conversation.** If the save card offers **Allow saves to [space] for this conversation…**, choosing it lets Rebel create and edit files anywhere in that Space without asking until the conversation ends. It can’t delete files, and another conversation or another Space still asks.
- **Always allow saves here.** The same menu can allow saves to this file, this folder or all of the Space from now on, with **Always allow in every chat and automation**. The choice works the same on your laptop, your phone and the web. You can remove it any time on your computer, in **Settings → Privacy & Safety → What Rebel can do**.
- **Always allow when an automation runs.** When an automation asks, the menu also offers **Always allow when** followed by the automation's name. Only that automation stops asking about saves there; other chats and automations still ask. You can remove it in that automation's settings. Neither Always choice lets Rebel delete files.
- **Moving a memory into a folder follows the same choices.** When Rebel tidies your memory by moving a topic, it moves without asking where you always allow saves at both the old and the new place. Where you blocked saves at either place, the topic stays where it is and Rebel says why. Anywhere else that would ask, it also leaves the topic where it is.
- **Check what happened without a card.** **Recent activity** under **[What Rebel can do](rebel://settings/safety#approvalAuthorityLedger)** shows what Rebel saved without asking and why.

## Where staged files live before you decide

Review waiting drafts in **Approvals**. Rebel keeps them in a private working folder until you decide. That folder is not shown in **Files**; hiding it deletes nothing.

If the file changed after Rebel drafted its edit, Rebel first tries to combine the two. It only does this when your changes and its draft don't overlap, for example when only a "last checked" date moved. It still asks before saving when your settings say to. If this happens after you press **Save**, the card comes back saying Rebel combined both versions, and **Save** then writes the combined text. If it can't combine them, it shows you the conflict instead of quietly bulldozing it.

If the saved file is gone, **Preview** says so and usually still shows Rebel's draft. If the original file has moved or been deleted, you can usually save the draft as a new file. If it was only renamed, **Preview** finds it and offers to update it there.

If two drafts are waiting for the same file, each has its own card. You can decide on one while the other waits.

## Privacy Mode keeps the conversation out of memory

When [Privacy Mode](rebel://library/rebel-system%2Fhelp-for-humans%2Fprivacy-mode.md) is on, Rebel doesn't add anything from the conversation to its memory afterwards. Files you ask it to save get the same checks as in any other conversation.

Use it when you want maximum control for sensitive work. You can toggle it from [Settings → Privacy & Safety](rebel://settings/safety).

## Best practice for sources

Use `memory/sources/` for original material, then let `memory/topics/` point back to it rather than copying everything across.

That gives you:
- cleaner topic files
- easier tracing back to the original
- less duplicated clutter

A transcript is a source. A distilled summary of what matters from that transcript is a topic.

When you ask Rebel to share part of a source with another space, it prefers the least-rewritten version that is safe to share. When the private and shareable parts are cleanly separate, Rebel can prepare a **partial copy** of the original for you to review — the real words, with the removals shown — because the original can't misremember. When they're woven together, a summary is safer. Either way, Rebel shows you the result in the conversation and waits for your approval before saving anything.
