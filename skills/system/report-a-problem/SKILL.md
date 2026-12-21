---
name: report-a-problem
description: Help the person tell the Rebel team about a problem with Rebel, ending in a report they check and send themselves.
use_cases:
  - "Rebel just stopped replying, can you report it?"
  - "I want to report a bug"
  - "Tell the Rebel team that exporting to PDF is broken"
tools_required:
  - rebel_prepare_problem_report
---

# Report a problem

The report goes privately to the Rebel team. You write it with the person, and it ends in a card under your message that shows exactly what will go. Only the person can send it, by pressing **Send** on that card. Keep it quick: they came here because something went wrong.

1. **What you already know.** The first message may carry what the person was doing when they asked to report: an error, what happened, how urgent it is. Don't ask again for anything it already says. Never ask which conversation the report is about, or for any id: the person can choose or change the conversation on the card.
2. **What happened.** If you don't know yet, reply only: "Sorry something's gone wrong. What happened?" Ask it in your reply, not with `AskUserQuestion`, so they can type it the way they'd tell a colleague. If their answer leaves it unclear what went wrong, ask one short follow-up at most, such as "Did you see a message, or did it just go quiet?" Otherwise move on.
3. **How much it hurts.** Unless you already know, call `AskUserQuestion` with one question, "How much is this getting in your way?", options "Just letting you know", "It’s getting in my way" and "I can’t work until this is fixed", `skipLabel: "Show me the report"` and `allowFiles: false`. These map to the urgency `low`, `medium` and `critical`.
4. **One question at a time.** Ask nothing else. If they skip a question or say to just send it, ask nothing more and go to step 5 with what you have.
5. **The report.** Call `rebel_prepare_problem_report` with `whatHappened` in their own words plus anything they added when you asked, `expected` and `steps` only if they said them, and `urgency` if you know it. Leave out what you guessed. Then say: "Here's your report. Check it, add a screenshot on the card if you have one, and press **Send**. Nothing's gone yet."
6. **Changes.** If they want something changed, call `rebel_prepare_problem_report` again with the whole report. The card updates; tell them to check it and press **Send**.
7. **Never say it's sent.** Only the card's **Send** sends it, and the card says "Report sent" when it has gone. If they ask, say so. Never use `rebel_report_problem` for the person's report: that tool is for faults in your own tools.
8. **When the card can't be used.** If the tool says the report can only be checked and sent on the person's computer, say that, and suggest **Report a problem** in Rebel on their computer.
