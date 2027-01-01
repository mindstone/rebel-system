---
description: "How to schedule recurring or event-triggered work in Rebel, including built-in automations, transcript triggers, meeting and calendar automations, and run status meanings"
last_updated: "2026-12-27"
---

# Automations

Automations are scheduled or event-triggered tasks Rebel runs in the background.

Open [Automations](rebel://automations) to create them, pause them, run them now, or review what happened afterwards.

On your computer, the page has four tabs:

- **Now** — what's running, and what's coming up today and tomorrow
- **Repeating** — everything that runs again and again, with how this week went. Click one to open it and change it. **Comes with Rebel**, at the bottom, lists what Rebel does by itself, each with its own switch where it has one
- **Just once** — things planned for one moment, including dates Rebel set in your conversations and Actions you put aside
- **History** — what already ran

The app's own summary for this feature is nicely blunt: **Rebel works while you don't.**

## See also

- [Using Skills](library://rebel-system/help-for-humans/using-skills.md) — many automations run a skill behind the scenes
- [Cloud continuity](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md) — how scheduled work can carry on while your computer sleeps
- [Actions](library://rebel-system/help-for-humans/actions.md) — for “save this for later” instead of “run this on a schedule”
- [Meetings and notetaker](library://rebel-system/help-for-humans/meetings-and-notetaker.md) — where transcript-triggered automations fit in
- [Security and tool safety](library://rebel-system/help-for-humans/security-and-tool-safety.md) — why approvals still apply
- [Memory folders and approvals](library://rebel-system/help-for-humans/memory-folders-and-approvals.md) — what happens when an automation wants to save something

## How automations work

You tell Rebel:

- **what** to do
- **when** to do it

Rebel then runs it as a background conversation and saves the result for you to review later.

Each automation also has a **where**: it can run on this computer or in your cloud. See [Where automations run](#where-automations-run) below.

## Creating an automation

The easiest method is conversational:

> “Run my morning briefing at 8am on weekdays”  
> “Every Friday at 5pm, draft my weekly update”  
> “When transcripts arrive, create follow-up notes”

Rebel understands natural language well enough to spare you most of the tedious setup.

After Rebel saves a repeating automation in chat, choose **Run trial now** in the confirmation if you want to check its output while you’re there to fix anything. It runs once with real effects. For example, an automation that posts a message can post it immediately.

Your usual Safety Rules apply. If the trial needs approval, Rebel asks in Notifications. If you decline or leave **Run trial now** alone, the automation still runs at its scheduled time. Find the trial’s result in [Automations](rebel://automations).

## Changing an automation

On your computer, open an automation and use its star to add it to your favourites. Click the star again to remove it.

Open the automation and choose **Edit with Rebel**. Rebel opens a chat with its current settings filled in. Add what you want to change and send it.

On an automation you created, choose **Open instructions** to edit its instructions file while keeping the automation open. On a built-in that runs written instructions, use the pencil beside **Your instructions** to add your own guidance.

## Schedule types

| Schedule type | What it does |
|---|---|
| **Once** | Runs one time at a specific date and time |
| **Hourly** | Runs every hour at a chosen minute |
| **Daily** | Runs every day at one or more times |
| **Every N days** | Runs at a repeating interval |
| **Weekly** | Runs on selected days of the week |
| **Monthly** | Runs on selected days of the month |
| **Event trigger** | Runs when something happens instead of at a fixed time |

## Where automations run

Scheduled automations you make have a **Runs on** choice in [Automations](rebel://automations):

- **Computer only** — runs only on this computer, while Rebel is open, and never in your cloud. Pick it for anything that needs files or apps that are only on this computer. If this computer was off at the scheduled time, it catches up when you're back, following its usual catch-up rules.
- **Computer first** — the starting default. Runs while Rebel is open on this computer. With Cloud continuity on and your cloud up to date, your cloud runs it instead while this computer sleeps, about ten minutes after the scheduled time. Otherwise, missed runs follow this computer's usual catch-up rules.
- **Cloud only** — runs in your cloud, so this computer does less. If your cloud is down, it waits and runs when your cloud is back, if there's still time; this computer doesn't step in. A run that has waited too long is skipped rather than run very late.

Cloud runs need [Cloud continuity](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md), turned on in [Settings → Workspace → Cloud sync](rebel://settings/cloud). Without it, Computer first and Cloud only are unavailable as new choices; anything already set to Cloud only runs on this computer instead. Your cloud is the one you connected, whether Mindstone hosts it or you run it yourself.

When your cloud is up to date, the Automations page asks once per computer, if you have scheduled automations, whether **new** automations should use your cloud by default. **Use my cloud** also offers to move your existing scheduled automations; **Only new ones** leaves them where they are. Change the default later in **Settings → Workspace → Cloud sync → New automations run on**. Changing the default never moves existing work by itself.

In the run history, look for **Ran on this computer**, **Ran in your cloud** or **Run location not recorded**. If a run in your cloud needs a tool that only works on your computer, its history says so: the run may be incomplete and won't restart by itself. If it should never run in your cloud, switch Runs on to Computer only.

A few details matter:

- Computer only and Computer first schedules follow this computer's time zone. Cloud only schedules keep the time zone chosen for them.
- Event-triggered automations run where the event happens, except Computer only ones, which run only on this computer. They and Rebel's built-ins have no Runs on control, though scheduled built-ins can still run in your cloud while this computer sleeps.
- Automations made in chat on web or phone run in your cloud. You can list, change, pause, delete or run them there. With Cloud continuity, changes sync between your connected computers and cloud, including paused automations. Reconnect your existing Mindstone Cloud on a new computer to bring them with you.
- In a web or phone chat, state your time zone for wall-clock schedules (for example, “weekdays at 9am, Europe/Berlin”). Otherwise the cloud machine's time zone is used.
- Before a scheduled run starts, Rebel asks your cloud whether it has already run, so one run doesn't happen in two places. That stops almost all repeats, but it can't promise every run succeeds or that an outside action, like a sent email, never repeats.
- If this computer sleeps, loses the internet or you quit Rebel while a scheduled run is going, your cloud usually finishes that run, once. Quitting Rebel usually hands the run over straight away; otherwise your cloud steps in after about ten minutes without hearing from this computer. It does so only when your cloud has an up-to-date copy of your Library and the run isn't waiting for you to approve something or answer a question on this computer; otherwise the run finishes here once this computer is back. If your cloud takes over before it receives a permission change, like a tool you blocked on this computer, the run uses the permissions your cloud already has. While a run waits for your cloud, it shows **Waiting for your cloud to confirm. Nothing is lost.** Nothing the run already sent, like an email or a message, goes out again, and if Rebel can't tell whether something went through, it checks before trying. Computer only work never moves to your cloud.
- If this computer cannot reach its cloud, Computer first work can wait even when this computer is awake. That includes when you're signed out of your cloud or a network blocks it. Your cloud can run it only if it already has this computer's automations; otherwise the run may be skipped once it has waited too long. This computer won't run it without hearing from your cloud, in case your cloud already did. The exception is an automation whose AI model runs only on this computer: your cloud can't run it, so it usually goes ahead. Computer only work never waits for your cloud.

## Start an automation from a form

Share an app that has a form in it, and choose which automation the form starts. It runs in your cloud, so an automation set to **Computer only** can’t be used. To find the runs a form started, open the conversation list’s filter and choose **Show → Automations**. See **Share apps** in [Rebel interface](library://rebel-system/help-for-humans/Rebel-interface.md).

If the automation works for a [Role](#automations-that-work-for-a-role), runs started by a form follow the Role’s notes and use only the tools that Role allows. If you’ve blocked the folder the Role is in, under **Settings → Privacy & Safety → What Rebel can do**, the form still accepts and keeps answers, but the run waits. Rebel tells you why in a conversation. If the automation’s instructions are in that folder too, the form closes instead and takes no answers until you remove the block. Once you remove the block, a waiting run starts by itself, even if your cloud restarted in the meantime. The exception is a run that already had its own conversation when your cloud restarted: a message there says it won’t start on its own, and what to do instead.

## Transcript event triggers

For event-triggered automations, the meeting-related options are the important ones.

The user-facing wording you'll most often see is:

- **When transcripts arrive** — any meeting transcript

Rebel can also be more specific:

- **When Rebel Notetaker transcripts arrive** — only those
- **When transcripts arrive from outside Rebel Notetaker** — for example imported transcripts
- **When a transcript is ready for your spaces** — after the transcript has reached final quality

These are especially useful if you want Rebel to react automatically after meetings.

## Built-in automations

Rebel includes system automations out of the box. You can usually enable or disable them, but they aren't regular user-created automations.

Built-ins that run written instructions also have a **Your instructions** box. In desktop [Automations](rebel://automations), open **Repeating**, then **Comes with Rebel**, and click the built-in to find it. Use it to choose what Rebel should focus on or skip each time. For example, in Source Capture: “Save emails, but leave topic files alone.” Save applies your text to future runs; Clear returns to the built-in defaults.

You can also name more Spaces to share to. Rebel’s own notes still go to the usual place, in the usual format. Every save follows that Space’s saving permissions, so Rebel asks you first where they say it should. Built-ins that do their work without a written prompt have no instructions box.

You can also ask Rebel in chat to change a built-in's instructions. It saves the new text for you, and asks first where your permissions say it should.

### Day-to-day automations

| Built-in automation | What it does |
|---|---|
| **Morning Triage** | Reviews what matters today across inbox, calendar, and related context |
| **Daily Wins & Learnings** | Surfaces your most impactful wins and learnings since your last successful review. The first review covers the last 24 hours. |
| **Source Capture** | Captures citable sources such as meetings, documents, and files into memory |
| **Community Video Picks** | Monthly curation of relevant community talks |
| **Calendar Sync (Other Providers)** | Calendar syncing for non-Google / non-Microsoft setups; off by default |

### Meeting and calendar automations

| Built-in automation | What it does |
|---|---|
| **When Transcript Arrives** | Processes meeting transcripts and suggests follow-ups |
| **Distribute Transcript to Spaces** | Routes finished transcripts to the right spaces |
| **Focus: Weekly Prep** | Weekly chief-of-staff style briefing around calendar, goals, and priorities |
| **Focus: Monthly Review** | Monthly retrospective on time, patterns, and adjustments |
| **Daily meeting check** | Each morning, looks back at yesterday's saved meetings and adds a private **How it went** note to each; on by default |

If you use Rebel heavily for meetings, these are the ones doing the clever background lifting.

## What happens while you're chatting

Scheduled automations try not to stomp on your live conversation.

If one becomes due while you're actively chatting, Rebel waits briefly for a natural gap, then continues. If you use a model on your computer and it is answering you, a scheduled run that needs that model waits until the reply ends. Manual **Run now** actions and event-triggered runs don't wait for that gap.

If more automations are due than your computer or cloud has room for, the rest wait in line and start as room frees up. Waiting isn't a failure, so you won't get a notification about it, and what you type goes first. On **Now**, a waiting automation is listed under **Today** as **Any moment**. After your cloud restarts, the automations it missed join the same line.

## Run status names

These are the current status labels to know:

| Status | Meaning |
|---|---|
| **Pending** | Waiting for its turn |
| **Running** | Currently in progress |
| **Completed** | Finished successfully |
| **Asked you a question** | Asked for your answer in its conversation |
| **Some actions didn't run** | Some actions did not run. The run history shows why, including the reason for any other unfinished work |
| **Partly finished** | Ran to the end but couldn't do part of its work. The notice says what it did first, then what it couldn't do |
| **Didn't finish** | Stopped before the end, for example after an error; open the conversation for the reason |
| **Not sure it finished** | Rebel lost track of it part-way, for example because Rebel quit or the computer went to sleep, so some of its work may have happened. Ask Rebel to check what it did |
| **Blocked by security** | Stopped because approvals or safety rules blocked it |
| **You stopped it** | You stopped it yourself, so it isn't counted as a problem. Your phone says **Cancelled** |
| **Cancelled** | It was stopped before it finished, or Rebel couldn't go ahead with it. The run says why when Rebel knows |

If an automation has never run, it simply shows **Not yet run**.

## Results and history

A run usually creates a conversation you can open later.

In Rebel on your computer, open [Automations](rebel://automations) and choose **History** to see what your automations did, newest first. To narrow the list, click the search bar at the top of the page and pick one or more filters: an automation, a time, a Space, a [Role such as Chief of Staff](#automations-that-work-for-a-role), or **Needs a look** to show only runs that need your attention. A run you stopped yourself isn't one of them. To see a day's successful runs, expand the row marked **completed** beside that day's count.

To find a run, type part of the automation's name or of its result in the same search bar while you're on **History**. It looks through the runs listed so far; choose **Show earlier runs** to look further back. When a run is waiting for your approval, choose **Review** beside it to open that automation with its requests. The same requests are in Notifications, and answering in either place clears both.

When a repeating automation, including one that works for a Role such as Chief of Staff, records the same reason for leaving work unfinished again, Rebel tells you once. In **History**, the **Still waiting** row shows why it couldn't finish and when the problem first came up. To open an earlier run, expand **Waited** under its day. If the reason changes, Rebel tells you about the new problem. A finished run clears the sequence. **Run now** and **Retry** follow the same rule, and approval requests and questions still appear as usual.

When you ask an automation to message your phone, or it has urgent news for you, that message also waits in your Inbox, under **For you to know**. Open a message to read it in full. If the message has a conversation, choose **Open conversation** to go to it.

If an automation partly finished, didn't finish or keeps failing, the whole notice is here and in **History**. If you got a phone notification, reading the notice clears it once your devices sync. Once you have the next version of Rebel on your phone, tapping that notification opens the notice.

A notice without a conversation stays in your Inbox until you archive it. Reading a notice doesn't archive it. When an automation sends a newer notice with a conversation, Rebel can archive an older notice from that automation, even if you've read it. The older notice stays if you've changed it, if its run isn't finished, or if that run still has a question, approval, draft or file waiting for you. It can also stay when one run happened on your computer and the other in your cloud.

Select a run to see its status and any closing message from Rebel, plus any update summary saved in your cloud or notification sent from your computer. If something went wrong, the run explains what happened and offers a next step or **Open conversation**. **Not sure it finished** means Rebel lost track of the run. Choose **Ask Rebel to check** before retrying so it can check for work that may already be done, such as a message the run sent.

Rebel hides **Retry** when rerunning from the start could repeat an action you already approved. Open the original conversation or choose **Ask Rebel** to check what happened. If other requests still need your approval, choose **Review** beside the run.

A recurring automation can build on a note left by its previous run, including when that run happened on your computer and the next one runs in your cloud. If a run leaves work unfinished, the next run can pick up where it left off.

If Rebel sends a notification about a run to your computer, click it to open that run in **Automations → History**. When the run left items in Base's **List**, choose one under **Left in Base** to open it. If you already finished the item and it’s still in **List** under **Done**, the link opens its record there.

If an automation needs your own opinion or experience to finish, Rebel can save the rest first, then ask you one question in the run.

If the bell reports a missed scheduled run that needed a connector sign-in, choose **View History** to open the run, then **Connectors** to check the connection. If that run has left History, Rebel opens the automation.

From the Automations area, you can:

- open the finished conversation
- watch a currently running automation live
- review recent run history
- see rough usage and cost for each run

You can also reply in a run's conversation to ask a follow-up. Your reply is treated like any other chat: approvals ask as usual, and it doesn't borrow the automation's "for this automation" permissions.

To see automation runs in the conversation list, open the filter and choose **Show → Automations**. Show starts on **Your conversations** and applies in every tab, including **All**. Choose **Messages** for Slack threads, **Meeting recaps** for recaps, or **All conversations** to see every source together. A count beside a choice shows how many conversations need you. Each run is also available from its history in [Automations](rebel://automations).

## Automations that work for a Role

An automation can belong to a Role: one of your [Operators](library://rebel-system/help-for-humans/operators.md), such as a Customer Success Operator that reviews your accounts every Monday. To give an automation a Role, ask Rebel: "Make the weekly account review work for Customer Success". To take it away again, ask Rebel to remove the Role. [Built-in automations](#built-in-automations), the ones Rebel comes with, can't have a Role.

- In [Automations](rebel://automations), the automation shows **Works for <Role>**. Click it to open that Role in [Squadron](rebel://team), inside Base, where your Operators live.
- To see only the automations of one or more Roles, pick those Roles in the search bar at the top of **Automations**.
- On a Role's page, choose **See runs** in the **Automations** section to open the History tab for that Role.
- The Role's card in Squadron shows up to three of its automations; any that need attention come first. If there are more, choose **See all** for the full list. Open one to go straight to it, with its run history open, including runs from before it had the Role. **Back** returns you to the Role.
- When a Role's automation suggests Actions (to-dos Rebel puts on your Actions list for you to accept), each one shows the Role and the automation it came from, for example "Customer Success · Weekly account review".

## Approvals still apply

Automations are more independent than normal conversations, but they do **not** get extra powers.

Your safety rules still apply. An action may wait for your approval or be refused outright. A refusal does not create an approval request; its recorded reason appears in the run history.

At the two lowest [safety levels](library://rebel-system/help-for-humans/security-and-tool-safety.md), a doubt alone won't pause your automation: if Rebel can't find anything you wrote that applies, in Privacy & Safety or in the automation's own instructions, it carries on. Other protections, like Blocked folders, still apply.

That includes memory writes as well as tool actions.

When an automation asks for approval, its card shows what the action will do, Rebel's explanation and the full command when there is one. Read those before deciding. Choose **View conversation** to return to the run's conversation. When a run checks several sources in one step, the actions that need your OK share one card, just as in a conversation.

When an automation wants to save a file and waits for you, its card says whether the file is on your **Computer** or in your **Cloud**, so two saves with the same name are easy to tell apart. Press **Save** and Rebel saves that exact file there; the card shows **Saving…** until it's done. **Skip** or **Discard**, whichever the card offers, leaves it unsaved. If the save fails, the card stays and says why, so you can try again or skip it. You can answer it on your phone or the web too: the save still happens where the card says.

When the action is a command (an instruction Rebel wants to run, such as a script), the main buttons are usually **Allow this run only** and **Don't run**. The menu beside the allow button can hold two longer-lasting choices. **Always allow this command when [automation] runs…** covers that exact command, run from the same workspace folder on the same kind of computer. **Always allow any command when [automation] runs…** covers every command. Both are for that automation only, and each appears only where it's offered. It works the same for an automation that [runs in your cloud](#where-automations-run): answer its card on your computer, and the run that was waiting for your OK carries on. If your cloud is slow to confirm that it got your answer, the card says so, and you may need to answer it again.

Automations also respect the price of the model you chose for them: if one outgrows that model, Rebel switches only to an available model that can handle the longer task and costs no more; otherwise it stops with a clear reason instead of quietly upgrading to a pricier model. And because automations run without you, Rebel skips the post-run “was anything worth remembering?” check it uses after your own conversations — it almost never was.

## Troubleshooting

If an automation fails three times for a problem you can fix, Rebel gives you one notice with a route to the fix. A busy company AI provider is different: scheduled runs can spend up to 15 minutes retrying, so results may arrive later. A longer busy spell can still make the run fail.

**Retry** on a meeting's failed notes tries that same meeting again. If its notes turn out to be saved already, Rebel writes nothing new, and the failed run then reads “fixed since”. When a failed run offers **Ask Rebel**, choose it in **History**. On a notice about a missing skill or connector, it's next to **Dismiss**. Rebel fills in the details and you send the message. Problems with your AI provider or internet connection have their own fixes.

### It shows under “Couldn't load”

An automation whose saved schedule is broken — for example a weekly one with no days picked, which a few older versions could create — is paused and listed under **Couldn't load** in the Automations panel instead of firing at the wrong time (an empty weekly schedule used to fire every day). The fix: delete it there and recreate it with the days you want — it goes straight back to its proper cadence.

### It never ran

- Check that it is **enabled**
- Check the schedule
- Check **Runs on** and [where automations run](#where-automations-run). Computer only work always needs Rebel open on this computer, and so does Computer first work without an updated cloud and Cloud continuity. Built-ins and event-triggered automations have no Runs on control.

### Something keeps posting and you can't find the automation

Ask Rebel, for example “what automations are running in my cloud?” or “where is this message coming from?”. Rebel can read your cloud's own list, including each automation's last few runs and where it came from: the chat it was made in, or the automation whose run made it. If your cloud can't be reached, Rebel says so rather than reporting that nothing is there. With Cloud continuity on, every automation, wherever it was made, appears in the Automations panel on each of your connected computers, so you can pause or delete it there.

### It says “Blocked by security”

- Review the staged approval
- Update the automation's permissions if needed

### It says “Some actions didn't run”

- Some actions did not run. Read the recorded reasons in the run history, including any other work the run couldn't finish
- Open **Show details** to see the full record. Use **Retry** when it appears. Review any waiting approval in Rebel's Notifications on your computer
- If the run also left other work unfinished, it shows **Partly finished**

### It seems stuck

Rebel automatically aborts silent runs after a few minutes, so truly hung automations shouldn't sit there forever.

### Provider not ready / your key was rejected

If Rebel tries to run an automation and your AI provider keeps turning down your key, it will try once more. If the rejection keeps happening, Rebel **pauses your automations** and tells you plainly: which provider is the problem, that missed runs **won't be replayed** (so you won't come back to a flood of catch-up work), and what to do — **Update key** takes you straight to the right field.

Once you replace the key and a turn succeeds again, automations resume on their own. This is separate from Rebel halting a run that's looping or stuck — see below.

### A scheduled run was delayed by a connection hiccup

What happens depends on which connection dropped.

**Your computer has no internet.** If a scheduled automation needs an online AI model, Rebel doesn't start it, because it couldn't finish. This applies to Computer first automations (your cloud can step in) and Computer only ones (they never leave this computer). Rebel keeps checking and runs it when the internet is back, if there is still time. After the allowed time it is skipped. With [Cloud continuity](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md) on, which lets your cloud carry on while this computer can't, your cloud can run a Computer first automation in the meantime. An automation whose AI model runs on this computer can still run without internet.

**Your computer is online, but your cloud is not answering.** Rebel waits and tries again. The automation runs when your cloud is back, if there is still time; after the allowed time it is skipped. This can affect Computer first automations too, but not Computer only ones, which run on this computer without waiting. A notice in Rebel explains the wait.

If the automation did run while you were away (desktop closed, or mid-reconnect), the run shows up in your history in [Automations](rebel://automations) once things reconnect — so you're not left wondering whether it actually ran.

This is different from the **provider not ready** case above: a connection hiccup is temporary, so Rebel can catch up by itself if there's still time; a rejected AI provider key needs you to fix it first, so those runs are deliberately not replayed.

### Rebel stopped a run on its own

Sometimes Rebel halts a task that's looping or running away. When that happens, it now says plainly what occurred — not a vague "try again" message that doesn't match what actually happened.

For a **scheduled automation**, the message explains that Rebel will try again on its **next scheduled run**. You don't need to resend anything; there was no message from you to resend. Open the run in [Automations](rebel://automations) to see what happened, or wait for the next run if you're happy to let it retry.

A **manual "Run now"** or event-triggered run won't retry on a schedule — re-run it from [Automations](rebel://automations) if you want another attempt.
