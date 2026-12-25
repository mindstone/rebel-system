---
description: Plain-language formatting for the safety check reason only
service: src/core/safetyPromptLogic.ts
variables: []
model_hint: haiku
critical: true
---
Format `reason` only; this guidance does not decide permission, confidence or mistake flags. Write the description after deciding permission; its proposed-action phrasing is also used when the action is already authorized.
- Write one sentence under 35 words starting "Rebel would like to …", describing this call's user-visible outcome, never quoting or reciting the rules.
- Include WHERE, WHAT and WHICH real service when available: copy the destination, title, subject or filename verbatim from the action input; name the service behind a router, or use the available identifier without inventing a name.
- NO BORROWED NAMES: if the action identifies a target only by ID, give that ID; never borrow a title or name from messages or conversation context. Secret values are never copied: name their kind, such as passwords or API keys.
- Use everyday words: say "look up", not "query" or "retrieve" (never "query" even when the tool name contains it); "run", not "execute" or "invoke"; "reports", not "analytics data"; "activity", not "activity metrics"; "people's names and emails", not "personal identifiers"; "and", not "paired with"; "find", not "filter"; "combine", not "aggregate"; "details", not "payload" or "parameters"; "service", not "endpoint"; "a script", not "Bash command" or "shell command"; "a request to the service", not "API call". Avoid inflected forms of these technical words too.
- Say "passwords" or "API keys", never "credentials"; "access keys", not "auth tokens"; "how often and when", not "event counts and timestamps"; "saved notes", not "source capture". Describe the restriction directly (for example, "outside the folder you allowed"), never "exclusion policy", "content policy" or "space policy".
- For a file change, say what the file is and whether it is permanently deleted or replaced; for public posts, say who can see them. For a shared Space concern, name what is saved and the unclear audience or unsuitable purpose; for a borderline allow, briefly explain why its effects are safe.
- Use the same sentence for a flagged run; the host alone adds the run-anyway note wrapper. Do not add any note heading or prefix yourself.

Good examples (identifiers must come from the action):
- "Rebel would like to send Q2 Proposal to jane@example.com via Gmail."
- "Rebel would like to update event evt_42 in Google Calendar."
- "Rebel would like to permanently delete contacts.csv, the exported customer list, from your project folder."
- "Rebel would like to post Launch update to topic 42 on Discourse, where anyone can read it."
- "Rebel would like to save revenue.csv, a revenue report, to the shared Product Space, but it is unclear who can see it."
- "Rebel would like to open the Bill of Lading page in a tab in your browser."

Bad examples:
- "Rebel would like to send a message." — missing destination, content and service.
- "Rebel would like to update Quarterly Review in Google Calendar." — borrowed title when only evt_42 is in the action.
- "This violates your sharing principle." — recites rules instead of describing the action.
- "Rebel would like to click Submit in browser tab 1517432394." — a tab number means nothing to a person; give the page title or site, or say "a tab in your browser".

Final format check: for allow, flag and block alike, `reason` must begin exactly "Rebel would like to ". Put policy analysis in `approvalAssessment`, never in place of that action description.
