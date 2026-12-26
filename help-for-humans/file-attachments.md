---
description: "Guide to attaching files to Rebel conversations - supported formats, how attachments work, and tips for deeper document analysis"
---

# File Attachments

Attach files directly to your conversations by dragging them into the composer or pasting from your clipboard. You can also attach files from the homepage hero input to start a new conversation with context already included. Rebel extracts the content and includes it in your message so the AI can read and work with it.


## Supported File Types

| Type | Formats | How It Works |
|------|---------|--------------|
| **Images** | PNG, JPEG, GIF, WebP, HEIC/HEIF | Sent directly to the AI for visual analysis |
| **PDFs** | .pdf | Small PDFs sent as-is; large PDFs have text extracted |
| **Word** | .doc, .docx | Text extracted and included in message |
| **Excel** | .xls, .xlsx | Spreadsheet data extracted as text |
| **PowerPoint** | .pptx | Slide text extracted (one section per slide) |
| **RTF** | .rtf | Rich text converted to plain text |
| **Text files** | .txt, .md, .json, .csv, code files | Read directly as text |

**Limits:**
- Up to 20 files per message
- Images: 10MB max
- PDFs: 32MB max  
- Office documents: 50MB max
- Text files: no limit of their own; all the files in one message share 32MB

The same limits apply to a message you send while Rebel is still working.

These limits are soft ceilings for non-image files you attach straight from your own computer — see **Big Files: Linked Instead of Rejected** below. They're hard limits for images, anything pasted from your clipboard, and anything attached through the cloud or mobile app.


## How Attachments Work

When you attach a file, Rebel processes it before sending:

1. **Images** are resized if needed (to avoid slow processing) and sent to the AI, which can see and describe them. HEIC/HEIF photos (common from iPhones) are automatically converted to JPEG
2. **PDFs** under 25MB are sent whole; larger PDFs have their text extracted automatically so the AI can read the content. If you need the visual layout, ask Rebel to inspect selected PDF pages instead.
3. **Office documents** (Word, Excel, PowerPoint, RTF) have their text extracted so the AI can read the content
4. **Text files** are included directly in your message

The AI receives the extracted content as part of your conversation, so it can answer questions, summarize, analyze, or help you work with the material.

If your everyday model cannot read images, Rebel can use your connected OpenRouter Planning model to look at them, when that model supports images.

When you explicitly ask Rebel to inspect PDF pages visually, it can render selected pages as images, read English text in scanned pages and photos, and create bar, line, or pie chart images. This visual reading is different from automatic attachment text extraction.

**Unsent files stay with their conversation.** On desktop, if you attach files and then switch to another conversation or start a new one before sending, the files wait in the first conversation's message box and are there when you go back. They aren't kept if Rebel quits or restarts, so send them before closing the app.


## Big Files: Linked Instead of Rejected

If a file you attach straight from your own computer is too big to send as a copy, Rebel doesn't just bounce it — it opens the file live from where it lives on your computer instead. No copying it into a folder first, no upload, no size ceiling.

You'll see a small link badge on the attachment. It means: Rebel opens this file from your computer when it runs — leave it where it is (don't move, rename, or delete it) until Rebel's finished with it in that conversation.

This applies to any non-image file you drag or pick from your own computer — PDFs, Word/Excel/PowerPoint documents, RTF, text/code files, videos, archives, design files, and more. It doesn't apply to:
- **Images** — an oversized image is still rejected; Rebel needs the actual image to look at, not just a pointer to it
- **Files pasted from your clipboard** — these always travel as a copy, so the size limits above still apply
- **The cloud and mobile app** — there, every attachment travels as a copy regardless of size, so the usual limits apply too


## What Gets Extracted

For office documents, Rebel extracts the main text content:

| Format | What's Included | What's Not Included |
|--------|-----------------|---------------------|
| **Word** | All text, paragraphs | Images, formatting, comments |
| **Excel** | Cell data as CSV (all sheets) | Charts, formatting, formulas |
| **PowerPoint** | Slide text (labeled by slide number) | Speaker notes, images, animations |
| **RTF** | Text content | Special formatting |

This is usually enough for summarizing, answering questions, or extracting key information. For deeper analysis, see the section below.


## Tips for Better Results

**Be specific about what you need:**
> "Summarize the key points from slides 5-10"
> "What are the main figures in this spreadsheet?"
> "Find any mentions of Project Alpha in this document"

**For images:**
> "What does this screenshot show?"
> "Describe the chart in this image"
> "Read the text in this photo"

**Combine with questions:**
> "Here's the meeting notes - what action items were assigned to me?"
> "Based on this contract, what are the key dates I need to track?"


## Deeper Document Analysis

To read a Word, Excel or PowerPoint file yourself and comment on it, open it from your Library. See [Word, Excel and PowerPoint files](library://rebel-system/help-for-humans/reply-comment-annotations.md#word-excel-and-powerpoint-files).

The quick extraction above works well for most tasks. But if you need more from a document—like speaker notes from a PowerPoint, or you want Rebel to create a new presentation based on content—you can ask Rebel to use its full document skills.

**How to do it:**
1. Save the file to your workspace (drag it into your Library or save to a Space folder)
2. Ask Rebel to work with it directly: "Analyze the presentation at Company/Q4-Review.pptx including speaker notes"

**What this enables:**
- **PowerPoint**: Access to speaker notes, slide layouts, detailed structure, and the ability to create or edit presentations
- **Word, PowerPoint, Excel, and PDF**: Supported built-in creation, analysis, and document operations without a separate installation. Some advanced operations still need Python; if Rebel mentions it, see [coding-setup-with-Python](rebel://library/rebel-system%2Fhelp-for-humans%2Fcoding-setup-with-Python.md) for setup instructions.

Some local document processing can work offline, but the whole AI conversation still needs the selected AI provider unless you choose an on-device option.

### More you can ask Rebel to do with files

- **Create documents** — Word documents, PowerPoint slides and Excel workbooks, including recalculating supported spreadsheet formulas. Built-in document tools do not need a separate installation.
- **Lay out a PDF** — Ask for a report, letter or paper with headings, tables, footnotes or maths. Rebel uses Typst, a typesetting tool it downloads the first time it is needed. Afterwards, the layout work can run offline.
- **Edit pictures** — Resize, crop, rotate or convert images offline. Ask “shrink these photos for an email” or “make a square profile picture”. Your original stays unchanged.
- **Read saved emails and invites** — Save an .eml email, an Outlook .msg email or an .ics calendar invitation in your Library and ask Rebel to read it, including its attachments or meeting times. This works without Outlook installed.
- **Analyse very large data files** — Ask about a CSV, Parquet or JSON file with millions of rows. Rebel can query it instead of squeezing the whole file into the conversation. Its data tool downloads once on first use, then the querying can work offline.

Offline file processing still needs the files to be available wherever Rebel is doing the work. Asking an online AI model to use the results needs a connection.


## Troubleshooting

**"Unsupported file type" message:**
The file format isn't recognized. Try converting to a supported format (e.g., export as PDF or save as .docx).

**"File too large" message:**
For an image, a file pasted from your clipboard, or anything attached through the cloud or mobile app, this means it exceeds the size limit. Try:
- Splitting into smaller files
- Saving to your workspace and asking Rebel to read it directly
- For PDFs, the text will be extracted automatically if over 25MB

For a non-image file you attach directly from your own computer, you shouldn't see this anymore — Rebel links to it instead of rejecting it (see **Big Files: Linked Instead of Rejected** above). If you do see it for a file attached that way, Rebel couldn't get a usable location for the file on disk — try re-attaching it, or save it to your workspace and ask Rebel to read it directly.

**Extracted text looks wrong:**
Some documents with complex formatting may not extract perfectly. If the content looks garbled:
- Try a different format (e.g., export Word doc as PDF)
- Save to workspace and ask Rebel to analyze it with full document tools

**PowerPoint missing content:**
Quick extraction gets slide text only. For speaker notes or detailed analysis, save to your workspace and ask Rebel to use its PowerPoint skill.


## See Also

- [Rebel Interface](library://rebel-system/help-for-humans/Rebel-interface.md) — Overview of Rebel's features
- [Spaces](library://rebel-system/help-for-humans/spaces.md) — Organizing files in your workspace
- [Using Skills](library://rebel-system/help-for-humans/using-skills.md) — How Rebel's skills work
- [Coding Setup with Python](library://rebel-system/help-for-humans/coding-setup-with-Python.md) — Installing Python for advanced features
