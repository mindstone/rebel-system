---
description: "Connect Salesforce to search, create, update and delete records, convert leads and run reports"
last_updated: "2026-12-31"
---

# Salesforce

Ask Rebel to find a contact, update an opportunity or run a Salesforce report.


## What You Can Do

- **Search** across Salesforce for a name, email address or keyword
- **Query** data using natural language (converted to SOQL)
- **Read, create and update** records such as accounts, contacts, opportunities and leads
- **Convert** a lead into an account and contact, plus an opportunity unless you ask Rebel to skip it
- **Manage** tasks and cases, schedule events and add notes to records
- **Review** campaigns and their members, and run existing reports

### Delete a record

Immediately before asking Rebel to delete anything, ask it to list the Salesforce connector’s connected accounts now and show you the org address for the first account in that list. A Salesforce org is your company’s Salesforce environment.

Compare that address with the address of the org you intend to use. A sandbox copy can have the same ID and Name as the production record. If the addresses differ or you can’t confirm the org, stop. Sign in to the intended org again and repeat the check before deleting.

If two records share a name, give Rebel a detail that tells them apart, such as the account’s website.

Rebel can look up the object type (such as Account), the exact record ID and the current value of the **Name** field. It checks the ID and exact Name, including spelling and spaces, in the active org before deleting one record at a time.

You need Salesforce permission to read the record and its Name and to delete the record. The Name must be readable and non-blank, with visible text. A case number or the subject of a task or event can’t take the place of a Name.

Deleting a record may also delete related records. You may not be able to restore the record or anything deleted with it. If you’re unsure what else might be deleted or what you can restore, check with your Salesforce admin first.

If you’re unsure whether the deletion went through, ask Rebel to look up the record by ID in the same org before trying again.


## Setup

Salesforce requires you to create an External Client App in your Salesforce org first, then enter the credentials in Rebel.

### 1. Create an External Client App in Salesforce

1. Log in to Salesforce, go to **Setup** (gear icon)
2. Search for **External Client App** in Quick Find, then open **External Client App Manager**
3. Click **Create New External Client App**
4. Enter a name (e.g. "Mindstone Rebel"), your email, and set **Distribution State** to **Local**
5. Under **API (Enable OAuth Settings)**, check **Enable OAuth**
6. Set the **Callback URL** to the address Rebel provides during connector setup
7. Select OAuth Scopes: **Manage user data via APIs (api)** and **Perform requests at any time (refresh_token, offline_access)**
8. Click **Create**

### 2. Get your Consumer Key and Secret

1. Reopen your app from **Manage External Client Apps**
2. Go to the **Settings** tab → **OAuth Settings** → click **Consumer Key and Secret**
3. Copy both values

### 3. Set the refresh token policy

1. In the **Policies** tab, click **Edit**
2. Set **Refresh token is valid until revoked**
3. Click **Save**

### 4. Connect in Rebel

1. Open **Settings → Connectors**
2. Find **Salesforce** and enter your **Consumer Key**, **Consumer Secret** and **Account Email**
3. Click **Set up with Rebel**
4. Sign in to your Salesforce account in the browser
5. Authorize Rebel to access your CRM

> **Sandbox accounts**: Rebel supports Salesforce sandboxes. Select the sandbox environment option during setup.

> **Permissions**: If you see "Insufficient Privileges" when viewing keys, your profile needs the "View all External Client Apps" permission. Non-admin users may need their admin to set the app's "Permitted Users" to "All users may self-authorize".


## Tips

- **Natural language queries**: Ask "show opportunities closing this quarter" or "find contacts at Acme"
- **Complex filters**: Rebel handles sophisticated queries naturally — just describe what you need
- **Sandbox testing**: Connect a sandbox instance to test workflows before running them against production
- **More than one org** — Rebel uses one Salesforce account at a time. Disconnecting it in chat can leave another account first in the list. Settings may still show the last sign-in, and Rebel may show a notice when you switch. To switch orgs, sign in to the one you want and check the current address as described under **Delete a record**.


## See Also

- [MCP-tools-and-other-knowledge-sources](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md) — overview of all connectors
