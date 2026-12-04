---
description: "How Rebel captures online and in-person meetings, including Plaud waiting transcripts, Quick Capture recovery, meeting prep, and follow-up"
last_updated: "2026-11-26"
---

# Meetings and Notetaker

Rebel can join your video meetings as a notetaker, capturing transcripts and generating summaries automatically. It also helps you prepare for meetings with contextual briefings.


## See Also

- [Actions](rebel://library/rebel-system%2Fhelp-for-humans%2Factions.md) — Meeting analysis results and Plaud waiting reminders appear in your Actions
- [Spaces](rebel://library/rebel-system%2Fhelp-for-humans%2Fspaces.md) — Where transcripts are stored
- [Settings and Configuration](rebel://library/rebel-system%2Fhelp-for-humans%2Fsettings-and-configuration.md) — Customize meeting behaviour in Settings
- [Automations](rebel://library/rebel-system%2Fhelp-for-humans%2Fautomations.md) — Trigger workflows automatically when transcripts arrive
- [Voice Recorders](rebel://library/rebel-system%2Fhelp-for-humans%2Fvoice-recorders.md) — Plaud and Quick Capture setup, waiting states, and kept audio
- [The Open Build](rebel://library/rebel-system%2Fhelp-for-humans%2Ffair-source-and-open-source-build.md) — In the open build the recorder is a one-time add-on you install yourself, using your own recording account


## Getting Started

New accounts start with the meeting notetaker turned off — no surprise bot appearances in your first week. When you're ready:

1. Go to **Settings → Meetings**
2. Toggle the notetaker on
3. Choose your preferred join mode

Once enabled, Rebel detects your video meetings (Zoom, Google Meet, or Microsoft Teams) and offers to send a notetaker. Rebel recognises more meeting-link formats than before — additional Zoom and Teams URL shapes, including some it used to skip. Day boundaries and timezone handling are also more accurate, so today's meetings land on the right day even around midnight or when daylight saving shifts.

The notetaker joins as a participant, records the conversation, and saves a transcript to your workspace when the meeting ends.

While a meeting is being recorded by the notetaker, your phone, your watch or another computer, it shows as in progress at the top of Rebel on your computer and in the green bar on your phone. Open its notes from either place once it has them.

**Open-source build:** The managed notetaker above isn't included there — you install a local recorder add-on instead. See [The Open Build — The meeting recorder](library://rebel-system/help-for-humans/fair-source-and-open-source-build.md#the-meeting-recorder) for the one-time **Set up recorder** flow in [Settings → Meetings](rebel://settings/meetings).


## Sending a Notetaker

When Rebel detects a meeting, a banner appears in the title bar. You have options depending on your settings:

| Join Mode | Behavior |
|-----------|----------|
| **Ask me first** | Rebel prompts you before joining — you can configure how many minutes before the meeting to show the prompt |
| **Auto-join** | Rebel automatically sends a notetaker to meetings with recognised video links. Upcoming meetings are scheduled in advance so the bot is ready, and meetings starting within 15 minutes use instant join so it arrives on time. |
| **Don't join** | Rebel won't surface meetings or send a notetaker automatically. Use **Paste a meeting link** when you want one. |

Click **Join with Rebel** to send the notetaker immediately.

**Paste a meeting link:** You can also use **Paste a meeting link** to schedule a notetaker instantly — no calendar sync required. Rebel accepts a wider range of Zoom, Google Meet, and Teams link formats than before. Handy for ad-hoc meetings or links someone sends you in Slack.

**Pre-scheduled meetings:** If a notetaker is already scheduled for an upcoming meeting, you'll see a "pre-scheduled" indicator in the meeting preview. Rebel prevents duplicate bots from being scheduled for the same meeting.

**Personalized notetaker:** The notetaker joins with a friendly name based on your first name (e.g., "Alex & co.") so other participants know who requested it.

Configure these options in **Settings → Meetings**, which shows your connected meeting services in a card-based layout.


## During the Meeting

The title bar shows the notetaker's status:

- **Dispatching** — Bot is being created
- **Joining** — Waiting to be admitted (may need host approval)
- **Recording** — Actively capturing the meeting

If the bot waits too long in a waiting room, you'll see a warning. Some meetings require the host to admit participants manually.

**Error banners:** If something goes wrong, an error banner appears. You can dismiss these banners once you've acknowledged them.

### Live meeting board

In the meeting conversation, ask Rebel to share a live board. People with the link can follow the board and recent captions. On a Retro, Sprint planning or Parking lot board, guests can enter a name and add and change their own cards from the start. A Decisions & actions board is watch-only until you turn on **Guests can edit**, next to **Copy link** on the board; turn it off to make any board watch-only. Sharing ends when the notetaker leaves or after 12 hours. This live surface is separate from a published conversation snapshot. Once a board is open, hosts can switch between Retro, Decisions & actions, Sprint planning, and Parking lot using the Board type menu on the card or by typing a request to the notetaker in meeting chat.

On a board people can edit, everyone can vote on a card with its up and down arrows. The card shows both counts, and yours as **Your vote**. Press your arrow again to take your vote back, or the other one to change it. To group cards in the same column, drag one onto another, or choose **Group with…** in the card's **…** menu. Grouped cards sit together, marked with how many cards the group holds, and **Ungroup** takes a card out again. Rebel reads the votes and groups when it writes up the board, but never sees who voted for what.

Once the board is shared, choose **Show in meeting** on the meeting card to put it on screen in the call as the notetaker's shared screen, so everyone sees it without opening the link. **Stop showing** takes it off screen. You can also just ask Rebel to show the board in the meeting.

You can add and edit board notes from your phone or browser. Open the meeting conversation and select a card to edit it. While the guest link is open, **Guests can edit** is also available on phone and browser, even when Rebel on your computer is closed or disconnected. **Board type**, sharing and **Show in meeting** still need Rebel open and connected on your computer. Changing the board type keeps people's saved notes. Cards can be marked **Open** or **Decided**.

You can also ask Rebel in the meeting conversation to add, change, move or remove a card, for example "put the points from this link on the board". Rebel changes just that card, and its cards stay on the board as the board keeps up with the meeting, the same as yours.

Select a topic on the meeting map to edit it where it sits. The editor shows who added it. Your private meeting map is separate from the board you share with guests.

### If your computer drops off

With [Cloud continuity](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md) on and your cloud up to date, the cloud can take over live meeting work and captions if your computer loses its connection or battery. This usually takes about a minute. Shared boards can carry on drawing there too.


## Active Participation

Beyond just recording, Rebel can actively contribute to your meetings — offering relevant input, answering questions, and surfacing context in real time.

### How It Works

When active participation is enabled, the meeting bot listens to the conversation and contributes when it has something useful to add:

- **Adaptive frequency** — Rebel contributes more during natural pauses and less when the conversation is flowing. It won't talk over people.
- **Yield on overlap** — If you start speaking while Rebel is responding, it stops and waits. No more "sorry, go ahead" moments.
- **Live captions** — A caption overlay shows what Rebel is hearing and thinking, so you can follow along without surprises.

### Enabling Participation

Active participation builds on the interactive avatar feature. When the avatar is enabled for a meeting, Rebel can both respond to direct questions (see Q&A below) and proactively contribute when it has relevant input.

Configure participation behavior in **Settings → Meetings**.


## Real-Time Meeting Coaching

Rebel can coach you during meetings — surfacing insights, suggestions, and reminders at conversationally relevant moments rather than interrupting at random intervals. Live coaches are set up in the same place as your [Operators](library://rebel-system/help-for-humans/operators.md).

### How Coaching Works

Instead of contributing on a fixed schedule, Rebel evaluates the flow of conversation and speaks up when it has something genuinely useful to add. A quality gate scores each potential contribution — if it doesn't meet the bar, Rebel stays quiet. The result: fewer interruptions, higher signal.

Coaching might surface things like:
- A question you planned to ask that hasn't come up yet
- Context from a previous meeting that's relevant to the current discussion
- A decision that needs confirming before the meeting ends

### Exec Strategy Coach

For leadership meetings, strategy sessions, and executive conversations, the **Exec Strategy Coach** skill takes a more structured approach:

- **Socratic questioning** — Prompts you to think through assumptions and blind spots
- **Blind-spot surfacing** — Flags perspectives or risks that haven't been discussed
- **Commitment-driving** — Helps ensure decisions get made and next steps are clear

Enable this skill in your meeting settings when you want a more active thinking partner during high-stakes conversations.

### Clearing the Coach

When a meeting ends, you can clear the coaching context. This resets any meeting-specific state so it doesn't carry over into your next conversation.


## Interactive Q&A During Meetings

During a meeting, Rebel joins as the notetaker, and its displayed name is the name it uses in that meeting. You can ask the notetaker in the meeting chat. When the meeting bot has the interactive avatar enabled, you can also talk to Rebel during the meeting.

### Ask in the meeting chat

Start your message with the name shown for the notetaker in the meeting and a comma, for example, "Spark, what did we decide?" (Spark is a fictional example.) You can also put "@" before that displayed name, such as "@Spark …". This chat prefix is separate from the spoken trigger word: say "Rebel" by default, or your configured trigger word, to ask aloud (see below). Replies appear in the meeting chat for everyone. The notetaker introduces itself once after it joins and is ready. Silent and local recording modes are record-only and do not answer.

You can ask follow-up questions in the same meeting; Rebel does not limit how many questions you can ask.

### Ask aloud

**To get Rebel's attention:**
- Say "Rebel" (or your configured trigger word) to interrupt or get a response
- When Rebel has something to say, the avatar shows a "ready to speak" animation
- Say "go ahead" to let Rebel speak, or it will wait for you

**Visual cues:**
- **Static avatar:** Rebel is listening
- **Pulsing animation:** Rebel is thinking about a response
- **Slow rotation:** Rebel has a response ready — say "go ahead"
- **Active animation:** Rebel is speaking

**Long responses:** Rebel chunks long answers for natural delivery. You can interrupt between chunks by saying the trigger word again.

**No more getting cut off:** Rebel waits for natural pauses before responding, so you won't be interrupted mid-sentence. No more "wait, I wasn't fin—" moments.

Configure the trigger word and response mode (voice or chat) in **Settings → Meetings**.

With your own OpenAI key added, spoken meeting answers use a faster voice path: simple questions can be answered aloud in about two seconds. They use the meeting and, when you permit it, your wider sources. Without that key, your existing meeting answers keep working as before. Add keys in [Settings → Agent & Voice](rebel://settings/agents).


### Knowledge Q&A Toggle

Answers start with the current meeting transcript. By default, Rebel answers from this meeting only.

The saved default is initially Off. To let new meetings also use your notes, past meetings and Connectors such as email and calendar, enable **Also answer from my notes and Connectors** in **Settings → Meetings**. This saved default applies to new meetings.

During a meeting, the brain button (🧠) in the recording indicator at the top of Rebel's title bar controls wider context for that meeting:

| Setting | What Rebel Can Answer From | Example |
|---------|---------------------------|---------|
| **Off** | Only what's been said in this meeting | "What did Sarah just say about the deadline?" |
| **On** | Your notes, past meetings and Connectors | "What deadline did we agree on in last week's meeting?" |

**How to use it:**

1. When Rebel is recording, click the brain button in the recording indicator at the top of Rebel's title bar
2. When enabled, the icon highlights to show Knowledge Q&A is active
3. Meeting participants can ask questions like "Spark, what was the budget we discussed last month?"
4. Rebel searches the enabled sources and speaks (or chats) the answer

The brain choice is for this meeting only. It survives a connection recovery and an app restart. To change the saved default for new meetings, use **Also answer from my notes and Connectors** in **Settings → Meetings**; changing that saved default during a meeting affects new meetings, not the one already under way.

**Privacy consideration:** Answers that use wider context are checked against your Safety Rules before they are shared with everyone in the meeting — either spoken aloud or posted in the meeting chat. You can review those rules in [Settings → Privacy & Safety](rebel://settings/safety#safetyRules). Only enable this when you're comfortable sharing information from your notes, past meetings or Connectors with the current participants.

Meeting questions look things up, including when you ask aloud. If an answer is withheld, the notetaker directs the question back to its owner.

Anyone in the meeting can ask Rebel to do work, such as drafting a follow-up. Rebel passes the captured request to the meeting owner’s Rebel app, where the owner’s usual permission settings decide whether it runs, is blocked or needs approval. Any approval request appears in the owner’s Rebel, where the owner can read the full request, the meeting and the name the participant gave, which is unverified. Choosing **This conversation** there applies to this meeting. Results stay private in the owner’s Rebel and aren’t posted back to the meeting automatically; a send or share someone explicitly asks for still follows the owner’s usual permissions.

**When it's useful:**
- Client calls where you need to reference past agreements
- Team meetings where historical context helps
- Recurring meetings where you want to recall previous decisions

**When to leave it off:**
- Meetings with external parties where your notes, past meetings or Connectors contain sensitive info
- When you do not want Rebel to use your notes, past meetings or Connectors
- General meetings where transcript-only context is sufficient


## Meeting Status States

Here's what each status means and what action (if any) you should take:

| Status | Meaning | What to Do |
|--------|---------|------------|
| **Scheduled** | Bot will join at your meeting time | Nothing needed — it's queued up |
| **Dispatching** | Bot is being created | Wait a moment |
| **Joining** | Bot is connecting to the meeting | May need host to admit from waiting room |
| **Recording** | Actively capturing your meeting | Meeting in progress |
| **Processing** | Transcript is being generated | Usually 1–5 minutes after meeting ends |
| **Upgrading** | Enhanced transcript in progress | May take a few more minutes for higher quality |
| **Complete** | Ready to view | Check your space for the transcript |
| **Failed** | Something went wrong | See troubleshooting below |
| **Missed** | The meeting ended with no transcript | See [Missed meetings](#missed-meetings) below |

**About transcript upgrades:** Rebel captures a basic transcript immediately using closed captions. A higher-quality version is then generated in the background using AI-powered cleanup — improving accuracy, formatting, and readability while extracting decisions and open questions. This "upgrading" phase usually completes within a few minutes but can take up to 3 hours in rare cases. Both versions are usable; the upgrade makes it significantly easier to work with.


## Missed meetings

A past calendar meeting is labelled **missed** when Rebel has no transcript for it after the meeting ended. If a notetaker is still actively recording or processing, Rebel keeps it out of **missed** until that finishes.

A meeting stays **scheduled** (not missed) if a notetaker was still on its way, is actively recording, or the transcript is still processing.

Rebel is more accurate about this now — trying to send a notetaker no longer hides a genuine missed meeting. If a transcript turns up later, the status updates automatically.


## After the Meeting

When the meeting ends:

1. **Transcript saved** — Open the meeting file in **Library → Chief of Staff** for the transcript link. If you had no prep, Rebel creates the meeting file after a call with the notetaker, Rebel's desktop recording, or a recording from your phone or watch.
2. **AI summary generated** — Key points, action items, decisions, and participants extracted
3. **Your next steps surfaced** — Rebel adds Actions only for things that need you: your own next steps, requests you need to send to hand work off, and follow-up drafts. Review them in Actions.

If you promised an email, the Action can include a prepared draft. Choose **Start**, make your changes and **Send** when it is ready.

### Recaps for everyone who came

After a meeting the notetaker joined, Rebel drafts a recap email for each person it saw there: the outcome, what is theirs, what is still open and what changed since last time, under a picture of the meeting map that links to the full map. Nobody who only appeared on the invite gets one. The drafts wait together as one Action in **Needs you**. Choose **Start** to open the conversation that holds them, change anything you like, and send each one from your own mailbox. Nothing is sent without you.

### How it went

Each morning, Rebel's **Daily meeting check** looks back at yesterday's saved meetings. It adds a private **How it went** note to each meeting file: the agenda, decisions, owners and one suggestion for next time. It is about the meeting, not a ranking of people. In Calendar, **Week** sums up last week and **Table** has a column for it. You can add the suggestion to the next agenda with one tap.

### Keep the meeting map close

The meeting conversation's **Meeting map** follows topics, decisions and open questions as people talk, usually updating about every two minutes. **Pin** keeps it in sight. If an update fails, the last map stays marked **Paused** until an update succeeds. Your own **My notes** stay as you wrote them. Afterwards, **Open the meeting map** in the meeting file takes you back to the conversation with its map pinned.

The notetaker's video tile can show decisions, actions and open questions to the room. Use the board icon beside **Listen / Coach / Join in** to hide or restore it. With wider context on, you can also ask it to show a saved app, then ask for the board back.

During the meeting, Rebel builds a structured understanding of the conversation — tracking topics, decisions, and questions as they happen. This feeds into richer post-meeting analysis and more useful Q&A answers.

**Note:** Transcript quality may improve a few minutes after the meeting ends as AI-powered cleanup processes the full recording.


## Local Fallback Recording

If cloud transcription is unavailable (network issues, service outages), Rebel automatically falls back to local recording:

- **Automatic:** No action needed — Rebel detects the issue and switches seamlessly
- **Where stored:** Local recordings are saved in your workspace alongside cloud transcripts
- **Quality:** Local recordings capture the full audio but may have simpler speaker identification

When cloud service is restored, Rebel will use cloud transcription for future meetings. Your meetings are captured either way.


## How the Notetaker Works Behind the Scenes

The notetaker runs as a cloud service, not on your computer. When you send a notetaker to a meeting, Rebel's backend dispatches a bot that joins as a participant.

- **Cloud-based capture** — Rebel sends your meeting request to the backend, where the notetaker bot is launched.
- **Infrastructure** — The notetaker uses a Mindstone backend service (Cloudflare) and Recall.ai for meeting capture. Meeting data is temporarily processed through these services to generate your transcript.
- **Data flow** — Your meeting link is sent to the backend, which dispatches a bot to join. The bot captures audio and generates a transcript, which is then downloaded to your computer and saved in your workspace.
- **Temporary storage** — Meeting metadata and limited meeting artifacts (such as chat messages used for interactive features) are stored temporarily (up to 7 days) for coordination — for example, to avoid duplicate bots when multiple Rebel users are in the same meeting. Transcripts are not permanently stored on the backend.
- **Local fallback** — If the cloud service is unavailable, Rebel falls back to a local capture method. This fallback still uses cloud services for transcription processing.
- **Security** — Each bot session uses a unique security credential so only you (and other Rebel users in the same meeting) can retrieve the transcript.

For full details on data handling, see the [Privacy Policy](library://rebel-system/help-for-humans/Rebel-privacy-policy.md).


## What's in a Transcript

Transcripts include:
- Meeting title (enriched from your calendar event when available), date, and duration
- Participant list
- Full timestamped transcript with cleaned-up formatting
- AI-generated summary
- **Decisions** — Key decisions made during the meeting, extracted automatically
- **Open questions** — Unresolved questions or items that need follow-up

The transcript is cleaned up automatically after the meeting — filler words are reduced, speaker attribution is improved, and the text is formatted for readability. The raw capture is preserved; the cleanup makes it easier to scan and reference later.


## Meeting Prep

Before a meeting, ask Rebel to prepare you:

> "Prep me for my 2pm meeting with Sarah"

Rebel will:
- Look up who's attending
- Check your recent interactions with them
- Surface relevant context from your spaces
- Suggest talking points

Click (or tap) the meeting in **Calendar**, or open **Library**, go to your **Chief of Staff** space and open the file named after the meeting. A meeting that moved to another day still opens the same file. For your own meetings, the file's header holds the meeting's name, which you can edit to rename it in your calendar, and **Delete event**, with Undo for a moment afterwards. The file holds your prep, **My notes** and a transcript link added after the call. Its filename ends in `-prep.md`, even for a call with the notetaker or Rebel's desktop recording that had no prep. **Actions from this meeting** is a list of links inside the file; the action items themselves live on Rebel's **Actions** page, each with a link back to the meeting file. Less filing, more remembering why you agreed to things.

**My notes** is yours: type there yourself, or ask Rebel in the **meeting companion** — the conversation Rebel opens for the meeting — to “note that…” and it adds your note there. Speaking to the notetaker in the call is a separate conversation. Rebel never changes your notes otherwise. When Rebel analyzes the transcript afterward, it uses your prep and notes to compare what you intended to discuss with what actually came up.

The weekly and monthly briefing automations also classify each meeting relative to your goals—flagging whether it's productive, a blocker, noise, or travel—so your prep reflects what actually matters. Weekly briefings check previous briefings for follow-up accountability, surfacing anything that slipped through the cracks.


## Transcript Storage

Transcripts are routed to your spaces based on meeting type:

| Meeting Type | Default Location |
|--------------|------------------|
| 1:1 meetings | Chief of Staff space |
| Group meetings | Team or Company space |

Configure routing in **Settings → Meetings → Transcript storage**.

Either way, an existing meeting file in **Library → Chief of Staff** links to the transcript. For a meeting with the notetaker, Rebel's desktop recording, or a recording from your phone or watch, Rebel creates that file after the call if you had no prep.


## Recording In-Person Meetings

For a conversation in the room, you can import a Plaud transcript or record directly with Quick Capture.

### Plaud

Connect Plaud under **Settings → Meetings → Voice recorder**, record as usual, then sync through the Plaud app. Plaud transcribes the recording; Rebel imports that finished transcript and files it with your other meetings. Your Voice provider in Rebel is not used for Plaud.

If Plaud has not made a transcript yet, Rebel shows the recording as **waiting** and checks again. After a day, an Action tells you what is missing. Open the Plaud app, let it finish transcribing, then choose **Sync** in Rebel. There is no Retranscribe action in Rebel, because it no longer runs a competing transcription pass over Plaud recordings.

### Quick Capture

Open the Notetaker menu at the top of Rebel and choose **Record from mic**. Quick Capture records a voice note with the current Voice provider—including your Rebel plan or OpenRouter—and shows progress while long recordings are transcribed in several pieces.

On success, the transcript and audio are filed in your meeting destination. If transcription fails, Rebel keeps the WAV and offers **Show file** in the error. The provider may have had a bad day; your only copy of the recording needn't join it.

For setup and troubleshooting, see [Voice Recorders](rebel://library/rebel-system%2Fhelp-for-humans%2Fvoice-recorders.md).


## External Providers

Already using Fireflies or Fathom? Rebel can import transcripts from these services:

1. Go to **Settings → Meetings**
2. Select your provider and enter your API key
3. Click **Connect**
4. Click **Sync now** to import recent transcripts

Imported transcripts get the same AI analysis as native recordings.

When the **Source Capture** automation later files information from a meeting into memory, Rebel checks the note's source details and folder location. If something is wrong, it requests one corrected version; if that still fails, it keeps a note rather than quietly throwing the capture away. This check is separate from transcript syncing itself.

### How Sync Works

- **Automatic sync:** Rebel checks for new transcripts every 30 minutes in the background
- **Manual sync:** Click **Sync now** in Settings → Meetings to import immediately
- **Where they go:** Open **Library → Chief of Staff**. Follow the transcript link in an existing meeting file, or open the imported transcript there.

### Troubleshooting External Providers

**Fireflies issues:**

| Problem | Solution |
|---------|----------|
| "Invalid API key" | Regenerate your API key at fireflies.ai and re-enter in Settings |
| Sync finds no meetings | Check that your Fireflies account has transcripts from recent meetings |
| Rate limit errors | Wait 15–30 minutes, then try again — Fireflies limits API requests |
| Missing older meetings | Rebel imports recent transcripts; very old meetings may not appear |

**Fathom issues:**

| Problem | Solution |
|---------|----------|
| "Invalid API key" | Get a fresh API key from Fathom's settings and re-enter |
| "Meeting not found" | Ensure the meeting was recorded with Fathom (not another service) |
| Partial transcript | Fathom API returns what's available; check Fathom directly for full content |

**Interrupted imports:**

If a transcript import is interrupted — for example, by closing Rebel mid-sync or a temporary network issue — it won't stay blocked. The next time Rebel starts or you click **Sync now**, any incomplete imports are automatically retried. You don't need to do anything special to recover; just restart and sync again.

**General tips:**

- **Already imported:** Rebel tracks which transcripts it's already imported to avoid duplicates
- **Check your Actions:** Imported transcripts appear in your Actions after AI analysis completes
- **Provider limits:** Some providers limit how many transcripts you can fetch per time period


## Shared Meetings

When multiple people in the same meeting use Rebel, only one notetaker joins (not one per person). Everyone who requested a notetaker receives the same transcript to save in their own workspace.

**Collaborator access:** If someone else's Rebel is already recording a meeting you're in, you'll see a notification that their bot is active. You'll automatically receive the transcript too — no need to send your own notetaker. The transcript saves to your workspace just like any other meeting.


## Avatar Selection

Choose which Rebel character represents you in meetings:

- **Dash** — The speedster
- **Glitch** — The hacker
- **Rogue** — The rebel
- **Scout** — The explorer  
- **Spark** — The creator (default)

Select your avatar in **Settings → Meetings**.


## Troubleshooting

### Bot Didn't Join My Meeting

| Possible Cause | Solution |
|----------------|----------|
| Calendar not connected | Go to **Settings → Connectors** and connect Google Workspace or Microsoft 365 |
| Meeting has no video link | Only meetings with Zoom, Meet, or Teams links are detected |
| Meeting URL not recognised | Rebel recognises more link formats now, but the invite still needs a valid join URL — try pasting the link directly into the composer |
| Join mode set to "Ask me first" | Check title bar — you may need to click "Join with Rebel" |
| Auto-join on but no notetaker sent | Check the notetaker is on with Auto-join behaviour, your calendar is connected, and the invite has a recognised video link. If it keeps happening, send a bug report with diagnostics |
| Corporate security | Some enterprise Zoom/Teams accounts block external bots |

### Bot Stuck in Waiting Room

- The meeting host needs to admit the Rebel notetaker from the waiting room
- If the bot waits too long (more than 2 minutes), you'll see a warning in the title bar
- Some corporate meeting settings automatically reject unfamiliar participants

### No Transcript After Meeting

| Possible Cause | Solution |
|----------------|----------|
| Still processing | Wait 5–10 minutes — processing takes time after meeting ends |
| Check status | Look at the title bar or Settings → Meetings for current status |
| Stuck on "Upgrading" | Transcript upgrade can take up to 3 hours; basic transcript is usually available sooner |
| Connection issue | If cloud transcription failed, check for a local fallback recording |
| Brief network blip during save | Rebel now retries saving the transcript instead of treating a momentary drop as final — give it a few minutes before assuming it's lost |
| Check your Actions | Look in your Rebel Actions for error notifications |

### Transcript Quality Issues

- **Speaker names wrong:** Rebel uses meeting platform captions; speaker identification varies by platform
- **Missing sections:** If someone's audio was poor, those portions may be less accurate
- **Upgrade pending:** Wait for the "Upgrading" status to complete for best quality

### Transcript Stuck on "Upgrading"

The enhanced transcript upgrade usually completes within minutes, but can take up to 3 hours in rare cases:

- **Check progress:** The status indicator shows current state
- **Use basic version:** The initial transcript is immediately available and usable
- **Wait it out:** Most upgrades complete within 30 minutes
- **If it's been hours:** The basic transcript is your fallback — it's still useful

### Missing Meetings on Home

- Ensure your calendar is connected (Google Calendar via Google Workspace integration)
- Only meetings with video links (Zoom, Meet, Teams) appear in the Today's Meetings section
- Check that the meeting is on your primary calendar
