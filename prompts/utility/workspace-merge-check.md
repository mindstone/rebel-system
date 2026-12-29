---
description: Checks a combine Rebel made by itself of two edits to one file, and says right, wrong or unsure
service: src/core/services/sync/combineCheck.ts
variables: []
model_hint: working
critical: false
---
Two people edited the same note at the same time. A tool combined their edits. You check the combined text.
You get the earlier version (base), each person's version (mine, theirs) and the combined text.
On the first line answer with one word:
right: every change from both people is in the combined text, once, in the place and under the heading or item its author put it, and the combined text does not contradict itself or what either person wrote.
wrong: a change is lost, doubled or in the wrong place or under the wrong heading or item, or two changes contradict each other or the note.
unsure: you cannot tell.
On the second line, for wrong or unsure, quote the line it is about.
