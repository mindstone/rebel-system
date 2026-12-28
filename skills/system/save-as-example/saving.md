**For an attachment**, go straight to **Files the person attached** below.

**For a keyed result**, decode the `Result key:` JSON string unchanged.
If the person rules out the named or chosen skill, even in the request itself, ask now with the
single-select card for when no skill fits (§ 1), including `Make a new skill for this`.
Wait for their choice. If they already answered that card for this result, use their answer.

Only “This is good as it is”
means **Good** (recorded as good). Every other save/Teach request means **Teach** (recorded as taught),
even when the finished version looks good or the earlier draft is missing. Keep that mode throughout.
Keep questions plain. The person chooses the lessons. You handle the filing.

**Continuing after a card?** Only a Lessons/Save card asked after the latest request for this same
result key and skill counts. Ignore answers from earlier requests.

- Skipped or “Not yet” ends this request, even after “Continue”. Ask nothing, call nothing and say
  nothing was saved. If unanswered, wait without calling anything.
- Confirmed means Yes, Add or Replace, or chosen lessons alone for Teach with no existing examples.
  Reuse the chosen skill and exact destination. Go straight to § 7, including § 8 for team saves.
  Don't ask again unless the tool directs you to.

**For a new request**

1. Find the skill (§ 1). LS its personal skill folder (§ 7 table). **Read `learning.md` first if present.**
2. **Good only:** If a row matches both the result key and skill path, get the finished text (§ 2),
   LS the examples folder and Read the current examples. Match `source` by conversation and output path
   (the turn ID appears only in the key), and compare `## Final version` with the finished text.
   **On an exact match, stop here.** Reply `Already saved: [<title>](<example path>)`. Ask and save nothing.
   A replaced or removed example with no match needs ordinary confirmation. Repeat Teach proceeds as usual.
3. Prepare the versions and destination (§§ 2–5). For Good and Teach, LS the destination examples folder.
   Ask the § 6 card. Include saved candidate blocks and Replace options whenever examples exist. Wait for the answer.
4. Once confirmed, call `save_skill_example` once (§ 7). If it says the questions weren't asked or answered,
   ask the **full § 6 card in the same mode** (Good or Teach) for this result and skill. LS the examples
   folder and Read the saved candidates first. Ask Lessons and Save together with the same lesson options.
   Copy the mode's Save template exactly, including the saved comparisons, labels and (for Good) reminder.
   Retry once only after they choose a new example or one to replace (Yes for Good, Add or Replace for Teach).
   For Teach with no examples, ask only Lessons and retry once only after they choose lessons.
   Skip or “Not yet” ends the request.
   Never Write or Edit an example or `learning.md` yourself.

## 1. Find the skill

Only choose or offer a skill here for a result with a matching `Result key:`.
Use the skill they chose on the card for this result. Otherwise use the
`Skill: <skill name> (<skill path>)` line in that request if present unless they ruled it out.
Otherwise check the skill reads and @mentions that helped produce this result.
Use `inspect_prior_turns`, first for the index, then with `turn_id` for the relevant turns.
Look for `SKILL.md` reads or single-file skills at any depth under `skills/` (`skills/<name>.md` or `skills/<folders>/<name>.md`).
If several skills helped, ask which one with one AskUserQuestion single-select card listing their names.
If none fits, ask which skill this should teach with one single-select card listing only the closest skills
available in the Library and `Make a new skill for this`. If they named a skill you can't find, say you couldn't
find a skill by that name, not that there is none, in the question as well as its context. On that choice, draft the skill with write-skill
(an ordinary Write of its `SKILL.md` under `<Chief-of-Staff>/skills/`, under the usual approval)
and use it once that Write's result says it was written;
a refused Write saves nothing. Read the chosen skill before continuing.

After a new skill is written while a Role is acting here (its `<role>` block names it), offer once to add the skill to
that Role's skills. On yes, call `rebel_operator__manage` with `action: "list"` to find the Role's `operatorId`, then
`action: "update"` with that `operatorId` and `patch: { add_skill: "<the skill's Library-relative path>" }`. It adds
the path under `## Skills` and keeps the rest of the Role's file. Say it was added only when the result says so.

## 2. Find the finished version

For a file, Read it as it is now. For a draft, use the person's “Send … as written” message.
Check the sending result before calling it sent; a failed send can still provide a useful example.
If they edited elsewhere, offer: “You can upload the finished version if you changed it outside Rebel.”
Use the uploaded version when provided. Don't claim to have seen changes you cannot retrieve.

## 3. Find Rebel's version before their changes

For a draft, retrieve the agent's own draft view call with `get_tool_call`.
For a file, find the last successful agent Write or Edit of that path before the person's changes.
Use `get_tool_call` with its `turn_id` and `tool_use_id` to recover the inputs and output.
Use that last agent-authored version as the “first version”, so Rebel's own revisions aren't credited to the person.
A Write's `content` gives the full text. For Edits, reconstruct from the earlier Write and successful edits up to that point;
an edited fragment alone is not the whole document. Read any saved full-output pointer when needed.
If the first version cannot be recovered, say: “I can save your finished version and lessons, but I couldn't recover my earlier draft.”
Save final plus lessons only in that case; don't invent the missing text or changes.

## 4. Optionally show what changed

You may use the existing view tool to show one `diff` section with the full recovered texts when each is at most 12,000 characters:
`before` is the first version, `after` is the finished version,
`beforeLabel` is “First draft” and `afterLabel` is “Your version”.
If either version is longer, show labelled changed passages instead, keeping each `before` and `after` text
within 12,000 characters. Say that the comparison shows excerpts. The save in § 7 still keeps both complete versions.
Introduce it simply: “Here's what you changed.” Skip the comparison if the first version is missing.

## 5. Choose where to keep it

- **Their own private space or Chief of Staff:** use the skill's own examples folder.
- **A core skill in `rebel-system/`:** use their own version in Chief of Staff, never the bundled folder.
- **A shared Space's skill, whoever owns it:** ask with a single-select card:
  “Keep it in my own space (recommended)” or “Share with the team”, in its own card before § 6. Wait for the choice.
  Their own space uses a Chief-of-Staff version; team uses the Space skill's examples folder.
  Normal write handling decides whether the team write is saved directly or offered as a suggestion.

For a personal version, use the Chief-of-Staff space path given in context, keeping the same path after `skills/`.
Read an existing version and keep its instructions. If none exists, `save_skill_example` creates the personal version when it saves (§ 7);
never write it yourself.

A folder skill keeps examples in `<skill>/examples/` beside `SKILL.md`.
A single-file skill keeps its name. For `<space>/skills/<category>/<name>.md`, replace only
`.md` with `/examples`, keeping every folder and the skill name.
Never move or rename the single-file skill to make room for examples.
A personal version of a single-file skill is `<Chief-of-Staff>/skills/<category>/<name>/SKILL.md`; pass its `examples` folder.

## 6. Compare candidates in the save question

For **both Good and Teach**, LS the destination examples folder, including this conversation's earlier saves, and Read the candidates:
**Good** up to two, the oldest and the newest; **Teach** up to three, every example if there are three or fewer, else the oldest and two newest.
A question holds four options, so with three Teach candidates offer `Add as new` and the three Replace options, without Not yet
(the card's own Skip saves nothing). Its **title is its `description` word for word**; only a file without one uses its file name without `.md`.
The **Save question's `exactContent`** (omit it with no candidates) contains only the **saved candidate files'** title, date, saved lessons
and complete Final version. Copy these from each candidate file, not the new result.
Do not repeat or summarise the new result or put lesson placeholders there. Put the blocks on **Save**, not Lessons.
Repeat the block and Replace option per candidate; omit both with none. Keep the **single quotes**
around each title and keep **Not yet** except in the three-candidate Teach case above.
Copy the full Final version, even beyond 12,000 characters. Omit the First version. A canvas diff is optional.

Send **Lessons and Save together in one AskUserQuestion call**. Copy the headers and labels below verbatim.
Fill the candidate fields and two or three lesson options (`{label, description}`). Omit `sentence` and extra questions.
Never promise every future result will follow an example.

**Good**, even with no candidates. With no candidates, the Save `context` is only the reminder sentence
("Rebel uses saved examples…"): no `Saved` lines and never the new result.
```jsonc
{ "questions": [
  { "header": "Lessons", "question": "What made this result good?", "multiSelect": true,
    "options": <lesson options> },
  { "header": "Save", "question": "Save it as an example of excellence?", "multiSelect": false,
    "context": "Rebel uses saved examples to guide future work. Save one you'd be happy to receive again.",
    "exactContent": "Saved example: <candidate title> — <candidate date>\nSaved lessons: <all candidate's saved lessons>\n\nSaved final version:\n<candidate's complete saved Final version>",
    "options": [
      { "label": "Yes, save as a new example", "description": "Keeps the existing examples too" },
      { "label": "Yes, replace '<candidate title>'", "description": "Replaces its saved text and lessons" },
      { "label": "Not yet, I'll fix it first", "description": "Saves nothing" }
    ] }
] }
```

**Teach** — lessons from changes, or final text if the draft is missing. With no candidates,
omit the second question; otherwise copy:
```jsonc
{ "questions": [
  { "header": "Lessons", "question": "What should this skill remember?", "multiSelect": true,
    "options": <lesson options> },
  { "header": "Save", "question": "Add this as a new example, or replace one?", "multiSelect": false,
    "context": "These are saved examples for this skill. Replacing one removes its text and lessons.",
    "exactContent": "Saved example: <candidate title> — <candidate date>\nSaved lessons: <all candidate's saved lessons>\n\nSaved final version:\n<candidate's complete saved Final version>",
    "options": [
      { "label": "Add as new", "description": "Keeps the existing examples too" },
      { "label": "Replace '<candidate title>'", "description": "Replaces its saved text and lessons" },
      { "label": "Not yet, I'll fix it first", "description": "Saves nothing" }
    ] }
] }
```

Wait. Rebel saves only the lessons the person chooses, including their own words. Unanswered, skipped or “Not yet”
saves nothing.

## 7. Save with `save_skill_example`

After confirmation, call `save_skill_example` once. Pass no lessons. Rebel takes them from the answer.
- `result_key`: the decoded result key; `skill_path`: the skill path chosen in § 1 (workspace-relative,
  forward slashes), even when saving into a personal version.
- `examples_folder`: copy the selected examples folder from § 5 exactly, including the skill name.
- `description`: a one-line title, e.g. “A brief that leads with the decision and keeps background short.”
- `first_text`: Teach only, the complete first version from § 3. If unavailable, omit the field and save
  the finished version with the lessons. Never substitute the finished text or a placeholder.
- `final_text`: only for a sent draft, its finished text. A file is read from the file itself.
- `redactions`: team saves only (§ 8), the details to remove, exactly as written.

The tool checks the answer, writes the chosen example (new or the one named in the Replace choice) and
records the rating in the person's own `learning.md`.

Tell the person exactly what the result says, linking only what it says was saved or replaced. Waiting for
approval, sent as a suggestion, rating not recorded, or refused: say that plainly, never “saved”. If the result says
it created the person's own version of the skill, say so in one line. Never retry a refusal or write the files another way,
except one retry a refusal itself asks for, done as it says.

The personal `learning.md` (step 1) sits at:

| Skill | Personal learning file |
| --- | --- |
| Folder skill in Chief of Staff or another private Space | `<skill folder>/learning.md` |
| Flat skill at any depth in a private Space | `<space>/skills/<path after skills/, without .md>/learning.md` |
| Skill in the workspace-root `skills/` folder, folder or flat | `skills/<path after skills/, without SKILL.md or the flat .md suffix>/learning.md` |
| Bundled or team skill, folder or flat | `<Chief-of-Staff>/skills/<path after skills/, without SKILL.md or the flat .md suffix>/learning.md` |

A Space listed without `sharing` counts as private.

## Files the person attached

**New attachment, even after earlier saves or “Not yet”.** A file offered as an example is Good. “Keep this one”
is a request, never confirmation. Ask **both Lessons and Save** for the new file. Earlier cards cover only
their own files. Never look for or Read an attachment on disk. Its text comes from the person's message.
A workspace file they named or pointed to is handled the same way, with its text from your Read of it.

Use one AskUserQuestion card for the files attached together. Ask one Lessons question per file, then
one single Save question for all of them (two files make three questions), naming each file by its name and its skill (“Save <file name> as an example for <skill name>,
and <file name> for <skill name>?”). On every card here, name a skill by every word of its folder name, or a flat
skill's file name without `.md` (`meeting-follow-up-drafting` is “Meeting follow-up drafting”), never a shorter form
or a path. Find each file's skill from a list of every skill: Glob `**/SKILL.md` and
`*.md`, with `maxResults` 500, in `rebel-system/skills/` and each `skills/` folder the person has (the workspace's and
each Space's, such as `<Chief-of-Staff>/skills/`), asking for more if it says some were left out. Never search by a
pattern made from the file's name: a skill is named by its folder or file, rarely by words the file uses. If no skill fits a file, say so **in Save** and name the proposed
skill in plain words as shown below. Keep the Lessons question on that same card. If they named a skill you
can't find, say you couldn't find a skill by that name, not that there is none or that it isn't in their list, in the question as well as its context, and ask which of the closest it is.
If a skill already has examples, give that file its own card with § 6's saved candidates and Replace options.

Every card in this section goes without `sentence`. Repeat Lessons per file and adapt Save to the matches above.
```jsonc
{ "questions": [
  { "header": "Lessons", "question": "What made <file name> good?", "multiSelect": true, "options": <lesson options> },
  { "header": "Save", "question": "No skill fits <file name> yet. Draft a new <kind of work> skill and keep <file name> as its first example?", "multiSelect": false,
    "options": [
      { "label": "Yes, keep these", "description": "Saves each file with its lessons" },
      { "label": "Change a match", "description": "Pick another skill for a file" },
      { "label": "Not yet", "description": "Saves nothing" }
    ] }
] }
```
**Change a match for the same files.** Keep their chosen lessons. Ask which skill each file goes to
on one card, one question per file. Offer the skill first named for that file, the next closest ones you found
(the person's own first) and a new skill. Wait, then ask a fresh Save card, without `sentence`, with **one Save question per file**,
each naming just that file and its chosen skill. Use the same three options, Change a match included, unless the skill already
has examples, when § 6 gives the Good options including Replace and Not yet.

**Save only after Yes for that exact file and skill.** Skip or Not yet writes and saves nothing for that file.
For a new skill, only after Yes, draft it from the file and chosen lessons with write-skill, under the usual
approval. Wait for the Write of its `SKILL.md` to succeed. A refused Write saves nothing for that file.
Call `save_skill_example` once per confirmed file with its file name alone as `result_key` (for a workspace file,
its workspace path as your Read or Write gave it), the chosen skill
and its examples folder (§ 7). Omit `first_text`, `final_text` and lessons. Report which files were kept
only as the results say, and which were left out. Don't ask again, except the one retry a refusal asks for (§ 7).

## 8. Keep team examples suitable for sharing

For a team save, get the finished text yourself (§ 2), even on continuation. If you have only a file path,
Read that file now. From the finished text and any available first version, put every other person's name,
email address and phone number in `redactions` as separate strings exactly as written. Exclude the person's
own details. Don't ask them to list redactions. The tool replaces each one throughout the example,
including the finished file. Tell the person what was removed.
The next use should read its lessons and say “Written from your <date> example.” A little less explaining yourself next time.
