---
description: "How to use Rebel Actions to save tasks for later and have Rebel execute them on demand."
last_updated: "2026-12-03"
---

# Rebel Actions

*Formerly known as Inbox.*

Rebel Actions is your "later list" — a place to save actionable items and have Rebel execute them when you're ready. Only the good stuff makes it in.

## See Also

- [Scratchpad](library://rebel-system/help-for-humans/scratchpad.md) — Quick-capture notes (lives in the Actions tab)
- [Keyboard shortcuts](library://rebel-system/help-for-humans/keyboard-shortcuts-and-hotkeys.md) — Quick access with ⌘/Ctrl+I; Enter sends even while Rebel is working

## How It Works

Ask Rebel to save something for later, and it appears in your Actions list. When you're ready, click an item and hit the action button to have Rebel run it as a new conversation.

**To open:** Click the **Actions** tab in the main navigation, or press **⌘/Ctrl+I**.

The Actions tab also includes the **Scratchpad** for quick note capture — switch between them using the tab bar at the top.


## Adding Items

Just ask naturally:

- "Add to my actions: summarise yesterday's meeting notes"
- "Remind me to draft the Q1 budget proposal"
- "Save for later: research competitor pricing"
- "I need to update the team wiki with the new process"

Rebel will confirm when it's added.

### Automatic Items

Rebel also adds items on your behalf. **Morning Triage** runs at 07:30 each day and looks through recent email, calendar and messaging activity. **Source Capture** looks for Actions in new sources throughout the day and adds an Action to prepare for each upcoming meeting. When a meeting transcript is saved, **transcript analysis** looks for your own next steps, requests you need to send to hand work to someone else, and follow-up drafts.

All three use the same judgement: does something personally need you to act? A newsletter, an FYI or work that's already handled doesn't need another checkbox.

### Suggested Actions

When Rebel is less sure something needs you, it suggests it instead of adding it. Suggestions sit in a **Suggested** group at the top of your Active list as Action cards. The newest one is open; past four, **Show all** lists the rest.

- **Start a new conversation** — start it right there on the card. Anything you type in **Anything to add?** goes along with the details Rebel already gathered.
- **Add to Actions** — keep it as an ordinary Action for later.
- **Dismiss** — Rebel won't suggest it again. **Not useful** or **Not an action** tells it why.

If a suggestion says **May be the same as** another Action, click the name to open that Action. If they aren't the same, choose **Not the same**: Rebel remembers your answer and stops linking the two.


## Quality Filtering

Not everything deserves a spot in your Actions list. Rebel evaluates each item for relevance before it lands, so you only see things that are actionable and worth your attention.

**What gets filtered out:**

- **Low-signal items** — Vague reminders, redundant follow-ups, or items with no clear next step
- **Other people's tasks** — If a meeting generated an action item assigned to someone else, Rebel keeps it out of your list
- **Stale items** — Items tied to events that have already passed are tidied away automatically (they're listed under **Handled for you** and easy to get back — see **Auto-archived** below)

**Duplicate detection:** Rebel catches near-identical items before they clutter your Actions list — using similarity checks to spot items that say the same thing in slightly different words. If a meeting generates two action items that are essentially the same, only one makes the cut.

**Meeting follow-ups:** Rebel checks your meeting tasks against existing and archived Actions too, so a second look at the same transcript doesn't create another copy of the same task.

**Categories:** Each action item is tagged with a category — like *meeting action*, *follow-up*, or *user request* — so you can quickly scan what's what. Categories also feed the **Priority** filter, so you can pull up the items that matter most in a click.

This filtering works both for new items and retroactively: when Rebel's filtering improves, it revisits your existing Actions list and tidies up anything that no longer meets the bar. The result is an Actions list that stays lean without you having to maintain it.


## Viewing and Executing

At the top of Actions, choose **Go through my Actions with Rebel**. Rebel proposes items that look done or stale, applies the selection only after you decide, and may prepare replies for you to review and **Send**. This review is separate from automatic stale-item cleanup.

On desktop, the web and your phone, use the **List / Board** switch to choose how Actions are laid out. Rebel remembers your choice on each device.

**Board** has four columns: **Needs you**, **Up Next**, **In progress** and **Done**. The first three keep the same Action controls as List. **Done** shows the newest finished Actions with their **Activity**; choose **See all in List** to open the full Done list with your filters kept. A shortlist, with somewhere for the long list to live.

On desktop, **List** has a sidebar down the left that lets you switch between seven views:

**Needs you** — Actions whose conversation is waiting on you: a question to answer or something to OK. **Answer** opens the conversation right at that point.

**Active** — Everything still waiting for you. Items are grouped by when they're due — **Today**, **This Week**, **Future date**, and **Someday** — so the list reads like a plan, not a pile. Each item shows its title and description, when it was added, any referenced files, links, or emails (Linear issues, GitHub PRs, Asana tasks included), and draft content if Rebel prepared something ahead of time. When Chief of Staff is handling a question for you, **Chief of Staff is handling** lists it at the top. An Action Rebel has worked on shows its conversation, with that conversation's plan when there is one, and **Open conversation**. An Action that came from an automation or another conversation offers **Open original conversation**, which takes you back to where it came from.

**Chief of Staff's weekly review** — Chief of Staff's scheduled tidy also goes through your open Actions. It looks for work with no real change in three weeks, tasks that already look done, questions that are stuck, likely duplicates and priorities that seem off. Where a rule you've taught Rebel for your Actions covers an Action (they're listed under **Rules you've set** at the top of Actions), it can reprioritise, merge duplicates and clear stale or finished Actions; anything newer you've done to an Action wins. Its findings sit under **This week's review** in **Chief of Staff is handling**, on your computer, phone and the web, with a short line when a review is overdue or didn't finish. A merged or cleared Action says Chief of Staff did it, and **Restore** brings it back, and Chief of Staff won't propose that same change again. Actions you already had start counting their three weeks from their next change, so stale ones show up gradually.

**Up Next** — A short focus list: just the items you've flagged as next up, in the order you queued them, capped so the list stays a shortlist rather than a second pile.

**In progress** — Actions whose conversation Rebel is working in right now. **Open** takes you to the conversation. If Rebel needs you along the way, the Action moves to **Needs you**.

**Done** — Tasks you've completed, including ones Rebel finished for you. An item that finished because *you* asked it to finish on its own is credited to you, not to Rebel. Under an Action Rebel worked on, **Did you use this?** asks whether its work was any use: **Used it** (then **Did it get the result you wanted?**: **Yes**, **No** or **Too early to say**), **Didn't use it** (then **What was off?**, with room for an optional note) or **Skip**. You can change an answer later. Answer on desktop, the web or your phone; the answer follows you. Your answers, and the changes you ask for along the way, teach only your own Rebel. When a correction reads like a standing rule for a Space ("board summaries here always…"), Rebel may offer to add it as one line to that Space's instructions, which Rebel follows in all later work in that Space. You see the exact line first: **Allow** adds it, **Deny** leaves the instructions as they were.

**Dismissed** — Things you've cleared out. A short trail stays here in case you want them back.

**Handled for you** — Things Rebel closed out on its own judgement: stale items it tidied away on your behalf, each with the reason and a one-click **Restore**, alongside items it decided were already done. (See **Auto-archived** below.)

Use **Search** above the list, and **From** (filter by source), **Priority**, **Label** and **Space** in the sidebar, to narrow things down. On desktop, **Search** also offers your labels under **Tags**: the same choice as **Label**, a step closer. In **Up Next**, only tags you pick there narrow the list. On the web and your phone, use the **Label**, **Priority**, **From** and **Space** dropdowns (**Space** shows once an Action is filed in a Space). If your filters leave the list empty, a **Clear filters** button appears so you're never stuck staring at nothing wondering where everything went.

When an item is waiting, it says what for and, when known, how long: "Waiting for your answer · 20 min", say.

### Opening an item

Click any item to open its **detail view** — a focused panel showing the full title, description, any references (files, links, emails), and draft content if Rebel has prepared something. From here you can add context, execute, or dismiss the item without losing your place.

**Activity:** Every opened Action keeps a short history, newest first, with when each thing happened: when it was added, the answers given to Rebel's questions, guidance you added, when you stopped Rebel's work or marked an Action done without a check, and whether you reopened or restored something Rebel had closed. On a card it's folded under **Activity**; the detail view and your phone show it already open. Finished Actions keep their Activity too, in List and Board on desktop, the web and your phone. On desktop and the web, **Details** keeps their dates, priority, Space, source and referenced material within reach, and **Open conversation** returns to the work. On your phone, finished Actions offer **Activity** and a conversation link when there is one. If there's more than fits, choose **Show earlier activity**.

**Changing an answer:** Above the Activity, an Action lists the answers you gave to its latest questions. Gave the wrong one, or the plan moved? Choose **Change answer**, type the new one and **Save answer**. A draft Rebel wrote on the old answer stays readable under **Earlier draft · before your change**. The change shows in Activity, and it works the same on desktop, the web and your phone, or just tell Rebel in a conversation. An Action that is already done or dismissed keeps its answers as they were.

Changing an Action's priority is recorded there too, whether you change it yourself or ask Rebel to.

Context fields on both Today and Actions cards **auto-expand** as you type, so longer notes don't get cramped into a single line. Just keep typing — the field grows to fit.

### Editing an item

Got the title slightly wrong, or want to tweak a draft before sending? Click into an item's title, description, or draft and edit it in place. Your changes are saved as you go — no separate "edit mode" to toggle.

### To execute a task:

1. Choose **Start**, add any extra context in its box and send it. Rebel opens an ordinary conversation on the device you're using, with the Action's details at the top, and works on it there like any other conversation. If a referenced file cannot be opened, the box names it before you send.
2. Prefer to talk? Use the **mic button** for voice input.
3. The Action stays linked to that conversation: it shows **Running** while Rebel works, **Needs you** when Rebel asks you something (**Answer** takes you there), and **Open** otherwise. Choosing it again opens the same conversation rather than starting a second one.

**Mark done when finished:** Set this in **Start**'s box. When it's on, Rebel marks the Action done once the work is fully finished, never while it is still waiting on your answer or has a check-back scheduled. When it's off, the Action stays open for you to mark done yourself. A draft you've edited while Rebel works stays yours.

**Who does this:** With Squadron on, **Start**'s box also asks who does the work. Pick one of your Roles, or leave it on Chief of Staff (or **New conversation** if you haven't set one up). The Role you pick gets the Action and the details Rebel already gathered, works in that Role's conversation, and shows on the card as the Action's owner. Changed your mind after it started? Pick another Role on the card, on any device. The next reply comes from the new Role, and nothing already done is lost. The conversation header shows who Rebel is working as, with **View Action** to return to its card.

**Voice input:** Click the mic button to dictate your context instead of typing it.

When you execute or archive an item, it moves immediately with a smooth animation — no waiting around. Changed your mind? An **Undo** option appears briefly so you can reverse the action before it's final.


## Scheduling

Your Active list groups items by **Today**, **This Week**, **Future date**, and **Someday** — so when you'll get to something is baked into where it sits.

When Rebel finds an Action that came with no deadline, it suggests one: two days if someone is waiting on you, otherwise a week. Move it if that's wrong.

**Ways to schedule:**
- **Presets** — Click the schedule control on any item and pick **Today**, **Tomorrow**, **This Week**, or **Later**
- **Pick a date** — Choose "Pick a date…" for a specific day
- **Someday** — For things you'll get to eventually, with no deadline pressure. They tuck into their own group at the bottom, out of the way but not forgotten.
- **Keyboard shortcut** — Press **S** with an item selected to open the schedule picker

**Batch it.** Select several items and a toolbar appears — schedule, set priority, mark done, or dismiss the whole lot in one go. Handy for triaging a full Actions list in the morning.

**Snooze without changing the deadline.** Choose **Snooze** to set an Action aside for 3 days, your own default, or a number of days you pick. It waits in **Snoozed**, showing when it will return, then comes back by itself. Snoozing works on desktop, web and phone and leaves the due date unchanged. Future-dated items also stay off Home until their day; items due this week stay visible so deadlines keep their lead time.

**Changed your mind?** An **Undo** option appears briefly after scheduling, so you can reverse it before it sticks.

**Auto-archived (what Rebel tidied away).** Rebel quietly clears out stale actions — meeting prep for meetings that already happened, "do this today" items from last week, and the like. It doesn't interrupt you to say so, but nothing disappears without a trace: everything it archived lives in the **Handled for you** view — separate from the things *you* dismissed — each with the reason it was cleared and a one-click **Restore**. Your own manually-added actions are never auto-archived. If Rebel tidied away something it shouldn't have, restore it — and stay tuned: teaching Rebel *why* is coming next.

With Cloud continuity, this cleanup can carry on while your computer is off and return to it when it reconnects.


## Today Card Actions

Items that surface on the **Today** section of your homepage have inline actions so you can triage without opening the full Actions view:

- **Done** — Mark an item as complete
- **Archive** — Put it away for later
- **Dismiss** — Clear it from your list (it keeps a short trail in the Dismissed view, and Undo brings it straight back)

**Mark done when finished:** Toggle this on for items you want Rebel to close out itself once the work is fully finished. (This was previously called *Auto-done*.)


## Archiving

Not every task needs Rebel to run it. Archive items when:
- You've handled them yourself
- They're no longer relevant
- You want to clean up your pending list

To archive: Click the archive button on any pending item.

Items you archived yourself are under **Dismissed** on desktop. To restore an item Rebel cleared, use **Handled for you** on desktop. On the web, use **Archived**. Restore it there to bring it back into your active list.


## Sending While Rebel Is Working

When Rebel is mid-task and you want to say something, there are two options and no third.

**Send.** Press **Enter** or click **Send**, exactly as you would when Rebel is idle. Your message — files included — reaches the task Rebel is already running, as soon as that task comes to a natural break. It does not stop the work, and it does not wait until the end. You'll see it appear beside the run as a short note, with Rebel's reply to it.

**Stop.** Click **Stop** to end the current task. Your draft and any attached files stay in the composer, so you can send them the moment Rebel is free. Use this when you want a genuinely different direction rather than a course correction.

That's it — no queueing to think about, and no separate "send now".

### What if Rebel finishes before my message lands?

Then it becomes your next message and runs on its own, files and all. Rebel tells you what happened rather than guessing: **"Missed it — sends as your next message."** If Rebel picked it up but couldn't confirm it in time, you'll see **"Couldn't confirm Rebel picked this up"** with a **Try again** that puts your text and files back in the composer — deliberately honest, because "couldn't confirm" is not the same as "didn't see it".

One caveat worth knowing: attached files are held only while the app is running. If you quit and reopen before a message goes out, Rebel restores your text and asks you to reattach the files rather than pretending it still has them.

### What happens to the work in progress when you Stop?

Short version: it isn't thrown away, and Rebel doesn't rewind — it stops, keeps what it had so far, and carries on from there with your next instruction.

- **Nothing already done is lost.** Whatever Rebel had written or worked out up to the moment you stopped stays in the conversation. You don't start from a blank slate.
- **It's steering, not a fresh start.** Your next message isn't a brand-new, amnesiac request. Rebel can see everything it was doing and picks up with your new instruction in mind.
- **One thing to watch: stopping mid-action.** If Rebel was part-way through an *action* with real-world effects — sending an email, editing a file, posting a message — stopping can leave it partway. That step might not finish, or it might have already gone through. If Rebel is mid-action on something you care about, prefer **Send** so it finishes cleanly, or stop and then ask Rebel to double-check what actually happened.

**Rule of thumb:** **Send** to redirect or add information; **Stop** only when you want the current work to end.

### Messages waiting on another conversation

If you send to a conversation Rebel is busy with while you're looking at a different one, the message waits and goes out when that task finishes. You'll see a line above the composer there — *"1 message waiting. Sends when this task finishes."* — and a small clock on that conversation in the sidebar, so nothing is quietly parked out of sight. Waiting messages can't be taken back; if one can't be delivered at all, Rebel says so and offers to put it back in your composer.


## Example Workflow

> **You:** "Add to my actions: write a LinkedIn post about our new feature launch"
>
> **Rebel:** Added "Write a LinkedIn post about our new feature launch" to Rebel Actions.

Later, open Rebel Actions, click the item, and choose **Start** to have Rebel draft the post — then review what it hands back.


## Coaching Insights

After conversations, Rebel sometimes spots patterns — a win, a useful learning, a reflection, or a follow-up worth considering. These now live in **Coach** and its Homepage carousel by default, not in Actions.

If you explicitly ask Rebel to turn one into a task, it can become an Action. Otherwise, third-party-owned follow-ups and reflective material stay with Coach, where they belong. Not every thought needs a checkbox.

Insights auto-expire after **2 days** so Coach doesn't accumulate stale suggestions. If one catches your eye, act on it before it quietly sees itself out.

When you dismiss an insight or suggestion, Rebel treats that as scoped feedback about what not to suggest next time. It is not a brittle keyword blacklist; it is more of a polite note to self with boundaries.


## Email Integration

When Rebel works with your email (through [Google Workspace](library://rebel-system/help-for-humans/connectors/google-workspace.md) or similar connections), action items can include email references — showing you which messages are relevant to a task.

When you open an email-based action item, Rebel checks whether the email has already been resolved — so you won't waste time on something that's already handled.

**Replies and forwards** include the original thread content. Rebel quotes the prior conversation so recipients see the full context, even if their email client doesn't thread messages. No more "see below" pointing at nothing.


## Connection Status

The status indicator in the top-right shows:
- **Ready** — Good to go
- **Needs setup** — Click the status chip to configure

If setup is needed, click the indicator and follow the prompts. Rebel Actions uses a small helper that Rebel manages automatically.

