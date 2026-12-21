---
description: "How Rebel's diagnostic logs work, what they capture, privacy protections, and what to review before sharing with support"
last_updated: "2026-05-11"
---

# Diagnostics and Logging

When something goes wrong, Rebel can generate a diagnostic bundle to help troubleshoot the issue. This page explains what's captured, how your privacy is protected, and what to review before sharing.


## See also

- [troubleshooting.md](rebel://library/rebel-system%2Fhelp-for-humans%2Ftroubleshooting.md) — Common problems and solutions
- [settings-and-configuration.md](rebel://library/rebel-system%2Fhelp-for-humans%2Fsettings-and-configuration.md) — App settings overview
- [where-rebel-stores-things.md](rebel://library/rebel-system%2Fhelp-for-humans%2Fwhere-rebel-stores-things.md) — Where logs and app data are stored


## Accessing Diagnostics

1. Open [Settings](rebel://settings) (or Cmd+, / Ctrl+,)
2. Go to **Advanced**
3. Open **Support** and look for **System Health**

When a check finds something Rebel can look into, it offers **Ask Rebel to fix this**, which opens a chat where Rebel finds out why and fixes what it can.

You can also access diagnostics directly from the Help menu: **Help → Download Diagnostics...** for a quick export without navigating to Settings.


## System Health Check

The health check runs a comprehensive diagnostic of your system configuration. Click **Run System Check** to start.

### What it checks

| Category | What's Verified |
|----------|-----------------|
| **Workspace** | Library directory accessible, disk space available, write permissions, Rebel's built-in files match the version you're running |
| **API Keys** | Claude API key valid, voice provider keys configured |
| **Connectors** | Configuration valid, connector service running, tool connections healthy |
| **Permissions** | Microphone access, workspace path accessible |
| **System** | Built-in tools available, required local connections available |
| **Sync** | rebel-system present and current |
| **Search and spaces** | Search index, space settings, and conflicting file copies |
| **Other services** | Cloud connection, calendar cache, Actions, and app updates, where applicable |

### Understanding results

Each check shows one of four status indicators:

| Status | Meaning | Action |
|--------|---------|--------|
| ✓ Pass | Working correctly | None needed |
| ⚠ Warn | Working but not optimal | Review the recommendation |
| ✗ Fail | Not working | Follow the remediation steps shown |
| — Skip | Not applicable to your setup | None needed |

Failed and warning checks show a brief message explaining the issue and what you can do about it. Passed checks are collapsed by default to keep the view tidy.

### When to run it

Run a health check when:
- Rebel isn't responding to commands as expected
- Tools or MCP integrations stop working
- You're setting up a new workspace
- Before contacting support (they'll appreciate it)


## Export Options

After running a health check, you can export diagnostic data. Choose the format that matches your needs:

| Format | Contents | Best For |
|--------|----------|----------|
| **Standard (.md)** | Health checks, settings (redacted), session IDs, application logs | A smaller report for support — review before sharing |
| **Detailed (.zip)** | Everything in Standard, plus: automation history, session excerpts, tool usage stats, API cost data, Chief of Staff config | Complex debugging — review before sharing externally |

### Standard format

A single Markdown file you can open in any text editor. Contains:
- System health report with all check results
- App settings with API keys and secrets redacted
- MCP configuration (environment variable values redacted)
- Recent session IDs for correlation
- Application logs from the last 15 minutes

This format leaves out conversation excerpts. Logs and paths can still reveal private context, so review it before sharing.

### Detailed format

A ZIP archive with structured files for deeper investigation. Includes everything in Standard format, plus:
- Recent session summaries (last 5 conversations, content excerpts included)
- Automation run history
- Pending tool approval queue
- Tool usage statistics
- API cost ledger (last 500 entries)
- Chief of Staff system prompt
- Error pattern analysis

The Detailed format may contain business context from your conversations. Review the contents before sharing externally.

If some sections cannot be collected in time, Rebel can download a **partial** bundle. It marks the unavailable sections; the rest can still help support.

Detailed bundles can also include a **diagnostic event timeline** — the recorded events that help support trace where things went sideways. It is a troubleshooting record, not a complete transcript of everything you did.


## Privacy Considerations

Rebel automatically redacts sensitive information before including it in either bundle format.

### What redaction looks for

- API keys (Anthropic, OpenAI, ElevenLabs, etc.)
- OAuth and authentication tokens
- Passwords and client secrets
- MCP environment variables containing keys, tokens, or credentials
- Sensitive URL parameters (tokens, bearer auth, session IDs)

### Anonymised

- Your username in file paths (replaced with `~`)
- Basic auth credentials in URLs

### Before sharing externally

The automatic redaction handles most sensitive data, but you should still review exports before sending them outside your organisation:

**Standard format**: Open the `.md` file and search for any credentials or project names you want to keep private.

**Detailed format**: Open the ZIP and review `README.md` for a summary. Spot-check `recent-sessions/` files if your conversations contained sensitive business context.

**Things to watch for:**
- File paths may reveal project or client names
- MCP server URLs and internal hostnames are visible
- Tool call logs show which files Rebel accessed (but not file contents)
- Session excerpts in Detailed format include conversation fragments

## Recent activity and connection checks

**Support & Diagnostics** also shows recent diagnostic activity and AI provider connection checks. These can help distinguish a local problem from a provider outage. You can expand **Show raw event log** when you need more detail.


## Log Files

Application logs are stored locally on your machine, separate from your workspace:

| Platform | Location |
|----------|----------|
| macOS | `~/Library/Application Support/mindstone-rebel/logs/` |
| Windows | `%APPDATA%\mindstone-rebel\logs\` |
| Linux | `~/.config/mindstone-rebel/logs/` |

Logs rotate as they grow, and older logs are removed automatically.

Sharing depends on your choices in **Settings → Privacy & Safety**. **Share crash & error reports** controls automatic error reporting. **Send my logs to Rebel weekly** is a separate opt-in that shares logs and full conversations once a week, leaving out Private Mode chats. You can also share diagnostics through a bug report or a manual export. See [What data can leave Rebel](rebel://library/rebel-system%2Fhelp-for-humans%2Fwhat-data-can-leave-rebel.md).


## When to Use Diagnostics

**Troubleshooting flow:**

1. **Something isn't working** — Run a System Health Check first
2. **Check shows failures** — Follow the remediation steps shown
3. **Still not working** — Export a Standard diagnostic and review it
4. **Need support help** — Share the Standard export with support
5. **Complex issue** — Export Detailed format and share after reviewing

For most support requests, the Standard format provides everything needed to understand what went wrong without extensive back-and-forth.
