# Remove and restore Library items

**Remove** tidies the Library without deleting your work, on your computer, your phone and the web. Apps, files, folders, skills and memory notes appear in **Removed from Rebel**, a list in the Library where you can bring them back. Spaces (the folders that group your Library, some of them shared or synced; see [Spaces](rebel://library/rebel-system%2Fhelp-for-humans%2Fspaces.md)) have a few differences, explained below.

## Remove an item

1. Open [Library](rebel://library) and find the item.
2. Choose **Remove** at the right of its card or row, including search results and Recent files, or in the open item's header. The document preview and apps opened from **Your apps** use the same control. For a Space, use **Remove** beside its heading in **Files → Folders**.
3. If Rebel asks you to confirm, read what will happen, then choose **Remove**. Removing an item inside a shared Space affects everyone who uses that Space.

The item leaves the Library and its search results. The message that appears offers **Undo** to bring it straight back, or **View removed items** to open the recovery list. You can also restore it later.

Rebel saves any unsaved edits before removing the item. If saving fails, the item stays put so you can keep your changes.

## Restore it later

1. Open [Library](rebel://library).
2. Choose **Removed from Rebel** at the top.
3. Find the item by its name and **Original location**, then choose **Restore** on that row.
4. Choose **Back to Library** to close the list, then open the item from its usual place.

Restore puts the item back in its original location, recreating missing folders if needed. If something else already has that name, Rebel gives the restored item a free name. It never overwrites the other item. One case works differently: you restore from your phone or the web, and a file of the same name was just saved on your computer but has not synced yet. Then Rebel keeps both files safe and asks which to keep; **Keep both** keeps them as two files. On your phone and the web, the choice is under **Actions**. On your computer, a message says files changed in more than one place, and **Review conflicts** opens the choice. If Restore fails, Rebel keeps the removed copy and tells you what went wrong.

## On your phone and the web

In **Files** on your phone and **Library** on the web, files and folders have the same **Remove**. As on your computer, a shared Space asks first, and the message offers **Undo** or **View removed items**. **Removed from Rebel** there lists what you can restore, with **Restore** on each row. A removal there reaches your computer's Library too, and so does a restore.

Spaces themselves are removed only on your computer, so a Space, a folder that holds a Space and the Space's README.md file (it holds the Space's settings) show no **Remove** on your phone or the web.

## Apps keep their data and their place

Removing an app keeps its saved data. A shortcut on the Home screen or in **Your apps**, the list in the sidebar, may be unavailable while the app is removed. Restore brings the app back with its saved data. When Rebel can match the Home card to the restored app, the card keeps its size and position.

If the card still opens a different file or won’t open, find the restored app in Library. Opening it there leaves your Home cards as they are. If you want a shortcut to the restored copy on your computer, open the app in Library and choose **Add to Home**.

## Spaces: move a folder or disconnect it

You can remove a Space from its Library heading or from [Settings → Workspace → Spaces](rebel://settings/spaces). Rebel asks first and explains which of these applies:

- **A plain folder inside your Library** moves to a folder called **Removed from Rebel** beside your Library folder. Nothing is deleted. Use **Undo** immediately, or **Restore** from the Library's **Removed from Rebel** list later. Its contents and Space settings come back with it.
- **A linked folder**, one Rebel shows from elsewhere on your computer without copying it, is disconnected from Rebel. The original folder and its files stay where they are. Add the existing folder again in Settings to reconnect it.
- **A synced Space**, connected directly to a service such as Google Drive, Amazon S3 or Google Cloud Storage, is disconnected. Rebel stops syncing it, and Rebel's copies on this computer leave the Library. The service's own files stay where they are. Rebel keeps a copy of the local files on this computer, so changes that hadn't synced yet aren't lost: choose **Open backup folder** in the message that appears after removing it. Add the Space again to reconnect it.

The **Removed from Rebel** list shows everything you can restore, wherever it is kept. Only whole Spaces move to the **Removed from Rebel** folder beside your Library folder. Other removed items are kept out of sight inside their own Space's folder (or the Library folder, for items outside a Space). Find and restore them through the Library's **Removed from Rebel** list.

Disconnected Spaces do not appear in the recovery list and do not offer Undo. If a folder is marked **Not found**, removing its Space entry tidies the list; it cannot bring back a folder Rebel cannot find.

Choose **Rename** beside a Space's Library heading, or in Settings, if you only want to change its name.

## Shared Spaces

Removing a file or another item **inside** a shared Space removes it for everyone who uses that Space. Rebel says so before you confirm. It can still be restored from **Removed from Rebel**.

If you ask Rebel to move a file to Trash in a shared Space that Rebel syncs itself (one stored in Google Drive, Amazon S3 or Google Cloud Storage, rather than a folder on your computer), it removes the file for everyone. Anyone who can change the Space can restore it from **Removed from Rebel**. When Rebel asks you first, it lists the items it will remove and explains why any others will stay in place.

When a lot of files are removed from a shared Space at once, a teammate's Rebel pauses before removing them from their computer. They can check the list under that Space's **Sync details** in [Settings → Workspace → Spaces](rebel://settings/spaces) and choose **Apply removals**.

Removing a **linked or synced Space itself** disconnects it from your Rebel; it does not delete the team's original folder or files.

Folders inside a directly synced Space cannot be removed yet. Rebel shows a reason instead of Remove; you can remove individual files there.

## When Remove shows a reason instead

Some items need to stay, or cannot be changed from here:

- **Required by Rebel** — the Chief of Staff Space, where Rebel keeps its own notes and history for you, stays connected.
- **Built into Rebel** or **Built-in app** — this item comes with Rebel.
- **Read-only Space** — a Space you can view but not change, so you cannot remove items inside it.
- **Library folder** — the Library's own folder cannot remove itself.
- **Synced folders can’t be removed yet** — remove individual files instead.

A folder holding apps' saved data also cannot be removed as a whole. Remove the individual apps instead. If Rebel refuses a removal, the item stays where it is and the message explains why.

For conversations, use [Trash](rebel://library/rebel-system%2Fhelp-for-humans%2Fstarred-and-trash.md). For more about Spaces, see [Spaces](rebel://library/rebel-system%2Fhelp-for-humans%2Fspaces.md).
