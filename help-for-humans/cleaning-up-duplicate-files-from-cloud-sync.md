---
description: "Why duplicate files and folders like 'note (1).md' or 'Project (1)/' pile up when you run Rebel on two computers via a shared cloud drive, what Rebel now does about it (including whole-folder conflict copies), and how to tidy an existing mess safely."
last_updated: "2026-11-30"
---

# Cleaning up duplicate files from cloud sync

If you've opened a folder and found a small army of near-identical files —
`roadmap.md`, `roadmap (1).md`, `roadmap (1) (1).md`, and so on — this guide explains
what happened, what Rebel now does about it, and how to tidy up safely.

## What you're seeing

Lots of copies of the same file, usually with ` (1)`, ` (2)`, or `(conflicted copy …)`
in the name. In bad cases a single folder can fill with hundreds or thousands of them.
Your real files are still there — they're just buried in duplicates, which clutters your
folders, makes Rebel slower to find the right thing, and quietly runs up cost.

## Why it happens (it's your cloud drive, amplified)

When the **same file** is edited on **two computers** that share **one cloud drive**
(Google Drive, Dropbox, OneDrive), the drive can't always tell which version wins — so it
keeps both by making a copy: `roadmap (1).md` next to `roadmap.md`. That's the cloud
drive's own behaviour, not Rebel's.

The trouble was that an **older version of Rebel then copied those duplicates around** as
it synced between your machines, so one stray `(1)` could multiply into a whole pile. That
amplification is what turned a handful of copies into thousands.

## What Rebel now does about it

- **It stops fighting your cloud drive.** For workspaces in Google Drive, Dropbox, iCloud,
  OneDrive or Box, Rebel gives your cloud app time to deliver edits first. If an edit made on
  your phone, on the web or by Rebel in your cloud still needs to reach your laptop, Rebel
  applies it automatically when the laptop's copy is unchanged, without creating `(1)` copies.
- **It no longer multiplies them.** As before, Rebel also recognises any conflict copies that do
  exist and refuses to pass them around between your machines, so an old stray copy can't breed
  more. This covers whole **folders** too (like `Project (1)/`), not just individual files.
- **It shows existing duplicate files where they live, and lets you settle them.** When a file and its copy genuinely differ, the pair appears next to the file itself rather than in Settings. Open it and Rebel shows the two versions side by side; keep either one, keep both, or ask Rebel to propose a merge. When several pairs need a decision, **Sort them all at once** offers **Keep all originals**, **Keep all copies**, **Keep both of each**, or **Ask Rebel to sort them all**, which starts one conversation that works through every pair and moves each copy it no longer needs to the dated cleanup folder. Every place that lists files needing review agrees, so clearing one clears the others.
- **It offers to tidy up.** If Rebel notices conflict copies in your folders, it shows a
  one-time note — *"Tidy up duplicate files? Rebel found N duplicate files from a cloud-sync
  issue."* — with a **Move … to cleanup folder** button. If you have none, you'll see
  nothing.

If your cloud hasn't updated yet, you may still see **Newer versions ready**; choose **Update to newest** to bring the file down.

> **When copies disagree across devices.** With [Cloud Continuity](cloud-continuity-and-mobile.md)
> on — Rebel's setting for continuing work on your phone or the web — Rebel keeps both copies
> in your cloud, ready to review from your laptop or from the **Actions** tab on your phone or the web,
> where Rebel lists things needing your attention.
> Choose either copy or **Keep both**; the list says when your answer is saved and waiting to
> be applied. This is separate from tidying duplicate files already sitting in your folders.
> See [File Conflict Resolution](cloud-continuity-and-mobile.md#file-conflict-resolution).

**The tidy-up is deliberately cautious:**
- It only moves copies that are **exactly identical** to your real file.
- It **moves** them (it never deletes) into a dated folder, `.rebel/conflicts-cleanup/<date>/`,
  inside the same space — so nothing is lost and you can fish anything back out.
- If a "copy" is actually **different** from the original (you might have edited it), Rebel
  **leaves it alone** and flags it for you to look at. Your judgement, not Rebel's.

## If you already have a big pile of duplicates

### First: stop it from growing

Before you tidy up, check whether the pile is still **actively growing** — new copies
appearing, or Rebel/your cloud drive showing sync errors. Cleaning up while it's still
happening is like bailing a boat that's still taking on water, and moving files around mid-loop
can actually stir up more copies. So, in order:

1. **Update Rebel to the latest version — on _both_ computers.** This is the single most
   important step. The fixes that *stop* the duplication (and the tidy-up itself) only work once
   you're up to date; an older version on either machine can keep the pile growing.
2. **Let it settle.** Give your cloud drive (Google Drive, Dropbox, OneDrive) a few minutes to
   finish syncing on both machines. If it helps, quit Rebel on one computer while you tidy on the
   other, so only one machine is touching the shared folder.
3. **Then tidy up** — using either option below.

If new duplicates *keep* appearing even after both computers are updated and settled, don't keep
mass-moving them — see [Troubleshooting](#troubleshooting), as something may be stuck.

### Easiest: let Rebel offer it

Next time Rebel updates, it'll spot the duplicates on startup and show the **Tidy up
duplicate files?** note. Click **Move … to cleanup folder**. Done — the exact duplicates go
to the dated cleanup folder, your originals stay put, and anything that genuinely differs is
left for your review.

### Right now: ask Rebel to clean a folder

Don't want to wait? Just ask Rebel, in plain language:

> "Clean up the duplicate files in my Acme space."

Rebel will **preview first** (a dry run — it shows you exactly what it would move and moves
nothing), and only tidy up once you say go. Under the hood it runs a small, careful tool
(`cleanup-conflict-copies`) that:

- **previews by default** — nothing moves until you confirm;
- only ever **moves exact duplicates** into `.rebel/conflicts-cleanup/<date>/` (never deletes,
  never touches files that differ from the original);
- keeps a record of what it moved, so anything can be put back.

It's safe to run more than once, and on one folder at a time if you'd rather go space by space.

## What it will and won't do

| It will | It won't |
|---------|----------|
| Move *exact* duplicate conflict copies to a dated cleanup folder | Delete anything |
| Show you a preview before touching anything | Touch a copy that differs from the original (you might have edited it) |
| Leave your real files exactly where they are | Touch your normal notes or non-duplicate files |
| Let you review or restore from the cleanup folder | Reach across to your other computer or the cloud |

## Avoiding it going forward

For cloud-storage workspaces, Rebel gives your cloud app time to deliver edits and only applies
an incoming update automatically when your laptop's copy is unchanged. It also refuses to pass
existing conflict copies around. You do not need to click to receive an unchanged file's update
from your phone or the web.

Your storage app can still create copies if **both** computers edit the **same** shared-drive
file at the same moment. Let one finish syncing before the other picks it up, and keep
**every** computer on the latest Rebel.

## Troubleshooting

- **The cleanup note never appeared.** Then Rebel didn't find any duplicates to tidy — or
  you haven't updated to a version that includes it yet. You can always ask Rebel directly to
  check a folder.
- **Some duplicates are still there after tidying.** Those are the ones that *differ* from
  your original — Rebel leaves them for you on purpose. Open them, keep the version you want,
  and delete the rest yourself.
- **I want my moved files back.** They're in `.rebel/conflicts-cleanup/<date>/` inside the
  space — move anything you want back out.
- **Duplicates keep coming back, or I'm seeing repeated sync / "Drive" errors.** First make sure
  **both** computers are on the latest Rebel and have finished syncing — an out-of-date machine is
  the usual culprit. If it *still* keeps happening after that, something may be stuck behind the
  scenes (on the cloud side) rather than on your computer; reach out so we can take a look, instead
  of repeatedly moving the copies — that just stirs things up while the loop is still active.

## See also

- [Google Drive desktop & local sync](rebel://library/rebel-system%2Fhelp-for-humans%2Fgoogle-drive-desktop-local-sync.md)
- [Where Rebel stores things](rebel://library/rebel-system%2Fhelp-for-humans%2Fwhere-rebel-stores-things.md)
- [Memory folders and approvals](rebel://library/rebel-system%2Fhelp-for-humans%2Fmemory-folders-and-approvals.md)
- [Cloud continuity and mobile](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md)
- [Troubleshooting](rebel://library/rebel-system%2Fhelp-for-humans%2Ftroubleshooting.md)
