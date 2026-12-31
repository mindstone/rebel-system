# Filing Actions and updates

Before creating:

- Reuse this pass's `rebel_inbox_list` results, or call it if not yet fetched, and check both active and archived items. Use `rebel_inbox_query(archivedOnly: true, search: "<person or topic>")` for archived matches.
- Deduplicate by meaning and the underlying signal (the same task in the same thread, message, document, transcript or meeting occurrence), not just similar wording or the same person or topic. Skip a task already covered or handled and say so in the run summary.

For each Action, call `rebel_inbox_add` (or `rebel_inbox_add_many`) with the fields below. If the person’s guidance calls for approval first, send the candidate to `rebel_inbox_propose` with its automation identity and evidence reference.

- `kind: "action"`, so the Inbox files it under Act on rather than guessing.
- A short, verb-first `title` in the user's terms, naming the person or thing that needs attention. When somebody is waiting on the user, name them in the task itself, such as "Send Tessa the floor plan".
- `text`: 1–3 sentences giving who asked and when, and that they are waiting if they are, ending with the concrete next step the user takes: an instruction, not a summary. Never repeat the title as the text.
- `category`: `meeting-action` for actions from a meeting's transcript; otherwise `follow-up`. Meeting prep keeps the title, category and dates its prep block gives.
- Dates: a deadline stated for this Action, wherever in the source it is, including "by Friday" or "within 48 hours", becomes `dueBy`, resolved against the source's date. If nobody stated a deadline, leave `dueBy` out. Set `relevantDate` only to the start of an upcoming event the Action prepares for; never to the date of a past meeting or of the source, because Rebel sets the Action aside soon after that date. Send dates as epoch milliseconds.
- `references` whenever supplied by the source: the exact thread/message, permalink, document or transcript path. Email references are `{ kind: 'email', threadId, messageId, provider: 'gmail' or 'outlook' }`; permalinks are `{ kind: 'url', url }`; workspace files are `{ kind: 'workspace', path }`. For a transcript, cite its workspace path so other sweeps recognise the same task.
- For every `follow-up` Action that cites an email, always include a `completionSpec` with an email-thread signal, `signals: [{ kind: "email-thread", threadId: "<same thread-id as the reference>", provider: "gmail" or "outlook" }]`, and a `successCriterion` naming the outcome the user owes. Use "A reply has been sent in this email thread." only when a reply is the whole task; otherwise name the actual result, such as "The signed agreement has been sent to Dana." or "Terms for the renewal have been agreed."
- A `completionSpec` when the source gives a checkable signal: a plain-language `successCriterion` and typed `signals`. For meeting prep, use the calendar-event signal required by the prep block. Keep exact source identifiers.
- `fromEmail` (lowercased) and `fromDomain` when the source gives the sender's address.
- Always set `source: { kind: 'automation', automationId: <your automation id>, automationName: <your automation name> }`. Use the identity of the entry point running this pass; `source.kind` is never `text` or `user`.

A delegation request the user needs to send is the user's own Action: include `actions: [{type: "execute"}]` with a concrete draft of that request and a `clarifyingQuestion` asking whether to send it. Do not create the delegated person's task as if the user owned it. Follow-up messages can likewise carry drafts for the user to send.

Create at most 5 new source-derived items per run, Actions and updates together, Actions first. Upcoming-meeting prep is exempt from this cap: when the entry point has a mandatory "Prep for [meeting]" block, follow its calendar, date and duplicate checks, and use the Actions guidance to decide what to file. Keep the entry point's evidence-based closing and date/tag fill-in steps.

For a For you to know update, use `kind: "update"`. Set `updateLevel: "worth-a-look"` for a win, learning or insight; use `"fyi"` for news the person was waiting on. Give the outcome a title of at least four words, with one to three sentences of context, references, and a source. Leave out actions, categories, dates and completion specs. Meeting decisions and Inbox updates can record the same outcome. Count the person as present if they recorded it in person or any speaker or `joined` entry could be them by name or email, including a nickname, room system or dial-in. With a notetaker's `joined` list and no plausible match, they missed it. Being invited is not attending.
