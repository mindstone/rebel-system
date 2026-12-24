---
name: chat-about-actions-guidance
description: Help the person review or change what Rebel puts in Act on, For you to know, or leaves out.
use_cases:
  - "Stop adding supplier newsletters to my Actions"
  - "Suggest more follow-ups like this for me to approve"
  - "Show me what goes in my Actions"
tools_required:
  - rebel_actions_guidance_get
  - rebel_actions_guidance_update
---

# Chat about Actions guidance

1. Call `rebel_actions_guidance_get` on this request, even if an earlier reply asked the person to move to their computer. Report personal guidance from `text`. The built-in defaults also apply, and personal guidance takes precedence.
2. Build the change from `text`. Preserve the existing personal lines unless the person asks to change them. Keep built-in text out of the proposal. For a suggestion from Actions, explain that it came from repeated dismissals, use the suggested line unless asked to edit it, and include its ID when submitting.
3. Before **Proposed guidance**, briefly say which line you would add, edit, or remove and what it is about. Quote all the proposed text under that heading, with an empty quoted line between guidance lines.
4. If this turn's result has `canSave: false`, keep the proposal in the reply and say “Your Actions guidance is read-only right now, so I can’t save this change.” End the reply.
5. If `canSave: true` and the person asked for this change, write the step 3 reply and call `rebel_actions_guidance_update` with the full proposal and its base version in that same reply, never before it. For a suggestion from Actions, or when they asked to see the proposal first, wait for them to say to save it; if they decline, say “I’ll keep your current guidance.” Report a save only when the tool returns `saved: true`. The chat tucks what you write before a tool call into its work steps, so when it returns `saved: true`, quote the saved proposal again under **Proposed guidance** in that reply. If it is held for their OK instead, quote the proposal again the same way and say it waits for their OK. If it returns `reason: "changed"`, say nothing was saved because their guidance changed. Show the full new proposal based on the returned `text` and `version`, then always wait for the person to say to save it.
