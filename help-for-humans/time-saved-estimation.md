---
description: "How Rebel estimates the time it saves you, including impact ratings, weekly tracking, and what the numbers mean"
---

# Time Saved

After a reply that took some work, or an automation run that produced something, Rebel quietly estimates how long the same work would have taken you to do manually. Not how long *Rebel* took -- how long *you* would have spent gathering context, drafting, researching, and iterating.

These estimates are deliberately conservative. Rebel would rather undersell than overclaim.


## Where You'll See It

- **After conversations** -- A qualifying estimate appears in Rebel's reply header (e.g., "Est. 15 min saved"). If you make the conversation Private later, the estimate stays with the reply and your totals leave it out.
- **After automation runs** -- Open the run and choose **Open conversation** to see a qualifying estimate in the conversation.
- **Today** -- Click the estimated saved-time figure to open **Your Progress → Time Saved**. It supports **This Week** and **All Time**, with day filtering in the weekly view.

The totals in the desktop app cover work done on that computer; work done in your Rebel cloud isn't added to them.


## How It Works

To make the estimate, which it only does outside Private mode, Rebel makes a separate request to an AI model. For a conversation, it sends what you asked, Rebel's whole answer, how many times it used tools, and short excerpts from earlier requests and results in that conversation with the minutes already counted. For an automation, it sends the task, the whole result, and short excerpts from that automation's earlier counted runs that day. If the earlier work is long, Rebel leaves out the oldest parts. It can be the same model you chat with. For this request, the model acts as a skeptical productivity consultant, estimating manual effort based on:

- What you asked for and what was actually delivered
- The type of work (research, writing, analysis, coordination, etc.)
- Whether the output was complete and useful
- Realistic human pace, including the time you'd spend gathering context and iterating
- Each finished piece of a batch, with shared setup counted once

Reworking the same thing earns credit only for what is new, and time you visibly spent reviewing or correcting is taken off.

The estimate represents the **value of the final output**, not how busy Rebel was. Ten tool calls to find one fact still counts as "finding one fact."


## Impact Ratings

Not all saved time is equal. A quick email to a key client matters more than reorganizing your bookmarks. Rebel rates each task's organizational impact:

| Rating | What It Means | Visual Treatment |
|--------|--------------|------------------|
| **Critical** | Strategic, high-stakes, or unlocks others' work | Highlighted in orange with ⚡ |
| **High** | Important deliverable with real consequence | Highlighted in orange with ⚡ |
| **Medium** | Standard work task (the baseline -- most tasks land here) | Normal display |
| **Low** | Nice-to-have, no particular deadline | Slightly muted |
| **Trivial** | Work with no real benefit | Not shown |

Impact is independent of time. A two-minute task can be critical (e.g., a time-sensitive reply to a key stakeholder). A two-hour task can be trivial (e.g., reorganizing notes nobody reads).

These ratings also adjust the time-saved numbers: high-impact work gets a modest boost, low-impact work gets scaled down. The idea is that your weekly total reflects not just hours saved, but hours saved *on work that mattered*.


## What Gets Estimated (and What Doesn't)

**Estimated:**
- Conversations where Rebel produced a useful deliverable
- Automation runs where Rebel found or changed something useful, including usable work from a run that ended early
- Conversation replies that took more than 30 seconds

Rebel can still ask an AI model to estimate a run that reports no changes. If the estimate is zero, it adds no time to your total.

**Not estimated:**
- Conversations in [Private mode](privacy-mode.md). Switch it on and the conversation's hours come out of your totals. Switch it off and they count again. Rebel may also estimate earlier replies for the first time, including replies from when Private mode was on.
- Very short conversation replies (under 30 seconds). Automation runs do not have this minimum.
- Conversations about configuring Rebel itself (setting up integrations, adjusting preferences)
- Attempts that left nothing you can use
- Estimates under 5 minutes are tracked but not displayed -- "you saved 2 minutes" isn't worth mentioning

**AI-only overhead** is excluded: if you spent time teaching Rebel your preferences or troubleshooting a connection, that's time you wouldn't have spent without AI, so it doesn't count as "saved."


## Milestones

As your cumulative time saved grows, Rebel will occasionally note when you cross a milestone (your first hour, your first day, etc.). These appear once and can be dismissed.


## Turning It Off

Go to **Settings → Account & Preferences → Appearance** and uncheck **"Estimate time saved after conversations."** The same switch also stops estimates for automation runs.

When disabled, no estimation calls are made after conversations or automation runs, so no new estimates are added. Your existing estimates are kept. The weekly figure still starts fresh each week, and making a conversation Private still takes its time out. Turn it back on and new estimates start again.


## If your company uses results reporting

When your company has enabled results reporting, **Settings → Privacy & Safety → Privacy & Data** shows **What Rebel sends to Mindstone, and who sees it**. This is separate from your own time-saved display. Read [Your company's report, tips and success stories](rebel://library/rebel-system%2Fhelp-for-humans%2Fwhat-data-can-leave-rebel.md#your-companys-time-saved-report-tips-and-success-stories--only-if-your-company-asked-for-them) for what goes, who sees it, and how to keep a story private.

## Good to Know

- Estimates are conservative by design. The model is instructed to return zero when uncertain rather than guess high.
- Impact ratings are based on the general nature of the task (e.g., "client-facing email" vs. "casual research"), not on your personal goals or priorities. Rebel doesn't currently factor in your Spark profile or Space context when rating impact.
- There's no way to correct individual estimates. If one seems off, it won't meaningfully affect your totals -- the averages smooth things out.
- The dashboard shows reasoning for each estimate, so you can see *why* Rebel thought something saved time.


## See Also

- [Settings and Configuration](library://rebel-system/help-for-humans/settings-and-configuration.md) -- Where to toggle time-saved tracking
- [Homepage](library://rebel-system/help-for-humans/homepage.md) -- Your personal profile and goals (not yet connected to impact ratings)
- [Rebel Interface](library://rebel-system/help-for-humans/Rebel-interface.md) -- Overview of the header, sidebar, and other UI elements
