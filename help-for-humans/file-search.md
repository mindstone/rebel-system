---
description: "How to use file search in Rebel to find files by meaning, not just keywords"
last_updated: "2026-12-14"
---

# File Search

File search helps you find files based on what they're about, not just the exact words they contain.

## See Also

- [Settings and configuration](library://rebel-system/help-for-humans/settings-and-configuration.md) — Enabling indexing and tuning performance
- [Rebel interface](library://rebel-system/help-for-humans/Rebel-interface.md) — Library features overview (including the document preview drawer)


## How It Works

File search combines keyword matching with meaning-based search — you get exact word hits *and* conceptually related results:

| Query | Traditional Search | File Search |
|-------|-------------------|-----------------|
| "budget planning" | Files containing "budget" and "planning" | Files about financial forecasting, quarterly reviews, resource allocation — plus exact matches |
| "team communication" | Files with those exact words | Meeting notes, Slack summaries, project updates — and any files containing those words |


## Using File Search

### In the Composer

Type `@files` followed by your query:

```
@files quarterly financial planning
```

Rebel will search your workspace and suggest relevant files to include in the conversation. Results can include multiple relevant excerpts per file, so you see all the matching sections — not just the first hit.


### How Indexing Works

Rebel automatically chunks and indexes your files locally when you open a workspace. Each chunk is enriched with document metadata (title and file path) to improve search accuracy — this happens entirely on your machine at no cost.

**Tip:** You can access the graphics card switch and an **Open search controls** button for the Library from **Settings → Agent & Voice → File search**.


## What Gets Indexed

Semantic search indexes text-based files in your workspace:

- Markdown files (.md)
- Text files (.txt)
- Code files (.py, .js, .ts, etc.)
- Configuration files
- Freex files (.freex)

Binary files (images, PDFs, etc.) are not currently indexed for file search.


## Two Ways to Search

Rebel offers two distinct search experiences:

**Composer @files** — Semantic search to inject context into your message. Type `@files` followed by your query to find and attach relevant files to your conversation. This uses meaning-based matching to find conceptually related content.

**Library search** — Unified search in the Library panel that searches across files, folders, and content. Click the search icon in the Library panel to search by filename or explore your file tree. On phone and web, it can also search inside indexed file content as well as by filename.


## Previewing the files you find

Once you’ve found the right file, Rebel can usually show it in the **document preview drawer**.

### Word, Excel and PowerPoint files

Read `.docx`, `.xlsx` and `.pptx` files in the preview and leave comments for Rebel. To edit one, open it in its usual app from the button at the top. See [Word, Excel and PowerPoint files](library://rebel-system/help-for-humans/reply-comment-annotations.md#word-excel-and-powerpoint-files).

### HTML files (new)

Dashboards and reports Rebel builds show properly in the preview. It runs in a **sandboxed** view,
with a **security notice** explaining its limits. **Open in browser** opens the file in your web browser.

Tip: If you’re right-clicking a file, look for **Open in Document Preview** (handy for HTML).


## Automatic File Watching

While file search is running, Rebel monitors your workspace for changes in the background. When it notices that you've added, edited, or deleted files, it updates its search index — no manual action required.

This means:
- **New files** are indexed once Rebel notices them
- **Edited files** are re-indexed to reflect updated content
- **Deleted files** are removed from search results

While file search is running, Rebel watches for changes you make in other apps. If search is missing files, choose **Rebuild** in the Library panel. That prepares search again from scratch and removes any AI descriptions (short notes Rebel can add that make files easier to find by meaning). Rebel may then add them again by itself. That sends text it stored for search, including anything confidential, to the AI model it uses for background work, and may use paid credits.


## Pausing Indexing

If you need maximum performance for other tasks, or if you're experiencing slowdowns, you can pause indexing:

1. Open the **Library panel** (folder icon in the sidebar)
2. Choose the **Show Library info** button (the **i** icon) to show the search controls. If they're already showing, skip this step.
3. Choose the **Pause** for the work you want to stop

There can be two **Pause** buttons, and each stops only its own work:

- **Pause** beside **Rebuild** stops Rebel updating search as files change. You can keep searching, but new and changed files may be missing or out of date. If your Library has a linked cloud folder, Rebel may still check the whole Library now and then and read what's changed. It doesn't stop AI descriptions that are being added.
- **Pause** after **Clear** stops Rebel adding AI descriptions. You only see it while they are being added. It doesn't stop Rebel updating search as files change.

To stop both, choose both.

**Before you choose Resume:** either **Resume** button may start adding AI descriptions again. That sends text Rebel stored for search, including anything confidential, to the AI model it uses for background work, and may use paid credits. It can include text from files you've since changed or deleted. AI descriptions are optional: search works without them. If you see a **Pause** button after **Clear**, choose it to stop. Rebel may finish the piece of text it's working on first. Some accounts don't show this button, even while Rebel is adding descriptions.

**When to pause:**
- Running intensive applications alongside Rebel
- On battery power and want to conserve energy
- Experiencing performance issues or high CPU usage
- Your workspace is fully indexed and you're not adding many new files

**Tip:** If you're experiencing performance issues, temporarily pausing file indexing may help while you work on demanding tasks.


## Privacy

- Indexing happens locally and through your configured API
- No file contents are shared with third parties beyond your AI provider
- With Cloud Continuity off, the index stays on this device
- With your own provider, the index is copied to a machine 100% under your control; Mindstone does not get it
- With Mindstone Cloud, Mindstone holds a copy of the index and never looks at it
- With a manual connection, Rebel cannot verify who operates the configured machine


## Tips

- Use **natural language queries** — describe what you're looking for conceptually
- Semantic search works best with **descriptive queries** rather than single keywords
- Combine with `@` file mentions when you know part of the filename
- The more files you have indexed, the more useful file search becomes


## Troubleshooting

### Library stuck on "Scanning your files and folders…"

On workspaces backed by **Google Drive, iCloud, or OneDrive**, the Library used to sit on "Scanning your files and folders…" indefinitely — it would try to follow shortcuts and links that pointed deep into cloud storage and never come back. Rebel now checks that the drive is answering before it opens one of those links, so scanning can finish. On a Mac, a link to another folder in the same drive opens like any other folder: its files show in your Library and you can find them by name. If the drive isn't answering, Rebel leaves the folder closed rather than getting stuck on it. Your files on disk were never at risk.

### Cloud folder briefly unreachable

When a cloud-backed Space is reconnecting, Library may show your **last-known results** with a calm reconnecting note. Hover the (i) for a plain-English explanation, or use **Manage in Settings** to open [Settings → Workspace → Spaces](rebel://settings/spaces) and nudge a re-check. See [Library and very large workspaces](rebel://library/rebel-system%2Fhelp-for-humans%2Flibrary-and-very-large-workspaces.md) for how reconnecting works, and [Spaces](rebel://library/rebel-system%2Fhelp-for-humans%2Fspaces.md) if the folder is gone for good.

### Search not finding expected files

- Wait for indexing to complete (can take a few minutes for large workspaces)
- Ensure the file type is supported (text-based files)
- If Rebel says search is **temporarily unavailable**, search itself can't run right now — the index may still be warming up or briefly unavailable. Your files aren't gone, and this is **not** the same as having no matches; try again shortly.
- If Library search says **some folders couldn't be read yet**, a folder it should search wasn't there just now, for example a cloud Space whose storage app signed out. Rebel keeps checking and adds those matches once it can read the folder again, so there's nothing to press, and the Space stays in your settings meanwhile.
- If Rebel reports **no matching files** with no such notice, it searched and genuinely found nothing for that query — try rephrasing or check the file isn't excluded

### Results seem off

- Try rephrasing your query with different words
- Use more specific language about the topic
- Check that relevant files aren't in excluded folders

### Performance issues

If Rebel feels slow:
- Pause the background work for a while (see [Pausing Indexing](#pausing-indexing) for what each **Pause** stops)
- Check if indexing is actively processing a large number of files
- Turn on **Use your graphics card to prepare search faster** in **Settings → Agent & Voice → File search**
