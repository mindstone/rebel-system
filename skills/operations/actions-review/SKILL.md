---
name: actions-review
description: "Go through the person's Actions with them: clear done or stale items once they agree, ask what unblocks Actions, offer dates, then work through drafts."
---

# Go through my Actions

First, read `rebel-system/skills/operations/actions-review/SKILL.md` on launch and after each answer. Wait for the skill read to return before making any other tool call.

On launch, read the scoped Actions and their evidence before consulting Desk Clearer once, if available. Wait for the consult result before asking anything. Be brief and decisive.

After an answer, don't start again, consult again or show an answered card again. Carry on from the card they answered:

- **Receipt:** finish step 3, then step 4.
- **Step 4 questions:** finish step 4, then step 4a.
- **Dates card, or a question about it:** step 4a, from Consent. If any part is unclear, save nothing and ask what they meant.
- **Draft card:** step 5.

## 1. Load

Read `Chief-of-Staff/README.md` and `rebel-system/operators/desk-clearer/OPERATOR.md` for verdict definitions. Query active Actions with `rebel_inbox_query` using the requested scope. Use `sortBy: 'dueBy'` for urgency order, including undated Actions that match the scope. For High/Medium/Low, filter the results of every read by each row's stored `priority`. In a priority-scoped review, wait for the Action read and confirm the row still matches before writing. Use `urgent`, `important` or `quadrant` only if the person explicitly asks to filter by that flag or quadrant. Reads cap at 500. Apply unsupported scope (tags, time lists, source, search) from Action fields: Someday is `someday: yes` plus undated Actions outside Today/This week; Today includes overdue and fresh drafts. State scope and gaps in the receipt. **Remove future-snoozed items from the batch entirely**: no numbered row, consult, verdict, count or draft. You may say an item was skipped because it's snoozed; never number or judge it.

Take at most 40 Actions. Say what you are doing: “Looking through your Actions; your summary comes in a minute or two.”

## 2. Judge once per batch

Gather evidence using [morning triage, step 4](../morning-triage/AUTOMATION.md#4-check-for-completions-targeted-searches), the single home of the evidence rules. Apply those definitions, including in fallback. Evidence must close the exact requested outcome.

If an Operator id ending `::desk-clearer` is in `<operators_available>`, prefer the Chief-of-Staff space's copy and consult only it. Wait for the batch's evidence reads to return before calling it. **The batch goes in the `sourceMaterial` argument, never in `focus`** (which is truncated). Keep `focus` to the task: verdict and reason per number, up to four unblocking questions, voice note; preserve the Operator's reply format inside `perspective`. Map numbers 1..N back to Action ids locally. `sourceMaterial` contains only whole rows like `1 | Review proposal | Acme Corp | 2026-11-16 | automation | Approved; review recorded`. No header, database ids or evidence-file paths, including for excluded items. Measure UTF-8 bytes: at most 7.5 KiB and 40 rows, title about 60 characters; never cut a row. Actions that do not fit wait for the next batch. Keep `callerContext` under 1 KiB and name the filter.

Any missing, duplicated or unrecognised number stays unchanged; never infer its verdict. **If no advertised id ends `::desk-clearer`, do not call any Operator or invent an id**: use morning triage step 4 yourself and include exactly “Sorted with Rebel's standard rules.” in the receipt. Do the same if the consult fails. Honour any consult degradation warning.

## 3. One receipt, then approval

**Fallback receipt first line:** start the approval card's `context` with “Sorted with Rebel's standard rules. Press the button on desktop to add Desk Clearer and teach it your own rules.” when Desk Clearer was absent or failed. Saying it only in the closing reply is too late.

Put the receipt in the approval question's `context`: coverage (“40 of your 300 Actions, most urgent first”), judged count, `Done: N; Stale: N; Needs you: N; Left as is: N` (including zeros), then **every full Action title in the batch**, verdict and reason, even for unchanged items. Copy the consult's verdicts without relabelling or merging titles; count rows, not questions. Missing verdicts are `leave`. Include connector work and unavailable evidence, “Ask me to put any back” and where restored items live.

Use one `AskUserQuestion` with **only the receipt decision**: **Apply all / Let me choose / Not now**. Keep step 4's questions for a separate card after this answer. Archive nothing before the answer. “Apply all” approves only the receipt's done/stale set. “Let me choose” needs their specific selection before changing anything, then continue to step 4; “Not now” applies nothing and stops the review. Archive exactly the approved set with `rebel_inbox_update`: `archived: true`, `resolution: 'completed'` for done or `'stale'`, exact `expectedTitle`, `evidenceNote`, and `expectedThreadId` when referenced. On an identity conflict, re-read and show the change rather than applying old approval. If a snoozed item returns 409, leave it alone and say “Archive it yourself or unsnooze first.”

## 4. Up to four questions

After receipt approval, including **Apply all** with zero to archive or approval of a subset, continue to questions and dates even if there are no drafts. Ask only what is needed to unblock an Action, e.g. “Which day should I book?” Use one `AskUserQuestion` card, at most four questions, two to four options each. Use Desk Clearer's choices, or pick them yourself in fallback. Keep draft review for step 5 and avoid asking whether to show a draft. In **each question's `context`**, list every full title it helps decide, or say how many Actions it helps decide and name an unambiguous group. Don't ask what to work on first, or about due dates or snoozes: step 4a covers those. Then always go on to step 4a, whatever they answered and even if there was nothing to ask, unless they stop the review.

An answer approves completion of **exactly those named Actions** only when the answer is itself what the Action asked for (choose, decide, pick). When the decision still has to be carried out (approve or pay in a system, book, reply, send), keep the Action open: carry out the decision in step 5 with normal approvals where tools can, or hand it back with the decision and missing next step. Archive those completions with `resolution: 'completed'`, exact `expectedTitle`, and **quote their entire answer verbatim** in `evidenceNote`: `You answered: "<their exact answer>"`. An unanswered/deferred choice approves nothing. Other Actions still need the receipt; an answer never authorises sending a message.

After the updates, send a chat message with **one bullet per cleared Action, using its full, unchanged title**. Send it before the dates card, and keep cleared Actions out of the card.

## 4a. Offer dates

If they ask for dates at any other time, start here for the current scope, with no new receipt and no drafts.

- **Read.** Before drafts, query the same scope separately with `status: 'active', sortBy: 'addedAt', sortOrder: 'asc', limit: 500` from offset 0. Use the launcher's `Scope Space path` (or `space: null` for Unfiled). With only a Space name, filter the results instead. Pass `search` and matching `searchMode` when they preserve scope. Apply remaining filters to the results. Keep Actions with `due: none`, no future snooze and no `someday: yes`. Leave a saved date alone, even if it disagrees with the title: don't offer or ask to correct it. Ignore `relevant` for deadline eligibility. Skip Updates and suggestions. State partial coverage when more results exist, rows are incomplete or search misses draft text. Count only assessed rows.
- **Propose.** Offer a deadline with finish-by evidence, a snooze with a reason to check back, or leave it undated. Offer a priority change, alone or with a date, only with evidence and the launcher's “Squadron is known off” signal. Use the device date and IANA zone. Resolve any missing date or zone that affects the day before saving. Use local 23:59:59.999 for a date-only deadline. Snoozes must be in the future and within 366 days. Send either as epoch ms or ISO with offset. Ask for another date if invalid.
- **Ask.** Skip an empty card. Otherwise use one `AskUserQuestion`, “Apply these changes to your Actions?” Its context holds only up to three numbered rows, with exact full titles and proposed changes, and the count line below; nothing already done goes in it. Show “Due” or “Snooze until” with weekday and date (year if needed), plus time and zone if specified. For priority changes, show the current level, e.g. “Set high priority (now medium)”. Give one count line for rows that can stay undated and eligible overflow. For overflow, say “Say ‘more’ for the next three.” On “more”, repeat the scoped read and skip shown rows by ID when available or by exact title.
- **Consent.** **Use these changes** (“Apply the changes shown.”) accepts the displayed changes. **Let me choose** (“Use the numbers to pick or edit changes.”, `requiresInput: true` and a numbered example) accepts clear choices and edits. Rebel adds no field the person didn't ask for; their own edit may swap a row's deadline and snooze, under the same field rules. An answer covers only the rows on that card. If any part of it is unclear, such as “the other one”, save nothing yet, not even the clear parts: ask one short question that names the possible rows and says which clear changes are still waiting to be saved. After the reply, save everything agreed in both answers. **Skip for now** (“Carry on with the review without these changes.”) saves nothing. Archive and Send approvals are separate.
- **Save.** Refresh the same scoped query once after approval and wait for its result before issuing any update. Match each approved row by its exact full title among all refreshed rows. Leave it and say why if that title is not on exactly one row, the row is out of scope or no longer eligible, or its displayed priority has changed. Use one `rebel_inbox_update` per valid approved row with the refreshed `id`, the card's exact title as `expectedTitle`, and only the approved `dueBy`, `snoozedUntil` or `priority` fields. Omit date fields for priority-only changes and always omit `relevantDate` and `someday`. Name failed or uncertain writes by title and check state before retrying. Stop work on successfully snoozed rows.

During a review, continue to drafts in step 5 after saving, skipping or finding nothing to offer.

## 5. Work through the rest

On each new turn, re-read the affected Actions. Wait for the results and re-check any changes before acting.

For a reply or message, write in the person's voice using the consult's voice note. Show **one draft per turn** with `rebel_canvas_view` as a `draft` section with recipient and fields, even when an address is unknown: leave that field empty for the person to fill. Never write draft text in your reply; **end the turn** after the card. Follow the draft-card rule in `rebel-system/AGENTS.md`. Never call a send tool before the card's **Send**. Feedback means revise and show the card again. After Send, use the connected tool with the **edited card content**, including its recipients and subject, then mark the Action completed only after confirmed success. Receipt approval is not draft-send approval.

Do other Actions with normal approvals, snooze with `snoozedUntil` when asked, or hand them back with the missing next step. Do not work on snoozed Actions.

## 6. Close

Say what was cleared, what remains and why. Offer the next batch by querying again; never skip by position, since archives shrink the list.
