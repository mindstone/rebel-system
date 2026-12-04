---
description: "How to set up cloud continuity so Rebel works on your phone, tablet, or browser — step-by-step setup, pairing, privacy, limitations, and troubleshooting"
last_updated: "2026-12-03"
---

# Cloud Continuity: Use Rebel on Your Phone, Tablet, or Browser

Rebel is desktop-first. With Cloud Continuity off, your conversations, files, settings, and credentials stay on your device. Cloud Continuity copies the data and credentials Rebel needs to a cloud machine so you can pick up where you left off on your phone, tablet, or any browser.

Your desktop Rebel still stays in charge. Cloud continuity simply gives you a reliable way to continue in the mobile app or a browser when you're not sitting at your computer.

> **Note:** Cloud continuity and the mobile app are currently in **beta**. They work well, but you may still hit the occasional rough edge.

## See also

- [Self-Managed Cloud Setup (BYOK)](rebel://library/rebel-system%2Fhelp-for-humans%2Fself-managed-cloud-setup.md) — Step-by-step Fly.io setup if you want the cloud instance on your own account
- [Using Rebel on Multiple Devices](library://rebel-system/help-for-humans/using-rebel-on-multiple-devices.md) — What syncs across desktops, web, and mobile
- [Settings and Configuration](library://rebel-system/help-for-humans/settings-and-configuration.md) — Full settings reference
- [Troubleshooting](library://rebel-system/help-for-humans/troubleshooting.md) — General troubleshooting guide


---

## What Cloud Continuity Does

When you enable cloud continuity, Rebel keeps a secure cloud copy of the Rebel data needed to keep your devices in sync. This means:

- **Phone and tablet**: Open the Rebel mobile app and continue working away from your desk
- **Browser**: Open your cloud address in a browser and carry on there too
- **Work already running**: A reply or job can continue in your cloud when you quit Rebel, your computer sleeps or its connection drops. If it needs your computer or cannot confirm it has your latest files, it waits and says why. Approvals left waiting on the old run cannot fire later after the cloud has taken over.
- **Meetings**: If your computer drops off during a meeting, your cloud can take over the live work and captions, usually within about a minute. This needs an up-to-date cloud and Cloud continuity; it does not turn a local microphone recording into a cloud recording.
- **Scheduled automations**: each runs on **This computer** or **My cloud**. With your cloud up to date, it can run This computer automations while your computer sleeps, and My cloud ones run there so your computer does less. During a cloud outage they wait and run when it's back, if there's still time. Chat on web or phone puts new automations in your cloud. See [Automations](library://rebel-system/help-for-humans/automations.md) for the details.
- **Desktop stays in charge**: Your desktop app is still the main control point, but cloud continuity keeps a synced copy available elsewhere

Your desktop keeps a local copy. Cloud continuity adds a cloud copy so your conversations, Actions, files, and related Rebel state can continue across devices. File edits and deletions sync both ways: a file deleted on your phone, on the web or by Rebel in your cloud stays deleted on your laptop when it next syncs, and the other way round. If that file was also edited elsewhere, Rebel keeps the difference for review. Some credentials also sync so your cloud instance can work on your behalf. See **Privacy and Data** below for the details that matter.

If Rebel can't confirm a deletion — for example, because your cloud's storage changed or your cloud hasn't updated yet — it puts the file back rather than risk losing it.

Rebel can also [check back on a conversation later](rebel://library/rebel-system%2Fhelp-for-humans%2Forganising-conversations.md#when-rebel-checks-back-later), even with your computer closed; that guide explains the hourglass and what happens to check-backs when you forget, remove or switch your cloud.


---

## Before You Begin

You need:

- The **Rebel desktop app**
- An **internet connection**
- A decision between the two options shown in Cloud Sync:
  - **Only this computer**
  - **Cloud continuity**

If you choose **Cloud continuity**, you can then use either:

| Option shown in Settings | Choose this if... |
|------|-------------------|
| **Mindstone Cloud** | You want Rebel to handle the infrastructure. Mindstone holds the cloud copy and never looks at it. |
| **Use your own cloud provider** | You want the copy on a machine 100% under your control. Mindstone does not get it. |

If you connect a server manually, Rebel can copy data and credentials to it but cannot verify who operates that machine. Check with whoever gave you its address before connecting.

### Already have a Mindstone Cloud?

Then there's nothing to set up. When you sign in to Rebel on another computer, it finds your Mindstone Cloud by itself. If another computer is already your main computer, Rebel says so and lets you choose, as in [Switching your main computer](#switching-your-main-computer). If none is, this computer becomes your main computer, connects and tells you so with a short notice. Its new chats can then carry on in the cloud when that computer sleeps, older chats follow when you next use them, and your Library joins the cloud's without replacing anything. Where a file is different on the two, Rebel keeps both: the cloud's version keeps the name and this computer's sits beside it as "(this computer's copy)".

This happens only on a computer that has never made a choice here. If you picked **Only this computer** on it, it stays that way. Rebel never creates a cloud for you, and a cloud you run yourself is never connected automatically.

### Switching your main computer

One computer at a time is your **main computer**: the one your Rebel cloud runs from. It keeps your Library in sync with your cloud and supplies your saved keys. The first computer you connect becomes your main computer. On another computer, Rebel says so and offers **Use Rebel on the web** or **Make this my main computer**. Choose **Make this my main computer** if that's where you now work. Your chats and files stay where they are, and from then on your cloud takes its saved keys (the sign-ins and API keys your services use) from the new computer, keeping the ones it has until the new computer has one, so add any you need there. The old computer then stops syncing its Library, without deleting anything in it, and shows the same notice: there you can use Rebel on the web in your browser, or switch back the same way.


---

## Setting It Up

### Step 1: Choose your mode

Go to **Settings → Workspace → Cloud sync**.

You'll see two options:

- **Only this computer** — Chats stay on this computer and pause when it sleeps
- **Cloud continuity** — Chats can carry on in your cloud when this computer sleeps

Select **Cloud continuity**.

### Step 2: Choose how you want it hosted

#### Option A: Mindstone Cloud

This is the simplest route.

1. Stay on **Cloud continuity**
2. In the **Mindstone Cloud** section, choose a region if needed
3. Click **Enable Mindstone Cloud**
4. Wait for setup to finish
5. You should see a healthy connected status

Mindstone Cloud is the “please just sort it” button. Reasonable choice.

#### Option B: Use your own cloud provider

Choose this if you want the cloud instance on your own Fly.io account. You'll handle billing and updates; Mindstone never touches the machine.

> **Currently supported:** Fly.io. Support for additional providers may come later.

1. Stay on **Cloud continuity**
2. Click **Use your own cloud provider instead**
3. Follow the Fly.io prompts Rebel gives you
4. Wait for the connection check to complete

For the full Fly.io walkthrough — creating an account, adding billing, generating a token, the SSO-org edge case, keeping your cloud instance up to date, and cleaning up when you're done — see [Self-Managed Cloud Setup (BYOK)](rebel://library/rebel-system%2Fhelp-for-humans%2Fself-managed-cloud-setup.md).

Rebel checks the connection as it goes and tells you what to fix if anything is off.

### Step 3: Verify the Connection

Once connected, you should see:

- A green **Connected** indicator
- The active cloud provider
- Connection details and troubleshooting info if needed


---

## Connect your cloud to your private network (Tailscale)

If you use Tailscale to connect your own devices and services, your Rebel cloud can join that network as its own device. The AI can then reach those devices and services by name when it runs commands or uses your connectors from your cloud, even if they aren't on the public internet. Your network's access rules still apply; you or your network administrator manage those in Tailscale.

You need a Rebel cloud set up first, and a Tailscale account for the network you want it to join. If you don't see **Private network** in Settings, your cloud hasn't updated to a version that has it yet; it appears once your cloud updates.

1. In the desktop app, go to **Settings → Workspace → Private network**.
2. Turn on the **Tailscale** switch.
3. If Rebel asks you to sign in, click **Sign in to Tailscale** and finish signing in in your browser, using the account for your network. Rebel updates the status by itself.
4. If Rebel says it's waiting for your network administrator, your network needs each new device approved. If you manage the network, click **Open Tailscale** and approve the device there; otherwise ask your network administrator. Rebel connects as soon as it's approved.

When connected, the section says **Connected to** followed by your network's name, or **Connected to Tailscale.** The cloud stays joined across restarts and updates; if Tailscale needs you to sign in again, Rebel says so here.

To disconnect, turn the switch off. This keeps your Tailscale sign-in for next time. To unlink the cloud from your network for good, remove its device in Tailscale's admin page.

If you connected Rebel to a cloud running on your own server, the section may say **Private network isn't available for this Rebel setup yet.** That server doesn't support the connection yet; nothing else about your cloud is affected.

---

## Using Rebel in a Browser

Once cloud continuity is connected on desktop:

1. Go to **Settings → Workspace → Cloud sync**
2. Scroll to **Continue on mobile**
3. Copy the **Server URL** shown below the QR code
4. Open that address in any web browser
5. If the page asks for a token, paste the same token shown on that screen

You should see your synced conversations and Actions. You can also [review conflicting file copies](#file-conflict-resolution) from **Actions**. Chief of Staff's weekly review of your Actions appears there too, under **This week's review**. Use the desktop app for workspace setup and Space management.

If the page loads but shows nothing, refresh once and give desktop a moment to finish syncing.


---

## Getting the Mobile App

The Rebel mobile app is currently in **closed beta**. There's no public App Store or Google Play listing yet.

To get it on your phone:

1. Contact Mindstone at **hello@mindstone.com** and ask to join the mobile beta
2. You'll be invited to **TestFlight** (iPhone / iPad) or **Google Play Internal testing** (Android)
3. Follow the email invitation to install the app

Once it's installed, the in-app setup screen walks you through pairing (covered in the next section).

There's no public App Store or Google Play listing yet, so beta access currently happens by invite. This process is expected to simplify once the app exits beta.

### Platform Requirements

- **iPhone and iPad**: iOS 15 or newer (the home-screen voice widget requires iOS 17)
- **Android**: supported in the closed beta via Google Play Internal testing

---

## Set Up Your Phone or Tablet

Once cloud continuity is active on your desktop, you can pair the Rebel mobile app.

### Using the QR Code (Easiest)

1. On your desktop, go to **Settings → Workspace → Cloud sync**
2. Scroll down to **Continue on mobile**
3. Open the **Rebel app** on your phone or tablet
4. Tap **Scan QR code** in the app's setup screen
5. Point your camera at the QR code on screen
6. Your device connects automatically

### Manual Setup

If scanning doesn't work (or you prefer typing):

1. On your desktop, go to **Settings → Workspace → Cloud sync** → **Continue on mobile**
2. Copy the **Server URL** and **Token** shown below the QR code
3. On your phone or tablet, open the Rebel app and choose **Manual setup**
4. Paste the URL and token
5. Tap **Connect**

Tablet setup is the same process. Just with a larger screen and, one hopes, better posture.


---

## What Works on Mobile and Browser

| Feature | Mobile / Browser | Desktop |
|---------|:------:|:-------:|
| View synced conversations | Yes | Yes |
| Continue conversations | Yes | Yes |
| Start a new conversation | Yes | Yes |
| Type and send messages | Yes | Yes |
| Actions | Yes | Yes |
| Actions Board | Yes | Yes |
| Connected tools (Google, Slack, etc.) | Cloud-synced tools | Yes |
| Voice input | Yes | Yes |
| Full settings management | No | Yes |
| Browse and search Library files | Yes | Yes |
| Read and post to a shared Space's board | Yes | Yes |

**Actions:** Desktop, web and phone offer a **List / Board** switch, remembered on each device. Board shows **Needs you**, **Up Next**, **In progress** and the newest **Done** Actions, with their **Activity** kept. Choose **See all in List** for the full Done list. See [Actions](rebel://library/rebel-system%2Fhelp-for-humans%2Factions.md#viewing-and-executing).

**Connected tools on mobile:** Your desktop connections are synced to your cloud instance, so Rebel on mobile can use the same connected services without making you set them up again.

**Summary of the work:** After an answer involving research or actions, a summary card shows what Rebel did and delivered, just as on your computer. Tap **See the work** to inspect the recorded steps. Stopped work says **Work stopped** and keeps the steps so far; plain replies have no card.

**Exploring views:** In the browser, click or tap a chart bar, point, slice or table row to see its value, then choose a suggested question to ask Rebel about it. Amount flow views offer the same questions on phone and web. In a table you can change, clicking a row opens it for editing instead; use its **Ask Rebel** button to ask about it. Shared views let you inspect values only.

**Changing views:** Outlines, timelines and tables in a conversation change on your phone and in the browser the same way as on your computer: tap an item and change it. Changes apply as you leave a field, and **Undo my last change** puts them back. An outline that mirrors a document or folder sends each change to that source instead, and shows it once accepted.

**Drafts and pages:** Email drafts and custom pages Rebel makes appear in the conversation on your phone and on the web, as they do on your computer, rather than as a text summary. Review them there, then press **Send** or **Submit** when you're ready.

**Finding files:** Open **Files** and search by filename; matches from your Spaces come first. Below search, choose a Space or **Browse all files**. Use Back to return the way you came. Wide document tables scroll sideways.

**Space boards:** Open **Board** at the top of a shared Space's files to read what everyone has posted, reply in threads, add pictures and see your Rebel's private catch-up. See [The Space board](spaces.md#the-space-board).

**Approvals:** Tool, file and memory requests can be answered from your phone or browser. For work still running on your computer, the answer goes back there; if it is asleep, it waits. A phone notification for a waiting save can offer **Save** and **Skip** without opening the app.

**iOS voice widget:** Add the Rebel widget to your iPhone home screen to start voice recordings with a single tap, without opening the app first.


---

## Which Conversations Show Up On Mobile?

Every conversation record syncs to the configured Cloud Continuity host, including conversations you mark done. Mobile and browser may organise or filter that list differently from desktop, and older conversations can show trimmed tool output or images to keep those surfaces responsive.

If a conversation seems missing, check the current filter, pull to refresh, and make sure the desktop that last changed it has connected long enough to finish syncing. Pinning keeps a conversation easy to find; it no longer decides whether that conversation belongs in the cloud copy.

### Recording Meetings From Your Phone

Basic meeting recording works on mobile — start a recording from the app, and Rebel captures the audio in chunks and uploads it for transcription. Expect a recording to produce around 250-300 MB of data per two-hour meeting, so prefer Wi-Fi when you can.

While recording on your phone, tap **Show board** to see the live board first, with every non-empty column and every card in full, including people's edits. **From the notes** follows with every decision, action and question from the meeting notes that isn't already on the board. If there's no board or it's empty, you'll see just those items from the notes. You can also ask Rebel on your phone or in the browser what has been said so far in a phone or watch recording.

To edit live meeting board notes, open the meeting conversation on phone or web. While the guest link is open, **Guests can edit** also works from phone or web, even when Rebel on your computer is closed or disconnected. Choosing a board type, sharing it or showing it in the call still needs Rebel open and connected on your computer. See [Live meeting board](rebel://library/rebel-system%2Fhelp-for-humans%2Fmeetings-and-notetaker.md#live-meeting-board). Use the meeting notetaker for its spoken answers and interactive avatar.

### Record from your watch

Rebel's watch app has two buttons: **Record meeting** and **Talk to Rebel**. Record meeting sends the recording for notes afterwards. Talk to Rebel starts a new conversation from what you say, ready to continue on your phone or computer. The watch does not display replies. If it cannot send yet, it keeps the recording and tries again.

- **Apple Watch** — Sign in to Rebel on your iPhone first. In the iPhone's **Watch** app, find Rebel under **Available Apps** and choose **Install**.
- **Wear OS** — Sign in to Rebel on your Android phone first, then install Rebel from the **Play Store** on your watch.

### Voice Input On Mobile

Voice input on mobile is **buffered, not live-streamed** — the app records your clip, transcribes it, then fills in your message for review before sending. It's a couple of seconds slower than desktop voice, but it works offline: recordings are held locally and transcribed when you reconnect.

If you've downloaded the optional on-device speech model (about 430 MB, offered in-app), transcription can run locally on your phone without sending audio to the cloud.

### Mindstone plans on mobile

On a **Mindstone-managed plan**, turns you send or record from your phone — including voice messages — are served through Rebel's cloud. If something genuinely fails, Rebel says so and lets you try again. You won't sit in silence waiting for a response, and you won't see a spurious "conversation deleted" message for a turn that simply didn't complete.


---

## File Conflict Resolution

If a file changes in two places before those changes sync, Rebel keeps both copies in your cloud and puts them in one review list. You can answer from your laptop, phone or the web; you do not need to wake your laptop just to choose.

- **On your phone or the web:** open the **Actions** tab, where Rebel lists things needing your attention, and look for **Files that need your choice**.
- **On your laptop:** choose **Review conflicts** in the file-conflict notice. For a shared Space, you can also open **Settings → Workspace → Spaces → Sync details**.

Preview the copies, then choose which to keep:

- **Use your laptop's copy** or **Use the copy in your cloud** — use that version for the file. Shared Spaces name the copies instead, such as **Rebel's copy** and **The copy in Google Drive**.
- **Keep both** — keep both versions as separate files. The choice shows the other file's name when available.
- **When only one place has the file** — the row says where it is, such as **Only on this computer** or **Only in the Space**, and the choice that would remove it reads **Delete from …**. Rebel asks before deleting the only copy: choose **Delete it** to go ahead, or **Cancel**.
- **Merge…**, when offered on your laptop — ask Rebel to combine the copies, review or edit the proposal, then choose **Use merged copy**. This option is not offered on phone or web.

Choosing a version saves your answer; it does not always change the file immediately. For a laptop file, the message depends on where you view the list:

- On your phone or the web: **Saved. It applies next time your laptop is on.**
- On your laptop: **Saved. This laptop applies it within a few minutes.**

For a shared Space, it may say **Saved. It applies when Rebel can reach your Space again.**

The copy you chose stays named in the list while it waits. If approval is needed, it says **Saved, waiting for approval**.

Both copies are kept while you decide. If the file changes again before your answer can be applied, Rebel asks you to choose again rather than overwrite the newer change. If another device has already settled it, the list tells you so.


---

## Frequently Asked Questions

### Do I need to keep my desktop open for mobile and browser to work?

No. Once cloud continuity is set up, the cloud server runs independently. Your phone and browser connect to that server, not directly to your desktop. Changes made on desktop sync when that desktop is running and connected.

### Can I use the same setup on both my phone and tablet?

Yes. Pair each device separately using the QR code or manual setup. They all connect to the same cloud server.

### Why is a conversation missing on mobile or in the browser?

Cloud continuity does not behave like “mirror every desktop thing instantly forever.” If something is missing:

- Make sure cloud continuity is enabled on desktop
- Give desktop a moment to sync
- Refresh the mobile app or browser view

If it still does not appear, open that conversation on desktop first and try again.

### What do "Server URL" and "Token" actually mean?

The **Server URL** is the web address of your cloud connection — like a website address for your personal Rebel server. The **Token** is a private code that proves this connection belongs to you, like a password. Don't share it.

### Do I need to pair my devices again after using Reconnect this computer?

Possibly. A phone or computer that was set up with the other key will need pairing again: scan the QR code again or re-enter the token. One set up from this computer keeps working.

### Why didn't my phone buzz when Rebel needed approval?

Push notifications to your phone are intentionally skipped when another device is already connected and active — that way you don't get pinged in three places at once.

In practice: if you have your laptop open with Rebel running, or a browser tab with your cloud URL open somewhere, the phone stays quiet. Close the other device (or put your laptop to sleep) and the next approval will reach your phone.

Push notifications today cover approvals, "Ask Rebel a question" moments, and turn completion/errors — not every workspace event.

### A desktop conversation still isn't on my phone

All conversation records sync automatically, but propagation can take up to a minute. Check the current filter, pull to refresh on mobile, or give it 60 seconds and try again.

### Does the mobile app store my conversations on the phone itself?

Your ten most recent conversations are cached on the phone so you can read them offline. Everything else is fetched from the cloud when you open it. If you sign out or uninstall the app, the cache is cleared.

### Is there a passcode or Face ID lock inside the Rebel app?

Not today. The app relies on your phone's own lock screen (passcode, Face ID, fingerprint). If someone has your unlocked phone, they can open Rebel. A dedicated in-app lock is on the list of things to add.


---

## Troubleshooting

### "Couldn't connect", "Couldn't pair Rebel" or "Server is waking up or unreachable"

- **Check your internet connection** on both desktop and the device you're trying to use
- **Verify the server URL** is correct (no typos, includes `https://`)
- If you're using **your own cloud provider**, make sure that cloud instance is still running and reachable from the internet

### Public access problem (use-your-own-provider setups)

If Rebel says your cloud instance is not publicly reachable:

1. Go to **Settings → Workspace → Cloud sync**
2. Read the warning shown there carefully
3. Follow the repair action Rebel offers
4. Wait for the status to return to healthy before trying mobile or browser again

Without public access, your phone and browser have nothing to connect to. Rude but technically consistent.

### Authentication failed

If the connection says "Authentication failed":

1. Go to **Settings → Workspace → Cloud sync**
2. Look for the repair option in the warning banner
3. Repair the access token
4. If Rebel warns about replacing the existing token, continue only if you're happy to re-pair any other devices afterward

### Connection drops or reconnects frequently

This is usually temporary. Rebel automatically reconnects when the connection drops. If it keeps happening:

- Check that your internet connection is stable
- Click **Troubleshooting** in Cloud settings to see detailed connection information
- If you're using **your own cloud provider**, check that the instance has not been stopped or run out of resources

### If your company manages network access

Some organisations only allow connections from approved networks or over VPN.

If the desktop connects but your phone or browser does not:

- Connect to your company VPN if your IT team requires it
- Try again from a different network (e.g. your phone's mobile data instead of office Wi-Fi)
- Send your IT team the server URL and the exact error message you see

You should not need to set up SSH or tunnelling yourself unless your IT team has specifically asked you to.

### Mobile app won't scan the QR code

- Make sure the Rebel mobile app has camera permission
- Try increasing your screen brightness
- Use the **Manual setup** option instead (copy the URL and token from desktop)

### Everything looks connected but nothing syncs

- Give it a minute — the first sync can take a moment
- Refresh the mobile app or browser view
- Open the missing conversation on desktop and let it sync again
- Try pulling down to refresh on mobile

### The browser or phone says "Your files haven't arrived yet"

Your new cloud is still waiting for its first copy of your Library from your computer. Rebel on your computer sends it by itself, and if a try fails it tries again, waiting a little longer each time. Keep Rebel open on your computer; the files show up on their own, with no need to refresh. If your computer's Cloud settings say **Needs attention**, open them there to see what it needs from you.

### The cloud icon says some Library files aren't syncing

Your cloud copy couldn't read some files in your Library, or couldn't open a shortcut there, so those files aren't syncing with this computer. Click the cloud icon to see which ones (up to 20, and how many more). Nothing was deleted: your computer keeps its copies, and Rebel tries again by itself at its next sync.

### Blank screen after sync

A rare re-sync freeze that left the window blank has been fixed — Rebel now reloads automatically instead of leaving you stuck on an empty screen.


---

## Good To Know (Current Limitations)

A few honest caveats while cloud continuity and mobile are still in beta:

- **Not the full desktop interface.** Cloud Continuity copies every conversation record to the configured host, but mobile and browser deliberately expose a smaller set of desktop features. See [Which Conversations Show Up On Mobile?](#which-conversations-show-up-on-mobile) above.
- **Not live sharing.** If you're typing on desktop right now, your phone won't see the reply stream in real time. Desktop turns sync when they finish. Mobile-initiated turns run on the cloud and stream live to your phone. One device at a time is the relaxed norm.
- **Your cloud instance is a single machine.** It's not replicated across a fleet. If the underlying cloud instance is lost, the cloud copy of your synced data goes with it — but your desktop still has everything. For retention and backup specifics, contact Mindstone (`hello@mindstone.com`) for Mindstone Cloud instances, or your cloud provider for self-managed ones.
- **Sync isn't instantaneous.** Changes typically propagate in under a minute, but there's a short delay. Pull to refresh on mobile if something seems missing.
- **Mobile is thinner than desktop.** Full settings, Space management, connector setup and the meeting notetaker's admin controls live on the desktop. Files can be browsed and searched on phone and web, and live board notes can be edited there.
- **Historical conversation detail is trimmed on mobile.** For older conversations pulled from the cloud, very long tool outputs and large images may be truncated to keep mobile snappy. Currently active conversations show full fidelity.
- **No in-app lock screen.** The app relies on your phone's own unlock (passcode, Face ID, fingerprint).


---

## How It Works (The Short Version)

Your desktop Rebel is still the main local app. When cloud continuity is on, Rebel runs a small always-on service in the cloud that holds a synced copy of the data your phone, tablet, and browser need.

The connection uses a secure, encrypted channel (HTTPS and secure WebSocket). Your cloud instance can also receive the credentials it needs to run AI tasks and connected tools on your behalf.

### Cloud capacity (storage vs speed)

Rebel shows you how your cloud capacity is split between **storage** (your saved data — conversations, files, notes) and **speed** (active compute keeping things responsive). A storage meter in the Cloud Sync panel shows how much of your capacity is used by stored data versus what's running right now. This makes it easy to see at a glance whether you're approaching the limits of what your cloud instance can hold.

Desktop pushes updates to the cloud through a reliable queue — so if your internet blinks, nothing is lost, it just catches up when the connection returns. Mobile and browser talk to the same cloud service directly.

If you disconnect cloud continuity, everything on your desktop stays exactly as it was. The cloud copy is simply no longer updated.

For a deeper explainer with diagrams, ask Rebel for the "Cloud Continuity and Mobile" tutorial.


---

## Privacy and Data

When cloud continuity is active, Rebel keeps cloud copies so mobile and browser access can work reliably.

- **What moves to the cloud** — Every conversation record, settings, workspace files (including memory notes), search index, Actions, automations, and the tokens your connected tools need.
- **What stays only on your desktop** — Local voice models, system-level permissions, and the app's device-specific UI state.
- **Each cloud instance is single-user.** It is a dedicated instance, not a shared pool. One tenant per cloud machine.
- **Credentials in desktop-only mode** — Connector tokens and provider keys stay on your computer.
- **Credentials in cloud mode** — The credentials your cloud instance needs are relayed to it so it can run conversations, voice, and connected tools on your behalf. They're sent over an encrypted channel and stored on the cloud instance's encrypted volume.
- **Your own provider** — The content and credential copy is on a machine 100% under your control. Mindstone does not get it.
- **Mindstone Cloud** — Mindstone holds the content and credential copy and never looks at it.
- **Manual connection** — Rebel cannot verify who operates a manually configured machine, so only connect one you trust.
- **Training** — Mindstone does not use your data to train models, and Rebel's default AI providers say API data is not used for model training.
- **Push notifications** — Mobile notifications can include limited preview text such as titles or status labels, but not full conversation content. If another device is actively connected (e.g. your laptop is open), mobile notifications are suppressed to avoid duplicate pings.
- **Device permissions on mobile** — The app asks for microphone (voice), camera (for QR scanning and optional photo attachments), and photos/files (for attachments). You can revoke any of these at any time in your phone's settings.
- **On-device data** — The mobile app stores your connection credentials in the phone's secure keystore (iOS Keychain / Android Keystore), and caches your ten most recent conversations in app-private storage for offline reading.
- **If you disconnect** — Rebel returns to desktop-only local processing. Your desktop data remains untouched.
- **Retention** — The last synced cloud copy remains on your cloud instance until that instance is deleted. For Mindstone-managed instances, contact `hello@mindstone.com` for retention details. For self-managed instances, your own cloud provider's policies apply.

For full details, see the [Privacy Policy](library://rebel-system/help-for-humans/Rebel-privacy-policy.md).


---

## Offline Use

The mobile app works even when you lose your internet connection:

- **Text messages queue automatically** — type and send as normal. Messages are held locally and delivered as soon as you reconnect.
- **Voice clips queue too** — record now, transcribe and send when you're back online.
- **Your ten most recent conversations are cached** — available for offline reading, with the oldest rotating out as newer ones come in.
- **Queued messages show indicators** — you'll see a visual marker on messages that haven't been sent yet, so you always know what's pending.
- **Failed sends are surfaced clearly** — if something can't be delivered, you'll see a clear notification. Nothing gets silently lost.

Once you're back online, everything catches up automatically.

What offline mode **can't** do: start an agent turn (Rebel needs the cloud to think) or browse conversations outside your cached ten. You'll see a graceful "back online and I'll catch up" state when the connection returns.

---

## Disconnecting

If you want to turn off cloud continuity:

1. Go to **Settings → Workspace → Cloud sync**
2. Switch back to **Only this computer**
3. Confirm the change

Your desktop data is unaffected. The cloud instance keeps the last synced copy until that instance is deleted, but it will stop receiving new updates.

### If the cloud can't confirm it removed your keys

Turning cloud continuity off also tries to remove the saved service keys this computer shared with the cloud through Rebel, if it shared any. Other keys and sign-ins, like your AI provider key or your connectors' sign-ins, aren't removed this way. Your desktop always forgets the cloud straight away, whether or not the cloud answers. If the cloud can't confirm the removal (it's offline, or you're signed out), Rebel says so in a notice after forgetting:

- **Rebel keeps trying** — for Mindstone Cloud, when the removal was recorded, Rebel keeps asking the cloud to remove the keys in the background whenever you're signed in, until it confirms. You don't need to reconnect. The notice goes once the keys are removed.
- **The keys may still be there** — otherwise (for example your own cloud), any keys or sign-ins this computer copied to that cloud can stay there. If you no longer use that cloud, delete it and its stored data, or ask whoever set it up to. For Mindstone Cloud, sign in and choose **Destroy it** on the **Your Mindstone Cloud is still running** card.

The notice says which of the two applies.

If forgetting fails on this computer itself, the connection stays and Rebel tells you to restart Rebel and try again.
