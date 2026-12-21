---
description: "Why your cloud drive may create copies like 'note (1).md' or 'Project (1)', how Rebel syncs them, and how to tidy up safely."
last_updated: "2026-12-09"
---

# Cleaning up duplicate files from cloud sync

If you've opened a folder and found a small army of near-identical files —
`roadmap.md`, `roadmap (1).md`, `roadmap (1) (1).md`, and so on — this guide explains
why the copies appear, how Rebel handles them, and how to tidy up safely.

## What you're seeing

Lots of copies of the same file, usually with ` (1)`, ` (2)`, or `(conflicted copy …)`
in the name. In bad cases a single folder can fill with hundreds or thousands of them.
Some copies may contain edits you want to keep. Check which version you need before
removing anything.

## Why it happens

If you edit the same file on two computers before your cloud drive has finished sharing
the first edit, the drive may keep both versions. For example, Google Drive, Dropbox or
OneDrive may put `roadmap (1).md` next to `roadmap.md`. Your cloud drive can also leave a
copy of a whole folder, such as `Project (1)`.

## What Rebel now does

Rebel syncs copies your cloud drive made just like any other file or folder. That's why
you may see `roadmap (1).md` or `Project (1)` in the Library, where you browse your
Rebel files, on more than one device. Use the tidy-up steps below to review or move
copies you no longer need.

- **It gives your cloud drive time to sync.** For workspaces in Google Drive, Dropbox, iCloud,
  OneDrive or Box, Rebel gives your cloud app time to deliver edits first. If an edit made on
  your phone, on the web or by Rebel in your cloud still needs to reach your laptop, Rebel
  applies it automatically when the laptop's copy is unchanged, without creating `(1)` copies.
- **It lets you review different versions.** When Rebel finds a file and a copy of it with
  different content (see below for what counts as a copy), you can open the pair beside the file and compare them. Keep either
  version, keep both, or ask Rebel to suggest a combined version. For several pairs,
  **Sort them all at once** offers **Keep all originals**, **Keep all copies** and
  **Keep both of each**. **Ask Rebel to sort them all** gives Rebel permission to decide
  and make changes without checking with you for each file. Rebel moves copies it no
  longer needs to the dated cleanup folder.
- **It offers to move exact duplicates.** If Rebel finds copies it can move, look for
  **Tidy up duplicate files?** and the **Move … to cleanup folder** button.

If you see **Newer versions ready** in Rebel, choose **Update to newest** to bring the file down before the automatic update.

If Rebel asks you to choose between edits made on different devices, follow the guide to
[choosing between file versions](cloud-continuity-and-mobile.md#file-conflict-resolution).

**The tidy-up is deliberately cautious:**
- It only moves copies that are **exactly identical** to your real file.
- It **moves** them into a cleanup folder inside the same Space. Rebel creates the folder
  and names it with the date you cleaned up. See [how to find your moved files](#troubleshooting).
- If a copy is **different** from the original (you might have edited it), Rebel
  **leaves it alone**, and flags it for you to look at when it's clearly a copy (see the
  next point). Your judgement, not Rebel's.
- A name alone doesn't make a file a copy. Rebel treats a file as a copy only when your
  cloud drive named it as a conflict (such as `notes-conflict-20261218.md`), when Rebel's
  own sync recorded it as a conflict, when its contents are exactly the same as the
  original's, or, for plain text files like notes, when most of the text of one is
  already in the other. So a `Page 7 (1).md` with its own content is just a file, and
  differing versions of Word documents or PDFs with ordinary copy names may stay off
  the list too.
  **Keep both** leaves both files where they are, renames the copy with "kept" and the
  date (such as `Page 7 kept 2026-12-18.md`), and the pair stays off the list.

## If you already have a big pile of duplicates

### First: stop it from growing

Before you tidy up, check whether the pile is still **actively growing** — new copies
appearing, or Rebel/your cloud drive showing sync errors. Cleaning up while it's still
happening is like bailing a boat that's still taking on water, and moving files around mid-loop
can actually stir up more copies. So, in order:

1. **Update Rebel on both computers** so you have the latest sync fixes and tidy-up tools.
2. **Let it settle.** Give your cloud drive (Google Drive, Dropbox, OneDrive) a few minutes to
   finish syncing on both machines. If it helps, quit Rebel on one computer while you tidy on the
   other, so only one machine is touching the shared folder.
3. **Then tidy up** — using either option below.

If new duplicates *keep* appearing even after both computers are updated and settled, don't keep
mass-moving them — see [Troubleshooting](#troubleshooting), as something may be stuck.

### Easiest: let Rebel offer it

After Rebel updates, if it finds exact duplicates it can move by itself, it shows the
**Tidy up duplicate files?** note once. Click **Move … to cleanup folder**. Done — the exact duplicates go
to the dated cleanup folder, your originals stay put, and everything else stays where it is.
Pairs that are clearly copies are listed for your review in the Library.

### Right now: ask Rebel to clean a folder

Don't want to wait? Just ask Rebel, in plain language:

> "Clean up the duplicate files in my Acme space."

Rebel will **preview first** (a dry run — it shows you exactly what it would move and moves
nothing), and only tidy up once you say go. Under the hood it runs a small, careful tool
(`cleanup-conflict-copies`) that:

- **previews by default** — nothing moves until you confirm;
- **moves exact duplicates** into the dated cleanup folder;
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
an incoming update automatically when your laptop's copy is unchanged. This works for
edits from your phone or the web.

Your storage app can still create copies if **both** computers edit the **same** shared-drive
file at the same moment. Let one finish syncing before the other picks it up, and keep
**every** computer on the latest Rebel.

## Troubleshooting

- **The cleanup note never appeared.** Rebel shows it only once, and only when it finds
  exact duplicates it can move by itself. Copies waiting for you are under **Needs your
  review** in the Library. You can always ask Rebel directly to check a folder.
- **Some duplicates are still there after tidying.** Rebel only moves a copy by itself when
  it's sure: copies that *differ* from your original, and exact copies with names like
  `Copy of notes.md`, are left for you on purpose. If a pair appears under **Needs your
  review** in the Library, choose **Sort them out** to compare the versions and keep one or
  both. Rebel moves any version you don't keep to a dated cleanup folder, so you can get it
  back.
- **I want my moved files back.** Open the Space folder on your computer, show hidden
  files, and open `.rebel`, then `conflicts-cleanup`, then the folder for the date you
  cleaned up. You can also ask Rebel to show you the cleanup folder for that Space.
- **Duplicates keep coming back, or I keep seeing sync errors.** Update Rebel on both
  computers and give your cloud drive time to finish syncing. If new copies or errors keep
  appearing, pause the cleanup and get in touch so we can look into it.

## See also

- [Google Drive desktop & local sync](rebel://library/rebel-system%2Fhelp-for-humans%2Fgoogle-drive-desktop-local-sync.md)
- [Where Rebel stores things](rebel://library/rebel-system%2Fhelp-for-humans%2Fwhere-rebel-stores-things.md)
- [Memory folders and approvals](rebel://library/rebel-system%2Fhelp-for-humans%2Fmemory-folders-and-approvals.md)
- [Cloud continuity and mobile](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md)
- [Troubleshooting](rebel://library/rebel-system%2Fhelp-for-humans%2Ftroubleshooting.md)
