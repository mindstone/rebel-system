---
description: "How to fill out PDF forms with Rebel, what works today, and what to do when a form needs the fallback path"
last_updated: "2026-05-19"
---

# Filling out PDF forms

Rebel can fill out PDF forms for you — the kind with tab-able fields in your PDF viewer. Drop the PDF into a conversation, tell Rebel what to put in each field, and you get back a filled copy.

## What works today

- Fillable PDF fields (text fields, checkboxes, radio buttons, dropdowns).
- Forms from e-sign and document tools, provided they contain standard fillable fields. The fields matter more than the brand on the form.
- Form fields stay editable by default. To remove the editable fields, ask Rebel to flatten the filled copy. This does not password-protect the PDF.

## Scanned or flat forms

Scanned forms and "flat" PDFs have no fillable fields. Rebel can use a separate workflow to place text over the page. This may need a one-time software setup, and you should review the result carefully.

## What to ask

- "Fill out this PDF with these details: ..."
- "Check this form, ask me for missing details, then fill it in."
- "Fill this one with the same details as the previous form."

## Where the filled file goes

- By default: next to the original PDF, with `-filled` added to the filename.
- If Rebel cannot write there (common with temporary attachment folders), it falls back to your Desktop.
- If the Desktop is unavailable too, it uses a temporary folder. Ask Rebel for the saved file's location and move it somewhere permanent.
- You can also tell Rebel exactly where to save it.

## If something does not work

- **"This PDF uses XFA forms"** — older LiveCycle-style forms. Open it in a PDF tool that can convert XFA into a standard fillable PDF, then retry.
- **"PDF is password-protected"** — the standard form-filling workflow cannot open it. Remove the password first (in your PDF viewer), or ask Rebel about the alternative workflow.
- **Fields look blank** — open in a different PDF viewer (e.g. your browser's built-in PDF viewer). If they are blank there too, tell Rebel. That's a bug, not a lifestyle choice.
