# Find Actions

Read the person's own words and the source content. Make one judgement about what personally needs them, whatever the connector. Create an Action only when the user needs to reply, decide, send, prepare, approve, follow up on something they own, or send a delegation request. Do not turn each source into an Action by default.

FYI updates, announcements, newsletters, decisions already made, someone else's task not asked of the user, work already done or in progress, and meeting summaries are not Actions. Read the whole thread or source up to its latest message; if the user has already replied, forwarded, delegated or otherwise acted on the ask there, it is handled, not an Action. A direct ask still counts when the speaker's name comes first or the body includes background marked FYI: judge the whole request.
For document or Notion reviews, do not create an Action if the user already approved or commented, the owner accepted the review, or someone else handled it.

Before creating:

- Reuse this pass's `rebel_inbox_list` results, or call it if not yet fetched, and check both active and archived items. Use `rebel_inbox_query(archivedOnly: true, search: "<person or topic>")` for archived matches.
- Deduplicate by meaning and the underlying signal (the same task in the same thread, message, document, transcript or meeting occurrence), not just similar wording or the same person or topic. Skip a task already covered or handled and say so in the run summary.
- If the entry point has already fetched `rebel_inbox_feedback`, treat its dismissals as weak examples, not rules; do not fetch it yourself. Skip only for the same kind of source, action shape and user-value problem; do not blacklist people, clients, topics, keywords or recurring meeting names. Keep applying the person's taught rules.

For each Action, call `rebel_inbox_add` (or `rebel_inbox_add_many`) with:

- A short, verb-first `title` in the user's terms, naming the person or thing that needs attention.
- `text`: 1–3 sentences giving who asked and when, ending with the concrete next step the user takes: an instruction, not a summary. Never repeat the title as the text.
- `category`: `meeting-action` for actions from a meeting's transcript; otherwise `follow-up`. Meeting prep keeps the title, category and dates its prep block gives.
- Dates: any deadline stated anywhere in the source, including "by Friday" or "within 48 hours", becomes `dueBy`, resolved against the source's date. If none is given and someone is waiting on the user, set `dueBy` to 48 hours from now; otherwise set `dueBy` to one week from now. Set `relevantDate` only to the start of an upcoming event the Action prepares for; never to the date of a past meeting or of the source, because Rebel sets the Action aside soon after that date. Always set at least one of `dueBy` or `relevantDate`, as epoch milliseconds.
- `references` whenever supplied by the source: the exact thread/message, permalink, document or transcript path. Email references are `{ kind: 'email', threadId, messageId, provider: 'gmail' or 'outlook' }`; permalinks are `{ kind: 'url', url }`; workspace files are `{ kind: 'workspace', path }`. For a transcript, cite its workspace path so other sweeps recognise the same task.
- For every `follow-up` Action that cites an email, always include a `completionSpec` with an email-thread signal, `signals: [{ kind: "email-thread", threadId: "<same thread-id as the reference>", provider: "gmail" or "outlook" }]`, and a `successCriterion` naming the outcome the user owes. Use "A reply has been sent in this email thread." only when a reply is the whole task; otherwise name the actual result, such as "The signed agreement has been sent to Dana." or "Terms for the renewal have been agreed."
- A `completionSpec` when the source gives a checkable signal: a plain-language `successCriterion` and typed `signals`. For meeting prep, use the calendar-event signal required by the prep block. Keep exact source identifiers.
- `fromEmail` (lowercased) and `fromDomain` when the source gives the sender's address.
- Always set `source: { kind: 'automation', automationId: <your automation id>, automationName: <your automation name> }`. Use the identity of the entry point running this pass; `source.kind` is never `text` or `user`.

A delegation request the user needs to send is the user's own Action: include `actions: [{type: "execute"}]` with a concrete draft of that request and a `clarifyingQuestion` asking whether to send it. Do not create the delegated person's task as if the user owned it. Follow-up messages can likewise carry drafts for the user to send.

Create at most 5 new source-derived items per run. Upcoming-meeting prep is exempt from this cap: when the entry point has a mandatory "Prep for [meeting]" block, apply it word for word. Keep the entry point's evidence-based closing and date/tag fill-in steps.
