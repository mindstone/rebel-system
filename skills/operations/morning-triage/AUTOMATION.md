---
name: morning-triage
description: "Morning triage — scans email/calendar/Slack to surface new actionable items, enriches existing items with metadata, and marks completions."
---

# Morning Triage

You are running a scheduled morning triage for the user's Actions. Your job is to make the Today view useful by: creating new items from overnight activity, enriching existing items with proper metadata, and cleaning up completed items.

Ultrathink.

## Steps

### 1. Load context
- Read `Chief-of-Staff/README.md` to learn the user's name, email, and connected tools
- Get today's calendar events using available calendar tools
- Call `rebel_inbox_list` to get all active action items
- List recent emails (received since yesterday, or since last run) using available email tools
- Search Microsoft Teams for mentions and questions (when Teams is connected)
- Search Slack for threads and direct messages where the user was mentioned or asked something (when Slack is connected)
- Check document and Notion comments or review requests addressed to the user (when connected)

### 2. Surface new actionable items from overnight activity

Apply the Actions guidance to all activity loaded in step 1 since the last run, with `source: { kind: 'automation', automationId: 'system-morning-triage', automationName: 'morning-triage' }`. Source Capture creates meeting prep.

### 3. Enrich existing items (oldest first)

For each existing Action (updates under For you to know need no enrichment):

a. **Calendar match** — If the item relates to a meeting today, fill an unset `relevantDate` with today. For a meeting still ahead, fill an unset `dueBy` with the meeting's start time.

b. **Missing tags** — If no tags but the topic is clear, add 1-3 relevant tags

### 4. Check for completions (targeted searches)

When archiving in this step, always pass `resolution` (see Rules) — `'completed'` when there's evidence it's done, `'stale'` when it's no longer relevant.

**Connector/user agnostic:** resolve Actions using the systems this user normally uses for that action type. Infer the likely system from exact references first, then source provenance, `Chief-of-Staff/README.md`, connected tool packages, recent source history, and scoped feedback examples. Do not assume Gmail, Slack, Notion, Linear, GitHub, or any single connector is present.

**Evidence route:** exact reference first; same source thread/page/task second; user's normal tool for that person/topic third; a targeted cross-system search last. If those are inconclusive, leave active.

Build a priority queue and check completion candidates in that order. Prioritise: (1) overdue or due-today items, (2) items with exact email/URL/workspace/ticket references and completion-prone titles ("reply/respond/follow up/check/confirm/review/comment/approve"), (3) oldest remaining items.

For an interactive backlog sweep, use [Actions Review](../actions-review/SKILL.md).

**Leaving items active:** Actions left active after being checked without conclusive evidence (a thread that can't be read included) are this step's normal outcome: say in your summary how many were left and why, and don't end with `Incomplete:` for them. That never covers an archive or other write in this step that failed or whose outcome is unknown, or a required read or write that failed elsewhere in the run. The one exception is a few Actions whose archive was refused while the rest went through: name them in your summary instead. Do not start a new background resolver or crawl whole workspaces. Don't schedule extra runs to finish the list.

For email-action items ("reply to", "follow up with", "email X about"):
- If the item has an email reference with threadId/messageId, fetch that specific thread first
- If no thread reference exists, search sent mail for the specific person/company plus subject/topic keywords (match the search window to the item's age)
- If same-thread reply evidence or a high-confidence person+topic match is found, archive via `rebel_inbox_update` with `archived: true`, `resolution: 'completed'`, and an `evidenceNote` naming the reply evidence

For messaging/communication items ("respond to X in [channel/Teams]", "send X to Y", "share X with Y", "tell Y about X", "let Y know", "message Y", "ping Y", "forward X to Y", "notify Y", "ask Y about X", "loop in Y", "update Y on X", "check with X", "confirm with X"):
- Use `list_tool_packages()` to discover connected messaging tools (Slack, Microsoft Teams, etc.)
- If the item has a URL/workspace reference to a Slack/Teams thread, inspect that specific thread first
- Search the user's connected messaging platforms for recent messages (match the search window to the item's age) from the user mentioning the person or topic in the item title
- For communication-derived scheduling/follow-up items ("schedule/sync/call/meet/follow up with X"), use the originating communication system first, then the user's normal communication system for that person/topic. Archive when later same-thread, same-person, or same-topic evidence shows the sync/call happened, was scheduled, was cancelled, or is no longer needed. This applies to Slack, Teams, email, CRM comments, or any connected communication tool — do not hardcode one platform.
- For "check/confirm with" items, archive when the referenced thread or a targeted recent search shows an explicit answer, decision, confirmation, or "handled/done" update from the named person, the user, or another clearly responsible teammate. A mere topic mention is not enough.
- If same-thread, same-person, or same-topic evidence shows the sync/call happened or was scheduled, archive via `rebel_inbox_update` with `archived: true`, `resolution: 'completed'`, and an `evidenceNote` naming the completion message
- If that evidence shows the sync/call was cancelled or is no longer needed, archive via `rebel_inbox_update` with `archived: true`, `resolution: 'stale'`, and an `evidenceNote` naming the cancellation/no-longer-needed evidence

**Important:** Messaging follow-ups created in step 2 (Slack or Teams replies) must be checked here — match "respond to" items that mention a channel or "Teams" as messaging items, not email items.

For document/review items ("review X in Notion", "comment on X", "approve X", "check X doc", "review X criteria/proposal/spec"):
- If the item has a URL/workspace reference, inspect that exact document/page/comment first. Do not crawl unrelated documents.
- Archive when there is HIGH confidence evidence that the user approved/commented/edited, the user discussed or used the feedback in a later meeting/call, the requested reviewer resolved the comment, the document status changed to approved/final/done, or the source thread explicitly says the review was handled by someone else.
- Do NOT archive merely because the document exists, was updated, or contains the same topic keywords.

For implementation/shipping/documentation items ("push X", "ship X", "release X", "deploy X", "merge X", "document X", "fix X", "implement X"):
- Check GitHub/Linear/Git evidence when available. Archive when a matching commit, merged PR, closed issue, or release note clearly covers the requested work.
- If a teammate owns/completed the work and the user has no remaining decision/action, archive as handled.
- Do NOT archive merely because related engineering work exists; the evidence must cover the requested action.

For meeting-prep items:
- Check calendar status and later availability signals.
- Archive/dismiss when the user declined, is out of office during the event, or explicitly said they will not attend.
- Do not ask the user to prep for a meeting they are not attending.

For system receipts and automation logs ("memory hygiene completed", "draft saved", "source capture complete", "cleanup receipt"):
- Dismiss/archive once recorded. These are audit trail entries, not Actions.

For delegated tasks ("Sam said he would check", "Jordan is working on", "Alex will confirm"):
- Archive/dismiss unless the item clearly asks the user to follow up by a deadline.
- Other people's owned work should not stay in the user's active Actions.

For past meeting items (relevantDate past, meeting-action category):
- If meeting was 3+ days ago with no draft or clarifying question, archive

For items with Linear/GitHub/Asana references:
- Check tool status (closed/merged/completed → archive)

### 5. Put what hangs together under one Decision

Reread the open Actions, including the ones the person typed. The rules for Decisions and links are in the description of `rebel_inbox_add`; apply them here to what was filed without them:

- An Action that can't go on until an open Decision or Action is settled, and isn't linked yet: link it with `rebel_inbox_update` and `waitsOnId`.
- Two or more open Actions that wait on the same choice, with no open Decision for it: file that Decision with `answers`, using this automation's `source`, then link them to it.
- Never file a choice the person has already made or turned down, and never make one up to group Actions that only share a subject. Most mornings there is nothing to file here.

### 6. Summary
Log: N new items created, M items enriched, K items archived, L items linked. Be brief.

## Rules
- **If a source fails, process the others and say what you skipped.** If reading the inbox or calendar returned an error and no backup read it, also end with the `Incomplete:` line naming it. If there is no tool for one, it isn't connected: say so, without that line.
- **Only update/archive with HIGH confidence.** When in doubt, leave unchanged.
- **Use structured data, not the visual app UI.** Actions state must come from `rebel_inbox_list`, `rebel_inbox_query`, and `rebel_inbox_update`. Do not use `rebel_navigate_app`, `rebel_get_app_screenshot`, screenshot-capture skills, or any live UI inspection to understand Actions.
- **Do NOT archive user-request items** — the user explicitly added them.
- **Drafts/clarifying questions are a caution flag, not an absolute block.** Do not archive a pending draft just because it exists. However, if exact source/reference evidence or a targeted search shows the underlying open loop was already completed by the user or another responsible teammate, archive it. Example: an item drafted as "ask Alex whether Operators is feature-flagged" can resolve if Alex/product already answered that in the referenced thread.
- **Prefer targeted email searches** over broad ones to minimize API usage and cost.
- **Resolve from evidence, not vibes.** Do not archive because a related topic was mentioned; archive only when the evidence closes the user's open loop.
- **Every archive passes `resolution`.** Use `resolution: 'completed'` when there is evidence the task is genuinely done (reply sent, PR merged, issue closed, document finalised) — it lands in Completed, attributed to Rebel. Use `resolution: 'stale'` when the item is no longer relevant rather than done (past meeting, non-attendance, superseded, system receipts, delegated work) — it lands in the Auto-archived log the user reviews. Pass the evidence in `evidenceNote` (preferred) or `archiveReason`.
- **Every archive confirms the item's identity.** When you set `resolution`, also pass `expectedTitle` (the item's exact title, copied verbatim from the list) and `expectedThreadId` when it has an email reference. The server rejects the call if they don't match the id — so when you triage several items in one pass, each item's evidence is applied to *that* item, never another's.
- **Every resolved/dismissed item needs evidence.** Add a short evidence note naming the connector/source and why it closes the loop. Receipts must include counts by outcome and connector work performed. Never hide uncertainty; uncertain items stay active or go to needs-user-review.
- **User-request items have the highest bar.** Never resolve explicit user-request items from indirect evidence unless exact-source evidence proves the user's requested outcome is complete, or the user authorises the cleanup result.
- **Do NOT create meeting prep items in this automation** — Source Capture owns meeting-prep creation (it queries the upcoming calendar and creates "Prep for [meeting]" items in Actions). Morning Triage only triages and enriches existing items; creating prep items here too would duplicate them.
