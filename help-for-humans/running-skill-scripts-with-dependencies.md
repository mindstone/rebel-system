---
description: "How Rebel handles skills that need extra software packages (dependencies) to run their scripts"
---

# Running Skill Scripts with Dependencies

Some skills include scripts that need extra software packages to work. Many document skills already have everything they need built into Rebel. Others need a one-time download. Rebel follows the skill's setup instructions.

## How It Works

For skills with built-in packages, Rebel runs the scripts directly and saves the results in your workspace. No package download is needed. PDF form filling works this way, including when you start the task from your phone through Cloud Continuity.

For skills that need extra packages, Rebel copies the scripts to a writable folder, installs the packages there, then runs the script. That install needs internet access. Keep any results you want before deleting a temporary folder.

## Skills That Use This

- **PDF Fill Form** -- fills PDFs that have fillable fields using built-in packages and saves a `-filled` copy
- **Outlook Email Export Parser** -- parses `.pst` files (Windows Outlook) and `.olm` files (Mac Outlook) into searchable format
- **LinkedIn Export Parser** -- parses LinkedIn data exports for searching and analysis

## If Something Goes Wrong

**"Cannot find module" errors**: Ask Rebel to check the skill's setup. For a skill that downloads packages, an install may have failed. For a skill using built-in packages, report an installation problem rather than trying to install replacements.

**Offline / no internet**: Downloading extra packages needs internet access. Built-in packages do not need that download; using Rebel's AI still needs access to your chosen provider unless you use a local model.

**Permission errors**: On some systems, the temporary folder location may not be writable. Ask Rebel to try a different location.

## Related

- [Coding Setup with Python](rebel://library/rebel-system%2Fhelp-for-humans%2Fcoding-setup-with-Python.md) -- similar guide for skills that use Python scripts
