---
description: "Understanding Safe Mode: what it is, why it activates, and how to get back to normal"
last_updated: "2026-04-16"
---

# Safe Mode

Safe Mode is Rebel's recovery state. You can restart in Safe Mode to troubleshoot a startup problem without the tools that might be causing it. Conversations still need a working AI connection.

Think of it as the "let's talk this through" mode.

After restarting in Safe Mode, select **Troubleshoot with Rebel** in the banner at the top of the window to start a chat about the startup problem.


## See also

- [Troubleshooting](rebel://library/rebel-system%2Fhelp-for-humans%2Ftroubleshooting.md) — Common problems and solutions
- [Diagnostics and Logging](rebel://library/rebel-system%2Fhelp-for-humans%2Fdiagnostics-logging.md) — Generating diagnostic bundles for support


## When Safe Mode Activates

Rebel may offer recovery options when it can't start normally:

| Trigger | What happened |
|---------|---------------|
| **Startup timeout** | Tools have not become ready after 30 seconds. Rebel offers recovery options; this alone does not automatically enter Safe Mode. |
| **Startup failure** | Tools failed to load. Rebel offers recovery options. |
| **Startup hang** | Startup is taking too long. You can choose **Restart in Safe Mode** (see Emergency Recovery below). |
| **Your choice** | You chose Safe Mode from recovery options or **Settings → Advanced → Safe Mode**. |
| **Command line** | The app was launched with `--safe-mode` flag |

When Safe Mode activates, Rebel remembers why. This helps with troubleshooting—you'll see the reason in the Safe Mode banner at the top of the window.


## Emergency Recovery

If startup takes too long, Rebel can show a recovery screen.

1. Choose **Continue Waiting** if you want to give startup more time.
2. Choose **Restart in Safe Mode** to troubleshoot with tools disabled.
3. If the restart does not complete, the screen offers **Force Quit**. Reopen Rebel afterwards.

Recovery needs your choice on this screen. It cannot guarantee that every startup freeze will fix itself.


## What's Different in Safe Mode

**Available:**
- Conversations with Rebel and built-in file tools when your AI connection is working
- All settings and preferences
- Diagnostics in **Settings → Advanced**
- **Support → System Health** checks
- The **Safe Mode** controls on the same page
- Exporting logs for support

**Temporarily disabled:**
- Connected apps and their tools
- Background connector operations and health checks


## The Safe Mode Banner

When you're in Safe Mode, a banner appears at the top of the window showing:

- Why Safe Mode activated
- When it happened, an error category, and a support reference ID, when available, in the banner's tooltip

The banner includes **Exit & Restart** to restart Rebel normally once you've addressed the issue. You can also exit from the **Safe Mode** section of **Settings → Advanced**.

Select **Troubleshoot with Rebel** in the banner for help. For some startup problems, the banner also shows steps you can try yourself.


## Common Causes and Fixes

### Port conflict

**What it means:** Another application is using the port Rebel needs.

**How to fix:**
1. Quit other apps that run local servers (VS Code extensions, dev tools, other AI assistants)
2. Restart your computer to clear any orphaned processes
3. Try again

### Configuration problem

**What it means:** Rebel's configuration file has an error—often invalid JSON from a manual edit.

**How to fix:**
1. Open **Settings → Connectors**
2. Reconnect or remove the connector that was recently changed
3. If you use a manual JSON setup, open **Advanced** at the bottom of the Connectors page and fix the config or choose the correct config file again
4. Restart Rebel

### Network or firewall issue

**What it means:** Something is blocking Rebel from connecting to its own local services.

**How to fix:**
1. Check your firewall settings—Rebel needs to connect to localhost
2. If you're using a VPN, try disconnecting temporarily
3. Check if antivirus software is blocking local network access

### Permission problem

**What it means:** Rebel doesn't have access to a folder or resource it needs.

**How to fix:**
1. Open **Settings → Advanced**
2. In [Settings → Advanced → Support](rebel://settings/support), use **System Health → Run System Check** to look for permission warnings
3. Grant Rebel access to required directories in your system settings
4. Restart Rebel


## Exiting Safe Mode

Ready to try again?

1. Click **Exit & Restart** in the Safe Mode banner
2. Rebel restarts and attempts normal startup

If the underlying issue wasn't fixed, Rebel may enter Safe Mode again. That's okay—it means there's still something to troubleshoot. Try the suggestions above, or generate a diagnostic bundle to share with support.


## When to Run Diagnostics

If you're stuck in a loop of entering Safe Mode, or the cause isn't clear:

1. Open **Settings → Advanced**
2. In [Settings → Advanced → Support](rebel://settings/support), use **System Health → Run System Check** to see what Rebel can detect
3. Under **Download Diagnostic Logs**, choose **Standard (.md)** or **Detailed (.zip)** to create a report or bundle
4. Share this with support or someone helping you troubleshoot

The diagnostic bundle includes redacted logs and system state that help identify what went wrong. Review it before sharing. See [Diagnostics and Logging](rebel://library/rebel-system%2Fhelp-for-humans%2Fdiagnostics-logging.md) for what's included and privacy protections.


## Rebel Knows It's in Safe Mode

When you select **Troubleshoot with Rebel**, the chat starts with the startup details Rebel already has, such as why Safe Mode was triggered and when. If you can’t start a chat or need more help, open [Settings → Advanced → Support](rebel://settings/support).
