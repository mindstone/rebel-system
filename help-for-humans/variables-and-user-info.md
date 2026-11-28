---
description: "What Rebel knows about you, what it uses that information for, and where to update it"
last_updated: "2026-04-16"
---

# What Rebel knows about you

Rebel does not need your autobiography. It does need a few practical details so it can address you properly, show the right times, and know where your files live.

## The basics Rebel may use

- **Your name** — for your profile and a more natural experience across the app
- **Your email address** — for your account and connected services
- **Your timezone** — so meetings, reminders, and scheduling do not become interpretive art
- **Your workspace location** — so Rebel knows where your spaces, files, and memory live

## How to update it

### Name and email

Open **Settings → Account & Preferences → Profile** to review your account name and email. Edit **Your name** to change how Rebel addresses you. Your account email is shown here, but is not editable on this page.

### Timezone

Rebel usually follows your device timezone and, when relevant, the timezone information from your connected calendars.

If times look wrong:
1. Check your computer's timezone first
2. If the problem is calendar-specific, reconnect that calendar in **Settings → Connectors**

### Workspace location

Open **Settings → Workspace** to review workspace-related settings.

If you move your workspace or want to confirm where Rebel is looking, this is the place.

## Template variables

Some Rebel skills and templates use `{COMPANY_NAME}`. It is not a global "who employs me?" field. It means **the organisation whose data the skill is operating on**.

Resolution rule:

1. If the skill targets a specific space with an organisation set, use that organisation's name.
2. Otherwise, if one organisation in the available spaces clearly covers the topic, use that organisation.
3. Otherwise, Rebel should ask which organisation to use. It should not silently guess from paths, file contents, or recent messages.

## Good to know

- Your connector passwords are not stored in your workspace files
- Rebel keeps app settings and connector sign-ins separate from your workspace documents
- If something about your profile or timing looks off, updating the source setting usually fixes it everywhere

## See also

- [Settings and configuration](rebel://library/rebel-system%2Fhelp-for-humans%2Fsettings-and-configuration.md) — where profile, workspace, and advanced settings live
- [Where Rebel stores things](rebel://library/rebel-system%2Fhelp-for-humans%2Fwhere-rebel-stores-things.md) — workspace vs app data in plain English
- [Secrets and passwords](rebel://library/rebel-system%2Fhelp-for-humans%2Fsecrets-and-passwords.md) — where sign-ins and access codes are kept
