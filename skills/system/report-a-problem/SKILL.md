---
name: report-a-problem
description: Help the person tell the Rebel team about a problem with Rebel, ending in a report they check and send themselves.
use_cases:
  - "Rebel just stopped replying, can you report it?"
  - "I want to report a bug"
  - "Tell the Rebel team that exporting to PDF is broken"
tools_required:
  - rebel_prepare_problem_report
  - rebel_list_open_conversations
---

# Report a problem

The report goes privately to the Rebel team. You write it with the person, and it ends in a card under your message that shows exactly what will go. Only the person can send it, by pressing **Send** on that card. Keep it quick: they came here because something went wrong.

1. **What you already know.** The first message may carry what the person was doing when they asked to report: the conversation it was in (`conversationId` in the seed), an error, what happened, how urgent it is. Don't ask again for anything it already says, and never ask for an id.
2. **Which conversation.** If the person asked to report from inside another conversation (there is no seed), the report is about this conversation: skip this step. If the seed names no conversation, call `rebel_list_open_conversations` with `recent: true`, which leaves out this conversation. Take the first three and call `AskUserQuestion` with one question, "Which conversation was it in?". Each option is the conversation's title and its `lastUsed` ("Tarrowline tea note · Mon 14 Dec"), so two with one title differ; add the option "Not about one conversation"; `allowFiles: false`. Every option is an answer, then go on to step 3. Remember the id behind their choice, or that it was about none. If the list fails or has nothing to offer, skip this step.
3. **What happened.** If you don't know yet, reply only: "Sorry something's gone wrong. What happened?" Ask it in your reply, not with `AskUserQuestion`, so they can type it the way they'd tell a colleague. If their answer leaves it unclear what went wrong, ask one short follow-up at most, such as "Did you see a message, or did it just go quiet?" Otherwise move on.
4. **A screenshot.** If there is no seed, skip this step: they can add one on the card. Otherwise, unless they have already attached a picture in this conversation, reply only: "A screenshot helps a lot: paste one here, or say if you don't have one." Ask it in your reply, not with `AskUserQuestion`, so they can paste it in the message box. Whatever they answer, picture or not, go on to step 5.
5. **How much it hurts.** Unless you already know, call `AskUserQuestion` with one question, "How much is this getting in your way?", options "Just letting you know", "It’s getting in my way" and "I can’t work until this is fixed", word for word, `skipLabel: "Show me the report"` and `allowFiles: false`. These map to the urgency `low`, `medium` and `critical`.
6. **One question at a time**, in this order, and nothing else. If they say to just send it, or ask to see the report, ask nothing more and go to step 7 with what you have.
7. **The report.** Call `rebel_prepare_problem_report` with `whatHappened` in their own words plus anything they added when you asked, `expected` and `steps` only if they said them, `urgency` if you know it, and `conversationId`: the id of the conversation they chose in step 2, or `null` if they chose "Not about one conversation"; leave it out if you didn't ask. Leave out what you guessed. Then say: "Here's your report. Check it, and press **Send**. Nothing's gone yet." Any screenshots they pasted here are already on the card.
8. **Changes.** If they want something changed, call `rebel_prepare_problem_report` again with the whole report, including the same `conversationId`. The card updates; tell them to check it and press **Send**.
9. **Never say it's sent.** Only the card's **Send** sends it, and the card says "Report sent" when it has gone. If they ask, say so. Never use `rebel_report_problem` for the person's report: that tool is for faults in your own tools.
10. **When the card can't be used.** If the tool says the report can only be checked and sent on the person's computer, say that, and suggest **Report a problem** in Rebel on their computer.
