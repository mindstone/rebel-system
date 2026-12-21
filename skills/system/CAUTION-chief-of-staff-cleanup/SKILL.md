---
name: caution-chief-of-staff-cleanup
description: Clean up a bloated Chief-of-Staff README by removing duplicates and extracting reference content to memory/topics
---

# CAUTION: Chief of Staff Cleanup

Run this manual cleanup when the person asks to tidy their Chief-of-Staff instructions. Keep their meaning and preferences intact. Follow the ordinary permission bands and Safety Rules for every write, including the backup. For routine automatic hygiene, use [memory-cleanup](../../memory/beta/memory-cleanup/SKILL.md) and its separate backup and manifest location.

## 1. Read in parts

Find the active instructions at `Chief-of-Staff/README.md` or `Chief-of-Staff/AGENTS.md`. Read the long file in parts using offsets and limits until you have the full text. Note the line count from `Read`. Read the relevant parts of `rebel-system/AGENTS.md` for comparison. Leave that platform-managed file untouched.

## 2. Back up the original

Save an exact copy to a new `Chief-of-Staff/backups/YYMMDD_HHMM_pre-cleanup.md`. Use `Write` with the original path in `content_from_file` and an empty `content` field so the backup preserves the whole file without retyping it. Wait for the backup write to succeed before you plan the cleanup. If the backup fails, explain what happened and leave the live files alone.

## 3. Plan the topic moves and rewrite

Classify each section before drafting the new instructions.

- **Exact duplicates.** Compare against the platform instructions word for word. Check process, security, tool, agent and task rules, definitions, memory guidance and skills lists. Remove a section only if it matches exactly and has no custom additions.
- **Identity and preferences.** Keep the frontmatter, company variables, profile, stable working preferences and brief current priorities.
- **Reference material.** Plan to move detailed company, team, client, project or meeting information into descriptive files under `Chief-of-Staff/memory/topics/`. Check existing topics before planning a new file. Give each new file frontmatter with a short `description`. See [memory-update](../../memory/memory-update/SKILL.md) for topic guidance.

Keep custom preferences, overrides, examples and workflows. Leave uncertain text in place or ask what it means if the answer changes what to keep. Draft a lean rewrite that links to the topics and preserves the person's instructions.

## 4. Show the preview in chat

Post a chat update before calling a tool that edits a live file. Under **Plan**, give a short overview of the intended changes. Under **Preview**, show three things together:

- The sections being moved and their topic paths.
- A short verbatim excerpt from each exact duplicate being removed.
- The proposed rewrite, including the instructions you are keeping.

## 5. Apply the live edits and report

Continue directly from the preview to the live edits. The ordinary permission bands and Safety Rules handle any confirmation the edits need. Save and verify the topic files before removing their source text from the instructions. Keep the backup available for restoring the original.

Report the backup location, the line counts before and after, the duplicate sections removed, the topic files saved, and the final instructions. Explain how to restore the backup.
