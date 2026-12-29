---
description: "Every point where data can leave Rebel — usage analytics, crash reports, AI providers, connectors, meetings, updates, sign-in, cloud sync and, if your company asked for it, its time-saved report, tips and success stories — which of them you can switch off, and exactly what the Privacy & Data toggles do and don't cover"
last_updated: "2026-12-29"
---

# What Data Can Leave Rebel

Rebel runs on your machine, but it is not sealed off from the internet — no useful assistant is. This page is the complete list of the places data can go, in plain language, so you (or the person on your team who asks these questions for a living) can see the whole picture in one sitting.

Three of these you can switch off right now, in **[Settings → Privacy & Safety](rebel://settings/safety)** → Privacy & Data. The rest either can't be switched off (updates, signing in), are your company's decision (its time-saved report, tips and success stories, if it asked for them), or are switched off by simply not using the feature (connectors, meetings, cloud). All of them are listed below either way.

## The whole list, at a glance

| What can leave | Where it goes | Can you stop it? |
|---|---|---|
| **Usage analytics** — which features you use and when, plus daily counts of connected app use | Mindstone. If your company uses Mindstone’s reporting dashboard, approved viewers can see the connected app counts. | **Yes** — the *Share usage analytics* toggle |
| **Crash & error reports** — automatic reports when something breaks | Mindstone | **Yes** — the *Share crash & error reports* toggle |
| **Smart picking scores** — a weekly summary of how each model did on your kinds of task | Mindstone | **Yes** — off unless you turn on *Share Smart picking scores* |
| **Bug reports you send** — ones you file, and ones Rebel offers after an error (one click, or automatically if you chose Always send) | Mindstone | Yes — decline the offer, choose *Don't ask again*, choose *Ask me first next time* after Always send, or turn weekly log sharing off |
| **Your messages, and the files you ask about** | The AI provider you chose | Only by not using the AI |
| **Anything a connector reaches for** | The service you connected | Yes — disconnect it |
| **Meeting audio and transcripts** | Your meeting/transcription provider | Yes — don't use the notetaker |
| **Voice — dictation** (speaking instead of typing) | Your speech provider, or nowhere | **Yes** — choose an on-device model |
| **Voice — read-aloud** (Rebel speaking a passage) | A cloud voice provider, or nowhere | Yes — an on-device model leaves it unavailable, or just don't use it |
| **Voice — Live mode** (a spoken back-and-forth) | A cloud realtime voice provider | Yes — don't use Live mode |
| **Web searches and pages Rebel fetches** | The search provider, and the site itself | Yes — by not asking for it |
| **Street map pictures** (in versions with geographic maps) — the area you're looking at | OpenFreeMap, a free map service | Only by not viewing maps — ask for the places as text instead |
| **Your complete workspace, conversations, settings and saved service keys** | The cloud machine you choose: your own, Mindstone-run, or a manually configured host | Yes — choose Only this computer in Settings. It is on by itself only on a computer that never chose, when your account already has a Mindstone Cloud |
| **Update checks** | Mindstone's update service | No — always on |
| **Signing in and account checks** | Mindstone | No — required to sign in |
| **Your company's time-saved report, tips and success stories** — only if your company asked for them: daily time saved and conversation counts as numbers, which tips fit you, and short success stories written by Rebel | Mindstone, for your company's dashboard | Not from Rebel — your company decides, and may let you choose to be asked before each story is shared. You can keep a story private, which deletes it, or withdraw it after it's shared, which hides it. Private Mode chats are never used |

The rest of this page explains each one.

If your organisation uses a separate **Transformation Collector**, its data flows are different from Rebel's own reporting. See [Transformation collectors](rebel://library/rebel-system%2Fhelp-for-humans%2Ftransformation-collectors.md) for the two collection models and their controls.

## What you can turn off

The toggles live in **[Settings → Privacy & Safety](rebel://settings/safety)** → Privacy & Data. The first two are on by default, including for people who have been using Rebel for a while — nothing changed under you when these controls arrived. Turning either off takes effect on this device immediately. Your other devices pick it up too — but only if you use Cloud Continuity, which is what carries the choice between them. Without it, each device keeps whatever you set on it. The fine print at the end spells this out.

### Share usage analytics

**What it is.** Counts and timings of what you do in the app: which features get used, when a conversation starts, which model was picked, how long something took. Also the occasional in-app survey — the "how likely are you to recommend Rebel" question and its free-text box go through this same channel, so turning analytics off turns those off too.

**Who you are in it.** Be clear on this one: in the Mindstone-managed app, these events are **linked to your Rebel account**, including your email address and IP address. They are not anonymous. They aren't meant to contain your work: no conversation text, no file contents, no memory, no names of the things you're working on.

They do include results Rebel works out from a conversation: the hours it estimates it saved you, the kind of work (such as writing or research), how much it mattered, a rating of how you worked with AI, how sure Rebel is, and a few counts and yes/no facts. They carry conversation and message IDs. A daily summary adds up the hours. Conversations in [Private mode](privacy-mode.md) aren't estimated or rated.

When a rating fails, the event names the kind of failure, such as "too many requests". It doesn't include the AI service's own message.

**Connected app use.** When **Share usage analytics** is on, the Mindstone-managed app sends daily counts of how often Rebel used apps you connected, such as Slack. These counts help your company see which tools its people use with Rebel. They cover work in the desktop app, browser, phone and automations, outside Private Mode (the setting for sensitive conversations). Apps you added by hand are grouped as **custom**. The report links to your Rebel account and contains only the app names or the label **custom**, and the daily counts.

If your company uses Mindstone’s reporting dashboard, its leaders see your daily counts by name. Team champions see the counts for the teams they support. Transformation Partners are outside coaches or consultancies with view-only access, and they see what leaders see. The person who looks after Rebel at your company can tell you who has access. To stop sharing these counts, turn off **Share usage analytics** under **Settings → Privacy & Safety → Privacy & Data**.

**Why it exists.** To find out which parts of Rebel people actually use, and which parts quietly waste everyone's time.

**What happens when you turn it off.** Rebel stops sending immediately, discards anything it was holding to send, and forgets the identifier it was attaching. If Rebel starts with the switch already off, it clears any unsent counts and makes no usage analytics requests while the switch stays off.

### Share crash & error reports

**What it is.** Automatic reports when Rebel crashes or hits an error it didn't expect. A report contains the technical trace of what broke (the chain of code that failed, file paths inside the app, and on some crashes a memory snapshot from the moment it died), plus context about the state of the app — app version, operating system, recent activity in the app, and your account identity so the report can be matched to the person who hit it.

Rebel filters crash reports to remove conversation text, file contents, calendar entries and messages. When a rating fails, its report names the kind of failure, not the AI service's own message. A crash report can also carry recent lines from Rebel's log, and those can include an AI service's error message. The filter looks for patterns and can leave ordinary prose intact, including a quote from a conversation. Background estimates now leave out conversations that are Private when the job checks them.

**Why it exists.** Most crashes are never reported by anybody. Without automatic reports, a bug that hits one in fifty people is invisible until it hits enough of them to generate complaints.

**What happens when you turn it off.** Rebel stops straight away. It shuts the reporting client down without letting it deliver whatever was queued, throws away crash files already sitting on disk waiting to be sent, and clears your identity from it. Nothing further is captured automatically.

**One thing it doesn't stop, on purpose:** bug reports you send, or chose to have sent automatically — from the report card in a conversation, or the **Send report** offer after an error. The offer sends this conversation, recent app logs and app checks privately to Mindstone, with no screenshots; its **i** panel lets you check the report first with **Tell us more**, or choose **Don't ask again** to stop offers. If you share logs weekly, that panel also offers **Always send without asking**. Once you choose it, and on each automatic report, the **i** panel has an **Ask me first next time** link to turn that choice off; turning weekly log sharing off also stops automatic bug reports. Private conversations still ask first. These reports are separate from the crash-report toggle. When crash reporting is on, the report carries your account email so we can reply.

**One thing it changes quietly:** when you rate an answer, the stars are saved with the conversation and Smart picking learns from them on your device; on their own they aren't sent to us. If you send a rating from the rating form, where you can add a comment, it goes through the same delivery channel as crash reports. With crash sharing off, it's saved but doesn't reach us, and Rebel says so plainly — the confirmation reads *"Rating saved, not sent"* rather than pretending it arrived.

### Share Smart picking scores

**What it is.** Once a week, a summary of how each model did on each kind of task you gave it: your star ratings, cost, time, and how often you asked again, edited, stopped or carried on. A kind of task with fewer than five answers that week isn't sent. Models you added yourself are sent only as "custom", never by name. It contains no conversation text, files or memory, and nothing from Private Mode conversations.

**Who you are in it.** It goes through the usage analytics channel, so it is linked to your Rebel account in the same way.

**Why it exists.** Before Smart picking has learned anything about you, it starts from a general guess about which model suits each kind of task. Shared scores help us make that first guess better for everyone. Turning this on or off changes nothing for you: Smart picking learns from you on your own device either way.

**How it works.** It is **off** until you turn it on, and it only works while *Share usage analytics* is on too. Turning it off drops anything waiting to be sent. Like the other two, it follows to your other devices only if you use Cloud Continuity.

### How to turn them off

1. Open **[Settings → Privacy & Safety](rebel://settings/safety)**.
2. Scroll to **Privacy & Data**.
3. Switch off **Share usage analytics**, **Share crash & error reports**, or both.

Each switch takes effect straight away, whether you turn it off or back on.

## What the toggles don't cover

This is the part most privacy pages leave out. These toggles cover Mindstone's automatic analytics and error reporting. They do not make Rebel an offline application, and nothing here is switched by them.

### App update checks — always on

Rebel checks for new versions and installs them. This can't be turned off, and that's deliberate: security fixes are worth very little if they only reach the people who remembered to go looking for them. The check tells the update service which version and platform you're on, so it knows what to offer you. It carries no usage data.

### Signing in and account checks — always on

Rebel signs you in to verify your account, work out whether you belong to an organisation, and apply any settings your organisation administers. Turning it off isn't offered, because it's the mechanism the rest of your account depends on. It carries who you are, not what you chose here — the toggles travel by a different road, described below.

### Your company's time-saved report, tips and success stories — only if your company asked for them

Some companies ask Mindstone to show them how much time Rebel saves their people, and to share tips and success stories from it: the time saved shows your company what Rebel is worth, tips help you get more out of it, and stories show what its people achieve with it. If yours has, a note headed **What Rebel sends to Mindstone, and who sees it** appears in **[Settings → Privacy & Safety](rebel://settings/safety)** → Privacy & Data. No note means none of this applies to you and nothing is sent.

**What's sent: the daily figures.** For each day that has finished, Rebel sends Mindstone these figures for your company's dashboard:

- how much time Rebel estimates it saved you that day: a total and a low-to-high range, broken down by the kind of task (writing, research, analysis, coordination, automation or mixed), by how much the work mattered, and by how sure the estimate is;
- how many conversations you had that day;
- which version of Rebel you're on, and a random ID for this computer, so that if you use Rebel on two computers, both are counted instead of one replacing the other.

That's the lot: numbers, dates and those fixed category names. No conversation text, no titles, no file names, nothing you or Rebel wrote.

**When it's sent.** A "day" is a calendar day in UTC, so it may start and end at a different hour from your clock. Rebel checks about once an hour while it's running, so a finished day usually goes within an hour of ending. Days it couldn't send because Rebel was closed or you were offline go later, together, up to 31 days back. A day is sent again if its figures change — for example, when an estimate finishes after midnight, or when you turn Private Mode on for a conversation that was counted that day. The first day can be sent too, if you did anything that counts. The figures include only what you did while the report was on.

**How Rebel works out the time.** After each eligible conversation turn that took Rebel 30 seconds or more, Rebel sends that turn, earlier turns it has already estimated for the company's report, and a short running summary to its background AI model. That model can differ from the one you chat with. Rebel works out the company's figures separately from the estimate you see in the app. The running summary stays on this computer and never goes to your company.

**What's left out.**

- Anything you send in **Private Mode** stays out of the company's estimates, counts and later requests to the AI model for this report. If you turn Private Mode off for the conversation, Rebel can send those earlier messages to its AI model when estimating time for your own totals in the app.
- Any conversation that is **Private now**, including what you sent before you switched it on. Figures already sent aren't called back, though for up to 31 days a day can be sent again with corrected ones.
- Conversations that run in Rebel's cloud, including those on your phone or in a browser. Only conversations in the desktop app count.
- Automations and the notetaker's meeting work.
- With **Estimate time saved after conversations** turned off, Rebel makes no new estimates but still counts your conversations. Estimates it made before you turned it off can still be sent with their day.

**Weekly tips.** Once a week, Rebel sends the messages you typed that week, never ones sent in Private Mode or from a conversation that is Private now, to the AI model it uses in the background, which picks a few tips on using AI better. If it missed a week, it can go back over the last two finished weeks. Mindstone gets only which tips fit you, how often each came up and how well it fits: codes and numbers, never your words. Tips are scored for one model, Claude Sonnet 5.5 through Anthropic. If Rebel's background model is a different one, or no model is connected, Rebel sends your messages nowhere that week and tells Mindstone only that it couldn't prepare your tips. If your company has tips switched on, they show on your **My Progress** page and in your weekly tips email from your company's Mindstone dashboard. Only you see your tips.

**Success stories.** If your company has success stories switched on, Rebel may write up to **three short stories for each week**, about work it helped you finish, with the AI model it uses in the background. It writes them only from conversations it has already estimated, and never from one that is Private now. A story can name you, your team, and things like clients' names, products or tools. Your company's Mindstone dashboard keeps at most three a week about each person, counting stories from any other tools your company connects, so it may turn away one of Rebel's.

- Before a story leaves this computer, a privacy check removes any story that seems to name a colleague or to contain a password, another secret or contact details. For this check, Rebel gets your company's list of people's names from Mindstone and keeps it only in memory, never on disk.
- **Mindstone gets the story before you've seen it.** If your company's dashboard keeps it, Mindstone emails it to you, and only you can see it until it's shared.
- That email links to your **My success stories** page, where you can keep it private, which deletes it from Mindstone straight away, before your leaders see it. You can't edit a story or choose who sees it. Read it as your leaders would: if it says anything you'd rather they didn't see, keep it private.
- Usually, if you do nothing, **3 working days** after that email your company's leaders and admins, and your team champion if you have one, see it with your name. Your company can instead keep each story private until you share it: then it waits on your **My success stories** page with **Share** and **Keep private**, and nothing is shared unless you choose **Share**. Either way, you can still withdraw a story after it's shared.

**Can you stop it?** Not from Rebel: your company decides, which is why the note in Settings has no switch. If your company lets people choose, your **My success stories** page on your company's Mindstone dashboard has **Share my stories automatically on their share date**: turn it off and you're asked before each story is shared. You can still keep any story private, which deletes it, before it's shared. **Share usage analytics** controls product analytics and connected app counts. Your company's settings control this separate time-saved report, tips and success stories. Rebel leaves anything you send with Private Mode on out of the figures, and out of what the AI model reads for tips and stories. A conversation you make Private later is left out from then on; what was already sent isn't called back.

**Who sees it.** Everything goes to Mindstone, linked to your Rebel account, so none of it is anonymous. Your company's leaders, and your team champion if you have one, see your daily figures by name, the same way they already see your other Rebel usage; so does any outside coach or consultancy Mindstone has given view-only access to your company's dashboard. Colleagues without those roles don't. Only you see your tips. A success story is seen by its readers only once it's shared, as above. Apart from a shared story, nobody there sees what you or Rebel wrote. If you have questions about how your company uses them, ask whoever looks after Rebel there; for questions about the data itself, contact Mindstone (see the [privacy policy](rebel://library/rebel-system%2Fhelp-for-humans%2FRebel-privacy-policy.md)).

**When it stops.** If you sign out, Rebel stops estimating, writing and sending straight away. If your company turns it off, Rebel stops the next time it checks your account, within a few minutes. Figures, tips and stories already sent stay with Mindstone under the privacy policy.

### The AI itself

When you ask Rebel something, your message — along with any files, documents or search results it pulls in to answer — goes to the AI provider you've chosen (Anthropic, OpenAI, Google, or another you've configured). That isn't telemetry; that's the product doing its job. There's no way to have an AI assistant read your document without the document reaching the AI.

What you *do* control is which provider, and what you put in front of it. See the [privacy policy](rebel://library/rebel-system%2Fhelp-for-humans%2FRebel-privacy-policy.md). Rebel never trains on your data. The accounts you connect have their own terms.

### Connectors you've enabled

Every connector you turn on is a door you opened deliberately: Slack, Google Workspace, Microsoft, Notion, and the rest. When Rebel uses one, data moves between you and that service under that service's terms. Nothing connects itself.

Review or disconnect anything in **Settings → Connectors**. See [connectors and integrations](rebel://library/rebel-system%2Fhelp-for-humans%2Fmcp-connectors-tools-and-integrations.md).

### Web searches and pages Rebel fetches

When you ask Rebel to look something up, your search query goes to a search provider, and any page it opens gets a request from your machine. Ordinary web browsing, but worth naming: if you ask about something sensitive by name, that name is in the search query.

### Map pictures

In versions with geographic map views, showing a map loads its street background from OpenFreeMap, a free map service built on OpenStreetMap. Your device asks for the part of the map you're looking at, initially the area around your places. The service sees that area and, like any website, your internet address. These background requests don't include your place labels, figures or button text. If you'd rather it didn't, ask for the places as text instead. For map controls, see [Maps and place lists](rebel://library/rebel-system%2Fhelp-for-humans%2Fmaps-and-place-lists.md).

### Voice — dictation, read-aloud and Live mode

Three different things happen under the word "voice", and they don't have the same answer.

**Dictation** — speaking instead of typing — can stay entirely on your machine: pick one of the built-in on-device models in Settings and your audio never leaves. Pick a cloud provider instead and your audio goes to them.

**Read-aloud** — Rebel speaking a passage back to you — never runs on your machine. The on-device models transcribe; they don't speak, so there is no local voice to pick. One setting covers both directions, which means your dictation choice decides this one too: with an on-device model or OpenRouter / Mindstone chosen, read-aloud isn't available at all — Rebel asks you to choose a voice instead, and nothing is sent. With a cloud provider chosen, the passage you asked for goes to them.

**Live mode** — the spoken back-and-forth you enter from the composer — streams audio continuously in both directions to a cloud realtime voice provider for as long as you're in it. It is the largest amount of audio Rebel ever sends anywhere, and it starts and stops with you entering and leaving the mode.

See [voice and audio](rebel://library/rebel-system%2Fhelp-for-humans%2Fvoice-and-audio.md).

### Meetings and transcription

If you use the meeting notetaker, meeting audio goes to a transcription service, and the transcript comes back into your workspace. In the Mindstone-managed app that path runs through Mindstone's meeting backend and Recall.ai. If you've connected a different meeting tool — Fireflies, Fathom, or a hardware recorder — your meetings go to that provider, on your account, under their terms.

When the notetaker speaks in a meeting, the words it is about to say go to your voice provider to be turned into speech. If that is OpenRouter / Mindstone, Rebel uses ElevenLabs through OpenRouter. If you've added your own OpenAI key, OpenAI may answer spoken questions instead, using what was said in the meeting.

None of this happens unless you set the notetaker up. See [meetings and notetaker](rebel://library/rebel-system%2Fhelp-for-humans%2Fmeetings-and-notetaker.md).

### Cloud Continuity, mobile and browser access

If you switch on Cloud Continuity, your conversations, Actions, settings, memory, in-progress turn state and **everything inside your Rebel workspace** are mirrored to the configured cloud machine so your phone and browser can continue the work. “Everything” includes files that `.gitignore` hides from Git, such as a workspace `.env` file; `.gitignore` is not a privacy boundary. Files you let Rebel read from somewhere outside the workspace are not copied by workspace sync.

Rebel also relays the saved service keys in **Keys Rebel can use**, plus supported connector logins, so the cloud instance can use them on your behalf. Those credentials use a separate encrypted relay rather than ordinary workspace or settings sync. Pairing a self-hosted instance establishes the receiver it may relay to. Mobile push notifications go via Expo's push service and can include short preview text such as a title or status.

- **Your own provider:** the workspace and credential copies go to a machine 100% under your control. Mindstone does not get them.
- **Mindstone Cloud:** Mindstone holds the workspace and credential copies and never looks at them.
- **Manual connection:** Rebel cannot verify who operates the configured machine. Only connect one you trust.

That is a much bigger change to where your data lives than any telemetry toggle, and it's entirely opt-in. See [cloud continuity and mobile](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md).

Cloud Continuity is also the road the toggles above travel: your choice is stored on the configured cloud machine alongside the rest of your settings, and each of your devices reads it from there. That's why devices not connected to Cloud Continuity keep their own answer — there's nothing carrying the choice between them.

### Mindstone's monitoring of its own cloud service

If you use Cloud Continuity or mobile, part of Rebel runs on a server rather than on your desk. Mindstone monitors that service for faults, the way any operator monitors the software it runs, and that monitoring is not governed by your device's crash-report toggle — it isn't a report about you, it's a report about the service.

Your **Share crash & error reports** toggle covers the automatic reports the Rebel app sends from your device. It's an honest distinction, and this is the one place people most often assume otherwise.

## The fine print

A few things worth saying precisely, because "we stopped everything instantly" is rarely completely true of any software.

- **Requests already in flight can't be recalled.** When you switch either toggle off, Rebel stops immediately: it refuses new events, discards what it was holding, and doesn't flush anything on the way out. But a request already handed to the network has left, and nothing on your machine can call it back.
- **Usage analytics used to have a loose end. It doesn't any more.** The analytics library keeps its own delivery queue on disk, for events it hasn't managed to send yet — a flaky connection can leave a few sitting there. Switching analytics off now empties that queue and stops it being refilled, so those events are discarded rather than delivered later. We tested it rather than assuming: with events deliberately stuck in the queue, switching off sent nothing at all afterwards, nothing survived quitting and reopening Rebel, and switching analytics back on later sent none of them. A session that *starts* with analytics off remains the cleanest state of all — the machinery is never loaded, so there is nothing to empty.
- **Your other devices follow, they don't jump — and only if they're connected.** The choice travels through Cloud Continuity: it's stored on the configured cloud machine, and each device applies it when it next checks in — when it reconnects, or when you next bring it to the front. A phone in your pocket, or a laptop that's asleep or offline, is still on its old answer until then. It is not instant, and we'd rather say so than imply otherwise. If you don't use Cloud Continuity, nothing carries the choice at all: two desktops with it switched off will never agree, and each simply keeps what you set on it.
- **If two devices decide different things while both are offline, the last one back wins.** Not the one you changed most recently — the last one to reconnect. Nothing in the sync records *when* you made each choice, so Rebel genuinely can't tell which was later. It's a corner you'd have to work at to reach, but "your other devices follow" isn't the same as "the newest decision wins", and you should know which one we can promise.
- **Going back to an older version undoes it.** These controls are new. If you install a version of Rebel from before they existed, it has no idea your choice was ever made, and it resumes sending. Turning the toggles off again on a current version restores your choice.

## If you're running the open build

Rebel's open-source build doesn't carry Mindstone's analytics or error-monitoring credentials at all. That settles the crash half outright: **it sends Mindstone no crash or error reports**, so there's no crash toggle to show.

Usage data is the part worth reading twice. The open build **does** send Mindstone anonymous usage data, and it is **on by default**. It doesn't need bundled credentials to do that, because the data goes to a Mindstone endpoint that holds them at its end — so "no keys in the code" is true and "nothing is sent" is not. What travels is a fixed list of event names and non-identifying details, tagged with a random per-install ID: not your email, not an account, not your content. The two toggles above are replaced by a single **Share anonymous usage data** switch, and turning it off stops it.

Prefer to keep that data yourself? Add your own analytics credentials in Settings and Rebel sends to your account instead — the Mindstone channel switches off for that install. It's one or the other, never both.

Everything else on this page — AI providers, connectors, meetings, web fetches — applies just the same, using the accounts you configured. See [the open-source build](rebel://library/rebel-system%2Fhelp-for-humans%2Ffair-source-and-open-source-build.md) for the full detail.

## See also

- [Rebel privacy policy](rebel://library/rebel-system%2Fhelp-for-humans%2FRebel-privacy-policy.md) — the formal version: legal bases, retention periods, your rights, subprocessors
- [Settings and configuration](rebel://library/rebel-system%2Fhelp-for-humans%2Fsettings-and-configuration.md) — where everything lives in Settings
- [Where Rebel stores things](rebel://library/rebel-system%2Fhelp-for-humans%2Fwhere-rebel-stores-things.md) — what stays on your disk
- [Security and tool safety](rebel://library/rebel-system%2Fhelp-for-humans%2Fsecurity-and-tool-safety.md) — what Rebel is allowed to do, and when it asks
- [Privacy Mode](rebel://library/rebel-system%2Fhelp-for-humans%2Fprivacy-mode.md) — Rebel doesn't learn from the chat automatically and is more cautious with riskier actions
- [Connectors and integrations](rebel://library/rebel-system%2Fhelp-for-humans%2Fmcp-connectors-tools-and-integrations.md) — reviewing and disconnecting services
