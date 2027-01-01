---
description: "How to set up cloud continuity so Rebel works on your phone, tablet, or browser — step-by-step setup, pairing, privacy, limitations, and troubleshooting"
last_updated: "2026-12-28"
---

# Cloud Continuity: Use Rebel on Your Phone, Tablet, or Browser

Rebel is desktop-first. With Cloud Continuity off, your conversations, files, settings, and credentials stay on your device. Cloud Continuity copies the data and credentials Rebel needs to a cloud machine so you can pick up where you left off on your phone, tablet, or any browser.

Your desktop Rebel still stays in charge. Cloud continuity simply gives you a reliable way to continue in the mobile app or a browser when you're not sitting at your computer.

> **Note:** Cloud continuity and the mobile app are currently in **beta**. They work well, but you may still hit the occasional rough edge.

## See also

- [Self-Managed Cloud Setup (BYOK)](rebel://library/rebel-system%2Fhelp-for-humans%2Fself-managed-cloud-setup.md) — Step-by-step Fly.io setup if you want the cloud instance on your own account
- [Your Cloud on Your Own Server](rebel://library/rebel-system%2Fhelp-for-humans%2Fown-server-cloud.md) — Run your cloud on a Debian or Ubuntu server you rent or own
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
- **Scheduled automations**: each runs on **Computer only**, **Computer first** or **Cloud only**. With your cloud up to date, it runs Computer first automations while your computer sleeps, never runs Computer only ones, and runs Cloud only ones there so your computer does less. During a cloud outage, Computer first and Cloud only automations wait and run when it's back, if there's still time; Computer only ones carry on running on your computer. Chat on web or phone puts new automations in your cloud. See [Automations](library://rebel-system/help-for-humans/automations.md) for the details.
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

If your company turns off cloud continuity for you, Rebel tells you so in Base's **List** and keeps working on this computer, as if you had picked **Only this computer**. Nothing on this computer is lost. In Cloud settings, **Cloud continuity** shows **Off**. Choose **Cloud continuity** there to see why; if your company lets you use it again, the card shows **Turn on Mindstone Cloud**. If your own plan no longer includes cloud continuity, Rebel does the same and says cloud continuity is off for this account. A cloud that is simply off, and that you can still use, just says it's turned off. When you turn your cloud back on, this computer becomes your main computer, unless another of your computers saved to the cloud in the meantime.

### Switching your main computer

One computer at a time is your **main computer**: the one your Rebel cloud runs from. It keeps your Library in sync with your cloud and supplies your saved keys. The first computer you connect becomes your main computer. On another computer, Rebel says so and offers **Use Rebel on the web** or **Make this my main computer**. Choose **Make this my main computer** if that's where you now work. Your chats and files stay where they are, and from then on your cloud takes its saved keys (the sign-ins and API keys your services use) from the new computer, keeping the ones it has until the new computer has one, so add any you need there. The old computer then stops syncing its Library, without deleting anything in it, and shows the same notice: there you can use Rebel on the web in your browser, or switch back the same way.

Connections your cloud runs use the sign-ins from your main computer. If you choose **Sign in again** for one of them on another computer, Rebel asks you to sign in on your main computer instead, with **Open Cloud settings** if you'd rather make this computer your main one.


---

### Changing your Library folder

When your cloud is connected and you pick a new **Library folder** in **Settings → Workspace**, Rebel first syncs your current Library one last time, so nothing you changed there is left behind. If a file is still waiting to sync, has a conflict, or can't sync under its name, Rebel keeps your current folder and names that file just below the folder path (the **Location** field), with what to do about it, such as resolving the conflict in Library or renaming the file. Then try again. If the old folder can't be reached at all (an unplugged drive, say), Rebel still changes folders and tells you it couldn't check edits made there.

If the new folder is missing files your cloud has, Rebel asks once and offers **Bring my cloud files into this folder**, which adds them and deletes nothing. Rebel never empties your cloud to match a new folder. Without a cloud, changing folders works as before.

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

Choose this if you want the cloud instance on your own Fly.io account, or on a server you rent or own. You handle the billing; Mindstone never touches the machine.

> **Currently supported:** Fly.io, and **Your own server**: any Debian or Ubuntu server with a public IP address. For the server route, see [Your Cloud on Your Own Server](rebel://library/rebel-system%2Fhelp-for-humans%2Fown-server-cloud.md).

1. Stay on **Cloud continuity**
2. Click **Use your own cloud provider instead**
3. Follow the Fly.io prompts Rebel gives you
4. Wait for the connection check to complete

For the full Fly.io walkthrough — creating an account, adding billing, generating a token, the SSO-org edge case, keeping your cloud instance up to date, and cleaning up when you're done — see [Self-Managed Cloud Setup (BYOK)](rebel://library/rebel-system%2Fhelp-for-humans%2Fself-managed-cloud-setup.md).

Rebel checks the connection as it goes and tells you what to fix if anything is off.

On a second computer, enter the same Fly.io token. Before you choose a size, Rebel looks for the cloud you already have there and, once it has checked the cloud is yours, offers **Make this my main computer** or **Use Rebel on the web**, so you don't pay for a second cloud. Making this your main computer happens in one press; if moving your work across fails part-way, the cloud stays listed with **Reconnect** so you can finish. If it finds a cloud that is stopped, it asks before starting it to check, and if it turns out not to be yours, Rebel tries to stop it again and tells you when it may still be running. If it finds a cloud it couldn't check, it names it: try again first, and if that doesn't help, update that cloud from the computer that uses it, or choose **Set up a new cloud**.

If your cloud already runs on your own server, you can move it to your own Fly.io account from **Settings → Workspace → Cloud sync** → **Move your cloud**. Rebel pauses the old cloud while it copies everything, checks the whole copy, switches this computer over and only then removes its software and data from the old server; if anything fails before the switch, it undoes the move and starts the old cloud again. See [Moving to your own Fly.io account](rebel://library/rebel-system%2Fhelp-for-humans%2Fown-server-cloud.md#moving-to-your-own-flyio-account).

If you connect your own server by entering its address and token, add its **Repair key** to let Rebel run repair commands there. If someone else set up the server, ask them for its repair key. Leave the field blank if you use another setup or just want to connect and run checks.

Pressing **Connect** also copies your connector sign-ins and saved service keys to that server, so Gmail and the rest work on your phone and the web. No phone needed. Only connect a server you trust: whoever runs it can use what you send. If Cloud settings says **Finish connecting this cloud**, press **Connect this cloud**.

### Step 3: Verify the Connection

Once connected, you should see:

- A green **Connected** indicator
- The active cloud provider
- Connection details and troubleshooting info if needed

### Let Rebel look after your cloud

If you’d like Rebel to look into problems before you have to ask, go to **Settings → Workspace → Cloud sync**. Open **Advanced troubleshooting** and choose **Enable cloud auto-update** if it’s available. This lets Rebel install updates to the copy of Rebel running in your cloud without asking each time. While this computer is on, Rebel can start a troubleshooting chat on its own if it detects a problem that persists.

**Cloud sync** also shows who hosts your cloud. If it says **Fly.io**, turning this on may restart your cloud once for about a minute.

Look for the chat in **Conversations**. Rebel opens by telling you what went wrong and asks there if a repair needs your approval.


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

You can also ask Rebel in a conversation on your computer to connect your cloud to your private network or take it off. Signing in to Tailscale and approving the device still happen in Settings; if one is needed, Rebel says so.

If you connected Rebel to a cloud running on your own server, the section may say **Private network isn't available for this Rebel setup yet.** That server doesn't support the connection yet; nothing else about your cloud is affected.

---

## Using Rebel in a Browser

Once cloud continuity is connected on desktop:

1. Go to **Settings → Workspace → Cloud sync**
2. Under **Use Rebel on your other devices**, choose **Open in this browser**. For another browser, choose **Show code and link**, then **Copy link** and open the link there. Anyone with this link can open your workspace. Share it only with yourself.

An updated cloud opens **Home**. The previous version opens the phone pairing page. If you see that page or your cloud has no device link yet, you can connect manually. In desktop **Workspace**, open **Advanced troubleshooting** and use **Copy URL** and **Copy token**. Open the cloud URL in the browser, enter the URL and access token if prompted, then choose **Connect**. Keep the token private.

Once connected, you'll see your synced conversations and Actions. You can also [review conflicting file copies](#file-conflict-resolution) from **Actions**. With Squadron on, Chief of Staff's weekly review of your Actions appears there too, under **This week's review**. Use the desktop app for workspace setup and Space management.

If the page loads but shows nothing, refresh once and give desktop a moment to finish syncing.


---

## Getting the Mobile App

The Rebel mobile app is currently in **beta**. There's no public App Store or Google Play listing yet.

To get it on your phone:

- **iPhone / iPad:** Open the [Rebel TestFlight invitation](https://testflight.apple.com/join/EVr7NFP2) on your device to install Rebel.
- **Android:** Contact Mindstone at **hello@mindstone.com** to join Google Play Internal testing, then follow the email invitation.

Once it's installed, the in-app setup screen walks you through pairing (covered in the next section).

### Platform Requirements

- **iPhone and iPad**: iOS 15 or newer (the home-screen voice widget requires iOS 17)
- **Android**: supported in the closed beta via Google Play Internal testing

---

## Set Up Your Phone or Tablet

Once cloud continuity is active on your desktop, you can pair the Rebel mobile app.

### Using the QR Code (Easiest)

1. On your computer, go straight to **Settings → Workspace → Use Rebel on your other devices**. Older computers show **Continue on mobile**, and older phones may still use that name.
2. Choose **Show code and link** if the QR code is hidden.
3. Open Rebel on the phone and point it at the code on the computer. Allow camera access if prompted.

### Manual Setup

If your phone app predates 22 August 2026, update it or enter the details manually. You can also use manual entry if your cloud predates 22 August 2026. On current desktop, **Copy URL** and **Copy token** are under **Advanced troubleshooting** in Workspace; on older desktop, they are near the old QR code in the legacy **Continue on mobile** section. Keep the token private.

1. On your phone or tablet, open the Rebel app and choose **Enter details manually**
2. Paste your server URL into **Address** and your token into **Access token**
3. Tap **Connect**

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
| Browse and add to your **Examples** of good and bad work | Yes | Yes |
| Start and open projects | Yes | Yes |
| Remove and restore Library files and folders | Yes | Yes (Spaces too) |
| Read and post to a shared Space's board | Yes | Yes |
| Open and unstar your **Favourites** | Yes | Yes (arrange too) |
| Carry on a shared conversation and send back a reply | Yes | Yes |

**Actions:** Desktop, web and phone offer a **List / Board** switch, remembered on each device. Board shows **Needs you**, **To do** (your **Up Next** queue first), **Under way** and **Recently done** Actions, with their **Activity** kept. Choose **See all in List** for the full Done list. In **List**, a choice that is holding up other Actions stands first, as on your computer: tap it to see its answers ([Decisions](actions.md#viewing-and-executing)). On web and phone, **Needs you** also lists the questions its number counts, under **Questions**: answer one there and Rebel carries on, or tap the conversation's title to open it. Older questions stay under **Questions** on the **Actions** tab. Its number is the same one as on your computer; a dot means Rebel can't confirm it yet. For Space filtering and the Space labels shown on Actions, see [Actions](rebel://library/rebel-system%2Fhelp-for-humans%2Factions.md#viewing-and-executing). To change what goes in your Actions and **For you to know**, choose **Your guidance** at the top, see the first lines and type what to change: Rebel starts a chat, suggests the change and saves it once you agree ([What goes in your Actions](rebel://library/rebel-system%2Fhelp-for-humans%2Factions.md#what-goes-in-your-actions)).

On your phone or in your browser, open an Action to start it or assign it to a Role whose **Can act** switch is on. Look below the Role picker to see whether it can start the task automatically. If the Action already belongs to a Role that only advises, you can still press **Start** yourself. To change whether a Role can start the Actions you assign it, open **Base** on your computer, choose [Squadron](rebel://team) and use **Can act** on the Role’s card. Your Safety Rules still apply.

When Rebel has prepared its email or message, **Send** sends it as shown, as on your computer ([Sending a prepared draft](library://rebel-system/help-for-humans/actions.md#sending-a-prepared-draft)); messages that go through the desktop app, such as WhatsApp through Beeper, offer **Start** instead. Suggestions from Roles appear under **Suggested** for you to review. When a suggestion may be the same as an Action you already have, its card names that Action: open it to check, or choose **Not the same**. If background Actions are paused by the spend limit, a notice above your Actions says why and which Actions are waiting; the limit itself is changed on your main computer under **Settings › Usage** ([Actions](actions.md#to-execute-a-task)).

**Connected tools on mobile:** Your desktop connections are synced to your cloud instance, so Rebel on mobile can use the same connected services without making you set them up again.

**Model connection errors:** If a reply fails on your phone or in the browser, the error card can show the provider, saved model profile, model, and key or subscription label used for that reply. Use those details to identify the connection. To switch connections, open **Settings → Agent & Voice** on your main computer.

**Summary of the work:** After an answer involving research or actions, a summary card shows what Rebel did and delivered, just as on your computer. Tap **See the work** to inspect the recorded steps. Where available, a step shows the model and thinking level Rebel sent. If Rebel tried more than once, open **Earlier requests** on that step in the browser, or tap the level on your phone, to see the earlier tries. Stopped work says **Work stopped** and keeps the steps so far; plain replies have no card.

See [A failed step](rebel://library/rebel-system%2Fhelp-for-humans%2FRebel-interface.md#conversations) for where to find failed look-ups and steps that need your attention.

**Exploring views:** In the browser, click or tap a chart bar, point, slice or table row to see its value, then choose a suggested question to ask Rebel about it. Amount flow views offer the same questions on phone and web. In a table you can change, clicking a row opens it for editing instead; use its **Ask Rebel** button to ask about it. Shared views let you inspect values only.

**Stories:** A story Rebel made from your views pages the same way on your phone and in the browser as on your computer, and you can choose **Present** for full screen or **Show in meeting** to put the current step on screen in a call your notetaker has joined. Showing it in the call needs Rebel open and connected on your computer. See [Show a story in the meeting](rebel://library/rebel-system%2Fhelp-for-humans%2Fmeetings-and-notetaker.md#show-a-story-in-the-meeting).

**Changing views:** Outlines, timelines and tables in a conversation change on your phone and in the browser the same way as on your computer: tap an item and change it. Changes apply as you leave a field. **Undo** in the view's header puts back your last change anywhere in that view; it appears when you have a change to undo. An outline that mirrors a document or folder sends each change to that source instead, and shows it once accepted. Checklists tick the same way: tap the round box beside a row. A checklist from a file or connected source shows the progress recorded there. To update it, edit the source or ask Rebel to tick things off.

**View controls:** On your computer, on the web and on your phone, each view has one header with **Undo** when available, **Share** when available, **Full screen** and a **⋯** menu (**View actions**). **Share** opens the conversation's sharing options, where you choose what the link includes: the latest result or the whole conversation. An existing link keeps what it shares; a new link made on your phone shares the whole conversation, messages included. A saved App uses its own sharing action. On phone, an existing link shows what it shares and who can view or edit before **Open share options** opens your phone's sharing options.

**Taking a view with you:** Open **⋯** for **Copy as picture**, **Save as PDF**, or **Download the data (CSV)** when the view has data in rows. Only supported actions appear. The PDF is a one-page picture of the view; its text isn't selectable. On iOS, file exports open the share sheet, where you can choose **Save to Files** or another destination. On Android, pick a folder to save the file. On your computer, a meeting board holds these exports in its existing **App actions** menu.

**Drafts and pages:** Email drafts and custom pages Rebel makes appear in the conversation on your phone and on the web, as they do on your computer, rather than as a text summary. Review them there, then press **Send** or **Submit** when you're ready. **Send** sends straight from the card, as it does on your computer.

**Finding files:** Open **Files** and search by filename; matches from your Spaces come first. Below search, choose a Space or **Browse all files**. Use Back to return the way you came. Wide document tables scroll sideways.

**Opening apps:** An app built to read your connected accounts can fetch fresh data on your phone or in the browser. In an app opened as a file, a bell near **Close** lets you answer waiting approvals without closing it. The same card also waits under **Needs your OK** in the **Actions** tab on your phone and on the **Approvals** page in the browser. See [Apps](rebel://library/rebel-system%2Fhelp-for-humans%2Fapps.md#keep-it-current).

**Projects:** **New project** and **Open project** on Actions and Calendar work on your phone and in the browser as on your computer. See [Projects](projects.md).

**Actions, people and files in a document:** On your phone and in the browser, a link to one of them at the start of a list line shows as a row. In a document you can save, you can tick off your own Actions there. The desktop app doesn't show these rows in documents yet. See [Tick an Action in a document](actions.md#tick-an-action-in-a-document).

**Meeting coach:** In the browser, Calendar lets you choose a live coach for an upcoming meeting, as on your computer. Coaching itself runs while Rebel is open on your computer. See [Choose a coach for a meeting](meetings-and-notetaker.md#choose-a-coach-for-a-meeting).

**Word, Excel and PowerPoint files:** Open one in **Files** to read it and add comments. Your own comments appear on your computer, phone and the browser. See [Word, Excel and PowerPoint files](library://rebel-system/help-for-humans/reply-comment-annotations.md#word-excel-and-powerpoint-files).

**Removing files:** Choose **Remove** on a file or folder in **Files**. The message offers **Undo**, and **Removed from Rebel** lists what you can restore. Your computer's Library follows. Spaces are removed on your computer. See [Remove and restore Library items](rebel://library/rebel-system%2Fhelp-for-humans%2Fremove-and-restore-library-items.md).

**Space boards:** Open **Board** at the top of a shared Space's files to read what everyone has posted, reply in threads, add pictures and see your Rebel's private catch-up. See [The Space board](spaces.md#the-space-board).

**Your year in review:** From 1 December to 31 January, Home on your phone and in the browser offers the same year in review as your computer, worked out by your cloud. **Remove from Home** on any device hides it everywhere for the season. See [Your year in review](homepage.md#your-year-in-review).

**Approvals:** Tool, file and memory requests can be answered from your phone or browser. For work still running on your computer, the answer goes back there; if it is asleep, it waits. A phone notification for a waiting save can offer **Save** and **Skip** without opening the app. Actions Rebel asks about together, from one step that checks several sources, arrive as one card there too. The one exception is posting an idea to Rebel's Ideas board: you press **Post** or **Not now** in Rebel on your computer, and the card on your phone or in the browser says so.

On Home, **Act on** can show how many approvals are waiting and when the oldest started waiting. Choose **Review** to see the requests. For a request to edit text, the card strikes through the words Rebel would remove and underlines the words it would add. If **Act on** can't show the summary, look below the board.

**Apps on Home:** Home on your phone and in the browser shows the same Apps as your computer, except **Your goals**, which shows only on your computer for now. An App with its own code appears there as a picture of what it shows right now; until that picture is ready, its card shows the App's description. Open it full screen to use it. See [On your phone and on the web](homepage.md#on-your-phone-and-on-the-web).

**iOS voice widget:** Add the Rebel widget to your iPhone home screen to start voice recordings with a single tap, without opening the app first.

### Show a Rebel App on your iPhone Home Screen

On Rebel Home, open an App’s **⋯** menu, choose **Add to home screen**, and tap the size you want. Rebel shows the picture and the steps to finish. You can also choose **Rebel App** in your iPhone’s widget gallery and add **Small**, **Wide**, or **Large**. It starts with the first App on Rebel Home at that size, or the first other App if there is none on Home. To keep a particular App, touch and hold the widget, choose **Edit Widget**, then **App** and select it. The list shows Apps on Rebel Home at that size first, followed by other Apps that offer that size. An App has a small picture beside its name once your iPhone has shown it at that size. App widgets need iOS 17 or later.

The widget shows a picture and when it was drawn. It can refresh while Rebel is closed, and tapping it opens the App in Rebel. If it says **Needs your OK**, tap it to see what the App asks for. Anyone who can see your Home Screen can see the picture.

### Show a Rebel App on your Android Home screen

On Rebel Home, open an App’s **⋯** menu, choose **Add to home screen**, and tap the size you want. Your phone asks whether to add it, or Rebel shows you the steps to add it by hand. You can also open your phone’s widget list, find **Rebel**, and add **Rebel App** in the small, wide, large or across size. Tap an App’s picture to choose it. To pick a different App later, touch and hold the widget and choose its reconfigure or settings option if your launcher offers one; otherwise remove the widget and add it again.

The widget works like the iPhone one: it shows a picture and when it was drawn, refreshes while Rebel is closed, and opens the App in Rebel when you tap it. Widgets don't show on the lock screen. If the widget says **Needs your OK**, tap it to see what the App asks for. If you sign out, the widget says **Signed out** and stops showing the picture.


---

## Which Conversations Show Up On Mobile?

Every conversation record syncs to the configured Cloud Continuity host, including conversations you mark done. Mobile and browser may organise or filter that list differently from desktop, and older conversations can show trimmed tool output or images to keep those surfaces responsive.

If a conversation seems missing, check the current filter, pull to refresh, and make sure the desktop that last changed it has connected long enough to finish syncing. Pinning keeps a conversation easy to find; it no longer decides whether that conversation belongs in the cloud copy.

### Recording Meetings From Your Phone

Open a calendar meeting on your phone to see its prep and return to the same conversation during or after the recording. When Rebel finds a video call link in the invite, tap **Join** on the card to open the call; it goes away once the card says **Meeting ended**. The card links to the full prep and, once it is ready, the transcript. On an upcoming meeting you can change, tap the notetaker's status there to skip that date or ask Rebel to join; for a recurring meeting, **Skip series** appears when it can be used, just as on your computer: see [Choose from the calendar](rebel://library/rebel-system%2Fhelp-for-humans%2Fmeetings-and-notetaker.md#choose-from-the-calendar).

Before the meeting, the card shows when Rebel is still trying to book the notetaker or has stopped trying.

Basic meeting recording works on mobile — start a recording from the app, and Rebel captures the audio in chunks and uploads it for transcription. Expect a recording to produce around 250-300 MB of data per two-hour meeting, so prefer Wi-Fi when you can.

While recording on your phone, tap **Show board** to see the live board first, with every non-empty column and every card in full, including people's edits. **From the notes** follows with every decision, action and question from the meeting notes that isn't already on the board. If there's no board or it's empty, you'll see just those items from the notes. You can also ask Rebel on your phone or in the browser what has been said so far in a phone or watch recording.

To edit live meeting board notes, open the meeting conversation on phone or web. While the guest link is open, **Guests can edit** also works from phone or web, even when Rebel on your computer is closed or disconnected. Choosing a board type, sharing it or showing it in the call still needs Rebel open and connected on your computer. See [Live meeting board](rebel://library/rebel-system%2Fhelp-for-humans%2Fmeetings-and-notetaker.md#live-meeting-board). Use the meeting notetaker for its spoken answers and interactive avatar.

### Record from your watch

Rebel's watch app has two buttons: **Record meeting** and **Talk to Rebel**. Record meeting sends the recording for notes afterwards. Talk to Rebel starts a new conversation from what you say, ready to continue on your phone or computer. The watch does not display replies. If it cannot send yet, it keeps the recording and tries again.

- **Apple Watch** — Sign in to Rebel on your iPhone first. In the iPhone's **Watch** app, find Rebel under **Available Apps** and choose **Install**.
- **Wear OS** — Sign in to Rebel on your Android phone first, then install Rebel from the **Play Store** on your watch.

### Voice Input On Mobile

After recording on your phone, tap **Edit first** to add the spoken words to the message box in the original conversation. Any text you've typed stays there. Review the whole message and send it when you're ready. Tap **Send** to send without reviewing the transcript. Tap **Send & done** to send and leave the conversation.

If Rebel uses the cloud to turn your speech into text, a recording made offline waits on your phone until you reconnect. If that step fails for an **Edit first** recording, open **Pending recordings**. Tap **Retry** to reopen the original conversation and try adding the words alongside anything you already typed in the message box. You can leave the recording in the list and retry later.

To turn speech into text on the phone itself, open **Settings**, find **Voice Model**, and download the optional model (about 430 MB). See [Voice and Audio](rebel://library/rebel-system%2Fhelp-for-humans%2Fvoice-and-audio.md) for the available choices.

### Mindstone plans on mobile

On a **Mindstone-managed plan**, turns you send or record from your phone — including voice messages — are served through Rebel's cloud. If something genuinely fails, Rebel says so and lets you try again. You won't sit in silence waiting for a response, and you won't see a spurious "conversation deleted" message for a turn that simply didn't complete.


---

## File Conflict Resolution

If a file changes in two places before those changes sync, Rebel keeps both copies in your cloud and puts them in one review list. Your other files keep syncing while this one waits. You can answer from your laptop, phone or the web, even while your laptop is asleep.

- **On your phone or the web:** open the **Actions** tab, where Rebel lists things needing your attention, and look for **Files that need your choice**.
- **On your laptop:** choose **Review conflicts** in the file-conflict notice. For a shared Space, you can also open **Settings → Workspace → Spaces → Sync details**.

Preview the copies, then choose which to keep:

- **Use your laptop's copy** or **Use the copy in your cloud** — use that version for the file. Shared Spaces name the copies instead, such as **Rebel's copy** and **The copy in Google Drive**.
- **Keep both** — keep both versions as separate files. The choice shows the other file's name when available.
- **When only one place has the file** — the row says where it is, such as **Only on this computer** or **Only in the Space**, and the choice that would remove it reads **Delete from …**. Rebel asks before deleting the only copy: choose **Delete it** to go ahead, or **Cancel**.
- **Merge…**, when offered on your laptop — ask Rebel to combine the copies, review or edit the proposal, then choose **Use merged copy**. This option is not offered on phone or web.

When several files need a choice on your laptop, **Sort them all at once** settles them together. Choose **Ask Rebel to sort them all** and Rebel goes through every file in one conversation, does what's best for each, and lists any it left for you. Or make one choice for all of them: **Keep all mine** or **Keep all cloud versions**. Rebel asks you to confirm first. A file where that choice would delete its only copy is left unchanged, for you to choose below.

Choosing a version saves your answer; it does not always change the file immediately. For a laptop file, the message depends on where you view the list:

- On your phone or the web: **Saved. It applies next time your laptop is on.**
- On your laptop: **Saved. This laptop applies it within a few minutes.**

For a shared Space, it may say **Saved. It applies when Rebel can reach your Space again.** In **Sync details** on your laptop it says **Saved. Rebel applies it at the next sync.** Sync details offers choices only for files this computer settles; a file another computer settles shows where to choose.

The copy you chose stays named in the list while it waits. If approval is needed, it says **Saved, waiting for approval**.

Both copies are kept while you decide. For files in your Library, your answer still counts if either copy changes before Rebel applies it: Rebel adds the new change to what you chose, and asks you again only when it can't safely put the changes together. For a file in a shared Space, Rebel asks you to choose again. If another device has already settled it, the list tells you so.

**When Rebel combines the changes itself.** If the two changes are in different parts of a file in your Library (the folder of files Rebel keeps in sync), Rebel puts both into the file without asking you. It can then check the result with the AI model you already use. You only hear about it if that check doubts the result. Look for **Check how Rebel combined** and the file's name in Base's **List** on your computer. Open it to see what may be lost, doubled or out of place; Rebel can show you both versions and put either one back. It keeps both versions for 30 days, and nothing changes unless you ask. If the check couldn't run, for example because no AI model was available or the file is in a Blocked folder, no line appears; ask Rebel about the file in a conversation and it tells you the result wasn't checked.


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

Your ten most recent conversations are cached on the phone so you can read them offline, and so are the calendar meetings you last viewed, so Calendar opens on them straight away. Everything else is fetched from the cloud when you open it. If you sign out or uninstall the app, the cache is cleared.

### Is there a passcode or Face ID lock inside the Rebel app?

Not today. The app relies on your phone's own lock screen (passcode, Face ID, fingerprint). If someone has your unlocked phone, they can open Rebel. A dedicated in-app lock is on the list of things to add.


---

## Troubleshooting

### Ask Rebel to fix a cloud problem

Choose **Ask Rebel to fix this** when it appears. It opens a conversation and starts the cloud check for you. On your computer, look for it in cloud warnings, failed replies, **Settings → Workspace → Cloud sync**, or on a connector card with a cloud setup problem. You may also see it on your phone or in your browser when a connection warning or failed reply lasts. You can ask “My cloud is broken” in a conversation, too. If you turned on **Enable cloud auto-update**, Rebel may start this chat by itself when a problem lasts; you'll find it in your conversation list ([Let Rebel look after your cloud](#let-rebel-look-after-your-cloud)).

On your phone or in your browser, Rebel can run the check if it can still open a conversation. For repairs, open Rebel on your computer and choose **Ask Rebel to fix this**. If your phone or browser is stuck connecting, you can also choose **Try again** right there.

Rebel puts the findings in one cloud check result. It looks at the connection, app versions and updates, file sync, storage and memory, the programs your cloud runs, saved keys and connectors, and recent errors and logs. It says which checks it couldn't finish and why. It can check the credentials Rebel uses to connect to your services without showing the private codes themselves.

Rebel can fix some connection or saved-key problems, request an update, or restart your cloud where your setup allows it. It can also run commands to investigate or repair the problem. Each command follows [your safety rules](library://rebel-system/help-for-humans/permissions.md#how-tool-safety-works). Looking at logs is a lower-risk action than changing files. When a command needs your approval, Rebel asks in the conversation. You can review your rules in **Settings → Privacy & Safety**.

If Rebel says it can't use a file after a repair, ask it to fix that file's permissions. It knows how.

Connectors let Rebel work with other apps and services. The programs that supply these tools, called MCP servers, can run on your cloud. If you want a custom connector to work when your computer is off, ask Rebel to set it up and keep it running there. See [Custom MCP servers](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md#connector-types).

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

If you connected Rebel to a server yourself, with an address and an access token, the page says **Access token refused** instead. Ask the person who runs the server for a new token, enter it there, and choose **Connect**.

### Connection drops or reconnects frequently

This is usually temporary. Rebel automatically reconnects when the connection drops. If it keeps happening:

- Check that your internet connection is stable
- In **Settings → Workspace → Cloud sync**, choose **Ask Rebel to fix this** if the warning offers it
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

If your cloud keeps struggling to run your work or is running out of space for files, **Cloud sync** may show **Your cloud is running close to its limits**. The notice tells you what’s running short and for how long. It can show options such as moving to a machine that can handle more work or adding room for files. You can see what a larger machine would cost before deciding.

If your cloud runs on your own Fly.io account, you can also ask Rebel in a conversation on your computer to make it bigger, faster or cheaper. Rebel first tells you the size and its estimated monthly compute cost. Changing size restarts your cloud, which interrupts anything it's running, so if your cloud is busy with another change, Rebel says so and changes nothing.

If your company runs your cloud in its own cloud account, your company manages its storage there, so Rebel doesn't offer **Add storage**. When the cloud needs more room, Rebel says so; ask your IT team to add it.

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
- **Training** — Rebel never trains on your data. The accounts you connect have their own terms.
- **Push notifications** — Mobile notifications can include limited preview text such as titles or status labels, but not full conversation content. If another device is actively connected (e.g. your laptop is open), mobile notifications are suppressed to avoid duplicate pings.
- **Device permissions on mobile** — The app asks for microphone (voice), camera (for QR scanning and optional photo attachments), and photos/files (for attachments). You can revoke any of these at any time in your phone's settings.
- **On-device data** — The mobile app stores your connection credentials in the phone's secure keystore (iOS Keychain / Android Keystore), and caches your ten most recent conversations and the calendar meetings you last viewed in app-private storage.
- **If you choose Only this computer or Forget** — Rebel returns to desktop-only processing and keeps your desktop data. Your cloud may keep running, and hosting charges may continue. See [Disconnecting](#disconnecting) for how to reconnect or remove saved connection details.
- **Retention** — The last synced cloud copy remains on your cloud instance until that instance is deleted. For Mindstone-managed instances, contact `hello@mindstone.com` for retention details. For self-managed instances, your own cloud provider's policies apply.

For full details, see the [Privacy Policy](library://rebel-system/help-for-humans/Rebel-privacy-policy.md).


---

## Offline Use

The mobile app works even when you lose your internet connection:

- **Text messages queue automatically** — type and send as normal. Messages are held locally and delivered as soon as you reconnect.
- **Voice clips queue too** — with cloud transcription, a clip waits on your phone until you reconnect. [Choose whether to review the transcript or send it](#voice-input-on-mobile).
- **Your ten most recent conversations are cached** — available for offline reading, with the oldest rotating out as newer ones come in.
- **Queued messages show indicators** — you'll see a visual marker on messages that haven't been sent yet, so you always know what's pending.
- **Failed sends are surfaced clearly** — if something can't be delivered, you'll see a clear notification. Nothing gets silently lost.

Once you're back online, everything catches up automatically.

What offline mode **can't** do: start an agent turn (Rebel needs the cloud to think) or browse conversations outside your cached ten. You'll see a graceful "back online and I'll catch up" state when the connection returns.

---

## Disconnecting

If you want to turn off cloud continuity:

Go to **Settings → Workspace → Cloud sync** and choose **Only this computer**. If you connected your own cloud, Rebel keeps its connection details on this computer, so **Reconnect** turns continuity back on. Choose **Forget** and confirm it to clear those details from this computer, including from Rebel's own backups of its settings.

Your desktop data stays here, and your cloud keeps its last synced copy. **Forget** does not delete the cloud. The cloud may keep running, and hosting charges may continue.

Public links you already shared stay live. To stop sharing them from this computer, reconnect to the cloud where you shared them.

If you choose **Only this computer** or **Forget** during setup, a move, or the new cloud's first copy, Rebel keeps the new cloud's details here if setup succeeds. Choose **Reconnect** to turn continuity back on. Once the copy finishes, the cloud has the work you made while continuity was off. To clear the saved connection details instead, choose **Forget**, then **Confirm forget**.

### If the cloud can't confirm it removed your keys

Turning cloud continuity off also tries to remove the saved service keys this computer shared with the cloud through Rebel, if it shared any. Other keys and sign-ins, like your AI provider key or your connectors' sign-ins, aren't removed this way. If the cloud can't confirm the removal (it's offline, or you're signed out), Rebel says so in a notice:

- **Rebel keeps trying** — for Mindstone Cloud, when the removal was recorded, Rebel keeps asking the cloud to remove the keys in the background whenever you're signed in, until it confirms. You don't need to reconnect. The notice goes once the keys are removed.
- **The keys may still be there** — otherwise (for example your own cloud), any keys or sign-ins this computer copied to that cloud can stay there. If you're done with the cloud and the data it holds, you can delete both. If someone else manages the cloud, ask them to do that. For Mindstone Cloud, sign in and choose **Destroy it** on the **Your Mindstone Cloud is still running** card. Confirming permanently deletes your Mindstone Cloud and everything on it, including any conversations or files that never reached this computer. You can't undo this.

The notice says which of the two applies.

If forgetting fails on this computer itself, the connection stays and Rebel tells you to restart Rebel and try again.
