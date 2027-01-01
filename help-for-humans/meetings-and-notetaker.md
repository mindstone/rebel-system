---
description: "How Rebel captures online and in-person meetings, including Plaud transcript imports, Quick Capture recovery, meeting prep, and follow-up"
last_updated: "2026-12-27"
---

# Meetings and Notetaker

Rebel can join your video meetings as a notetaker, capturing transcripts and generating summaries automatically. It also helps you prepare for meetings with contextual briefings.


## See Also

- [Actions](rebel://library/rebel-system%2Fhelp-for-humans%2Factions.md) — Find meeting follow-up in your Actions
- [Spaces](rebel://library/rebel-system%2Fhelp-for-humans%2Fspaces.md) — Where transcripts are stored
- [Settings and Configuration](rebel://library/rebel-system%2Fhelp-for-humans%2Fsettings-and-configuration.md) — Customize meeting behaviour in Settings
- [Automations](rebel://library/rebel-system%2Fhelp-for-humans%2Fautomations.md) — Trigger workflows automatically when transcripts arrive
- [Voice Recorders](rebel://library/rebel-system%2Fhelp-for-humans%2Fvoice-recorders.md) — Plaud and Quick Capture setup and recoverable audio
- [The Open Build](rebel://library/rebel-system%2Fhelp-for-humans%2Ffair-source-and-open-source-build.md) — In the open build the recorder is a one-time add-on you install yourself, using your own recording account


## Getting Started

Open **Settings → Meetings**. Meeting Notetaker starts off on a new profile.

1. Choose an avatar under **Meeting Notetaker** to turn it on.
2. Choose when it can join. **Join only when I ask** lets you invite it to one meeting at a time. **Ask me first** and **Auto-join** also turn on meeting detection.

Your choice takes effect as soon as it saves. Use **Turn off notetaker** to stop new invitations and detection. You can still stop a recording in progress and find its notes. **Record from mic** is available in **Notetaker options** whenever the menu is idle.

In **Ask me first** and **Auto-join**, Rebel detects video meetings on Zoom, Google Meet, and Microsoft Teams. Rebel recognises more meeting-link formats than before — additional Zoom and Teams URL shapes, including some it used to skip. Day boundaries and timezone handling are also more accurate, so today's meetings land on the right day even around midnight or when daylight saving shifts.

The notetaker joins as a participant, records the conversation, and saves a transcript to your workspace when the meeting ends.

While a meeting is being recorded by the notetaker, your phone, your watch or another computer, it shows as in progress at the top of Rebel on your computer and in the green bar on your phone. Open its notes from either place once it has them.

### Choose what the Notetaker does

Both of these choices are on by default for a new profile and for an existing profile without a saved choice:

- **Recap emails** — choose **Don’t write them**, **Draft them for me** (the default) or **Send them for me**. Your Safety Rules still apply.
- **Share live notes** — let the notetaker automatically show highlights to attendees on its video tile. Turn sharing off to clear those highlights while your private notes can still update in Rebel.

Turning one choice off leaves the other unchanged. Rebel keeps both saved choices when you turn the notetaker off and back on. Once the Notetaker is on, these rows appear in **Settings → Meetings**. Change them there.

**Open-source build:** The managed notetaker above isn't included there — you install a local recorder add-on instead. See [The Open Build — The meeting recorder](library://rebel-system/help-for-humans/fair-source-and-open-source-build.md) for the one-time **Set up recorder** flow in [Settings → Meetings](rebel://settings/meetings).


## Sending a Notetaker

Tell meeting participants that Rebel will record before you send the notetaker or schedule it to join. If you use Auto-join, tell participants before it joins. Your join mode tells Rebel when to offer or send the notetaker.

| Join Mode | Behavior |
|-----------|----------|
| **Ask me first** | Rebel prompts you before joining — you can configure how many minutes before the meeting to show the prompt |
| **Auto-join** | Rebel automatically sends a notetaker to meetings with recognised video links. From 24 hours before a meeting, Rebel books the notetaker in advance, as long as Rebel is open and online on your computer; if it isn't then, Rebel books the notetaker once it is. Once booked, it joins even if your laptop is closed. For a meeting 15 minutes or less away, Rebel tries to join at the start instead. |
| **Join only when I ask** | Rebel sends nothing automatically. Choose **Join this meeting** on the calendar, paste a meeting link and select **Send now**, or give Rebel the link in chat and ask it to send the notetaker. |

Click **Join with Rebel** to send the notetaker immediately.

**Paste a meeting link:** You can also use **Paste a meeting link** to schedule a notetaker instantly — no calendar sync required. Rebel accepts a wider range of Zoom, Google Meet, and Teams link formats than before. Handy for ad-hoc meetings or links someone sends you in Slack.

**Pre-scheduled meetings:** If a notetaker is already scheduled for an upcoming meeting, you'll see a "pre-scheduled" indicator in the meeting preview. Rebel prevents duplicate bots from being scheduled for the same meeting.

**Personalized notetaker:** The notetaker joins with a friendly name based on your first name (e.g., "Alex & co.") so other participants know who requested it.

### Choose from the calendar

On an upcoming video meeting, the notetaker’s status shows what will happen, and clicking it changes that date. Click **Will join** to skip that date; it then reads **Skipping this meeting**. Click it again to ask Rebel to join. If you see **Join requested**, Rebel has your request. Your computer books the notetaker from 24 hours before the meeting while Rebel is open and online there, so a request made days ahead stays **Join requested** until then. For a meeting 15 minutes or less away, Rebel tries to join at the start instead.

If Rebel knows a colleague has already booked a notetaker for the meeting, the card says **Colleague’s notetaker**. Skipping the date or series only affects your own notetaker: your colleague’s still joins. If you choose to join again, the card shows **Colleague’s notetaker** while theirs is still booked. Your default coach (the one that gives you tips during a call) won’t start by itself on a colleague’s notetaker, but you can still pick a coach for this meeting.

If the organiser updates the meeting link, Rebel can move your notetaker to the new link, even while your computer is closed if you use [Rebel’s cloud](cloud-continuity-and-mobile.md). If the link changes just before the meeting, the notetaker may still have the old link.

If the card says **Not booked yet**, Rebel is still trying to book the notetaker. If it says **Won’t join**, Rebel has stopped trying for that meeting. The card shows the reason when one is available.

For a recurring meeting, open its details and choose **Skip series**. Want notes just this Tuesday? Click **Series skipped** on Tuesday’s meeting. The rest of the series stays skipped. Choose **Allow this series again** to go back to your usual settings.

With **Ask me first** or **Auto-join**, open **Settings → Meetings → Calendars the notetaker can join** on your computer. All calendars start on. After you pick some, any calendar you add later starts switched off; switch it on in the same list. You’ll still see meetings on calendars you turn off, and you can click **Calendar off** to ask Rebel to join just that date.

Once your notetaker reaches the meeting, the status shows where it is. **Waiting to be let in** means someone in the call needs to admit it. **In the meeting** means it’s there. **Not in the meeting** means it isn’t in the call now.

After a meeting, **Joined** or **Didn’t join** appears when Rebel can confirm what happened. Otherwise the status stays blank.

#### Choose a coach for a meeting

Click the lightbulb beside an upcoming meeting, on your computer or in the browser, to choose a live coach for it (see [Real-Time Meeting Coaching](#real-time-meeting-coaching)). Rebel saves the choice for that date and starts coaching privately when the notetaker joins. Picking a coach also sends the notetaker to that meeting. Choose **No coach** for notes only, **Edit** to change the coach's instructions, or **Make a coach** to create your own. Coaching runs while Rebel is open on your computer. If the coach you chose has since been deleted or renamed, the meeting bar says so and Rebel just takes notes; pick another there.

To use the same coach in every meeting your notetaker joins, and in calendar meetings you record on your computer, choose a **Default coach** in **Settings → Meetings**. It guides your prep for calendar meetings too. A calendar choice takes priority, including **No coach** for a meeting where you just want notes.

**Coaches can use your memories**, also in **Settings → Meetings**, is on by default: your coach's private tips can draw on your notes, files and past meetings. Turn it off and the coach won't look in them for its tips; it works from what's being said and your prep. What Rebel says or posts in the meeting follows that meeting's brain button (🧠) instead (see [Knowledge Q&A Toggle](#knowledge-qa-toggle)).


## During the Meeting

The title bar shows the notetaker's status:

- **Dispatching** — Bot is being created
- **Joining** — Waiting to be admitted (may need host approval)
- **Recording** — Actively capturing the meeting

If the bot waits too long in a waiting room, you'll see a warning. Some meetings require the host to admit participants manually.

**Error banners:** If something goes wrong, an error banner appears. You can dismiss these banners once you've acknowledged them.

### Live meeting board

In the meeting conversation, ask Rebel to share a live board. People with the link can follow the board and recent captions. On a Retro, Sprint planning or Parking lot board, guests can enter a name and add and change their own cards from the start. A Decisions & actions board is watch-only until you turn on **Guests can edit**, next to **Copy link** on the board; turn it off to make any board watch-only. Asking Rebel to make a shared link view-only also turns off **Guests can edit** on the meeting's board. Sharing ends when the notetaker leaves or after 12 hours. This live surface is separate from a published conversation snapshot. Once a board is open, hosts can switch between Retro, Decisions & actions, Sprint planning, and Parking lot using the Board type menu on the card or by typing a request to the notetaker in meeting chat.

On a board people can edit, everyone can vote on a card with its up and down arrows. The card shows both counts, and yours as **Your vote**. Press your arrow again to take your vote back, or the other one to change it. To group cards in the same column, drag one onto another, or choose **Group with…** in the card's **…** menu. Grouped cards sit together, marked with how many cards the group holds, and **Ungroup** takes a card out again. Rebel reads the votes and groups when it writes up the board, but never sees who voted for what.

Once the board is shared, choose **Show in meeting** on the meeting card to put it on screen in the call as the notetaker's shared screen, so everyone sees it without opening the link. **Stop showing** takes it off screen. You can also just ask Rebel to show the board in the meeting; it puts the board on screen rather than posting a link in the meeting chat. If you share the whole conversation as a link, that link shows your messages and Rebel's replies, not just the board.

You can add and edit board notes from your phone or browser. Open the meeting conversation and select a card to edit it. **Undo** in the view's header puts back your last change across the board, and appears when you have a change to undo. The board has **Full screen** and a **⋯** menu for **Copy as picture**, **Download the data (CSV)** and **Save as PDF** where supported; on your computer these exports join the existing **App actions** menu. The PDF is a picture, with no selectable text. On iOS, exported files open the share sheet; on Android, pick a folder to save them. While the guest link is open, **Guests can edit** is also available on phone and browser, even when Rebel on your computer is closed or disconnected. **Board type**, sharing and **Show in meeting** still need Rebel open and connected on your computer. Changing the board type keeps people's saved notes. Cards can be marked **Open** or **Decided**.

You can also ask Rebel in the meeting conversation to add, change, move or remove a card, for example "put the points from this link on the board". Rebel changes just that card, and its cards stay on the board as the board keeps up with the meeting, the same as yours.

Select a topic on the meeting map to edit it where it sits. The editor shows who added it. Your private meeting map is separate from the board you share with guests.

### Show a story in the meeting

Ask Rebel to turn charts, tables or other views from any of your conversations into a story. Use **Previous step** and **Next step** to page through it, or choose **Present** for full screen. No slide software required.

When your notetaker is in the call, **Show in meeting** puts the current step on screen for everyone. Paging then moves the call along with you. **Stop showing** takes it off screen.

You can do this from your computer, your browser or your phone. To show it in the call from your browser or phone, keep Rebel open, connected and up to date on your computer. If more than one meeting is running, choose the meeting first.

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

### Posting in the chat without asking

The meeting mode menu on the meeting bar has three modes: **Listen**, **Coach** and **Join in**. In **Join in**, Rebel's notetaker (the bot that joins your call) raises its hand when it has a point, and waits for you to approve it. Once the notetaker is in your meeting, that menu also shows a switch, **Post in chat without asking**. It is for meetings that move too fast for you to approve each point: turn it on and Rebel posts its points straight to the meeting chat instead; the button then reads **Join in · Auto chat**, and the last post shows under the meeting bar.

- **Chat only.** Speaking out loud still needs your approval, every time.
- **Only this meeting.** Automatic posts use only what was said in this meeting. A point drawn from your notes or files still raises its hand and waits for you.
- **At your coach's pace.** When Rebel isn't busy speaking or answering, it posts the points your coach offers for the room. Your coach looks for one every two minutes, unless its own instructions set another pace, and also when someone asks a question or a decision is made.
- **Anyone can stop it.** The first time it is turned on, Rebel tells the room in the chat; anyone who types or says "stop" with its name turns the switch off for the rest of that meeting.
- **Your coach's own hello.** If your live coach's instructions have a section headed **Welcome message**, Rebel posts that text as its hello instead of the standard one, followed by the line about how to stop it. A chat message has room for about 500 characters, so a longer welcome is shortened.

Whether the switch starts on is one choice for every meeting: **When your coach has a point for everyone**, in **Settings → Meetings**. **Ask me first**, the default, starts it off; **Post in chat freely** turns it on each time a meeting goes into **Join in**. Once you flip the switch yourself, or someone in the meeting tells it to stop, the setting no longer changes the switch in that meeting. After a stop, you can still turn it back on yourself. Clearing the coach (see [Clearing the Coach](#clearing-the-coach) below) turns it off.


## Real-Time Meeting Coaching

Rebel can coach you during meetings — surfacing insights, suggestions, and reminders at conversationally relevant moments rather than interrupting at random intervals. Live coaches are set up in the same place as your [Operators](library://rebel-system/help-for-humans/operators.md).

To make your own coach, choose **Make a coach** in the Calendar's coach menu, or ask Rebel to make you one. Rebel asks four quick questions: which calls, how often to speak up, how to greet the room, and what to do before each call. Then it writes the coach, adds it to your Squadron and shows you the text. Already have a Role that knows the subject? Ask Rebel to turn it into a meeting coach; its own text stays as it is. Whatever the text says, Rebel always tells the room how to stop the coach.

To change a coach’s instructions, open its Role in Squadron and choose **Edit**. Describe the coach under **Who you are** and **What you help with**. Use **During the meeting** for when to speak up and what to say. Use **Before the meeting** for what Rebel should look up or think through when it prepares you for a calendar meeting you picked that coach for. Keep private prep instructions in that section. Add a **Welcome message** if you want the coach to greet the room in its own words.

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

### Meeting Assistant Coach

For everyday meetings, the **Meeting assistant** coach asks the questions the room has not got to yet: who owns a decision, when an action is due, a question that got talked past, a term half the room may not know, a risk nobody named, or what exactly was agreed. It asks one short, neutral question at a time, uses only what was said in the meeting, and stays quiet most of the time.

### Clearing the Coach

When a meeting ends, you can clear the coaching context. This resets any meeting-specific state so it doesn't carry over into your next conversation.


## Interactive Q&A During Meetings

During a meeting, Rebel joins as the notetaker, and its displayed name is the name it uses in that meeting. You can ask the notetaker in the meeting chat. When the meeting bot has the interactive avatar enabled, you can also talk to Rebel during the meeting.

### Ask in the meeting chat

Start your message with the name shown for the notetaker and a comma. If the name is Spark, type “Spark, what did we decide?” or “@Spark, what did we decide?” Everyone in the meeting can see the reply if Rebel is still allowed to post when it sends. The notetaker introduces itself once after it joins and is ready. Silent and local recording modes are record-only and do not answer.

You can ask follow-up questions in the same meeting; Rebel does not limit how many questions you can ask.

### Ask aloud

By default, the meeting owner can say “Hey” or “Hi” followed by their first name and “Rebel.” For a short answer, try “Hey Sam's Rebel, in one sentence, what did we decide?” If the owner set a custom trigger phrase such as Spark, try “Hey Spark, in one sentence, what did we decide?”

If the avatar is waiting for you to let it speak, say “Hey Sam's Rebel, go ahead” or “Hey Spark, go ahead.” To stop speech, say “Stop Sam's Rebel” or “Stop Spark.”

**Visual cues:**
- **Static avatar:** Rebel is listening
- **Pulsing animation:** Rebel is thinking about a response
- **Slow rotation** means Rebel has a response ready. Use the greeting and “go ahead” as shown above.
- **Active animation:** Rebel is speaking

Spoken answers can use the captions Rebel has from this meeting, including earlier decisions. After a reconnect, Rebel can use captions it kept or received again.

In [Settings → Meetings](rebel://settings/meetings), the owner can set the **Trigger phrase**. For standard desktop replies to spoken questions, turning off **Speak responses aloud** sends replies to meeting chat when Rebel is allowed to post.

With your own OpenAI key and a compatible avatar, Rebel can still answer aloud even when **Speak responses aloud** is off. The first answer can take longer. Add your key in [Settings → Agent & Voice](rebel://settings/agents).

If the voice connection fails before you hear anything, Rebel on desktop can answer in its usual voice. When Rebel's cloud is handling the meeting, check the shared meeting chat if you hear no answer or Rebel is still waiting for captions after joining or reconnecting. The cloud may reply there if it is still allowed to post when it sends.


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
4. Rebel searches the enabled sources.

The brain choice is for this meeting only. It survives a connection recovery and an app restart. To change the saved default for new meetings, use **Also answer from my notes and Connectors** in **Settings → Meetings**; changing that saved default during a meeting affects new meetings, not the one already under way.

**Privacy consideration:** Answers that use wider context are checked against your Safety Rules before they are shared with everyone in the meeting — either spoken aloud or posted in the meeting chat. You can review those rules in [Settings → Privacy & Safety](rebel://settings/safety#safetyRules). Only enable this when you're comfortable sharing information from your notes, past meetings or Connectors with the current participants.

Meeting questions look things up, including when you ask aloud. If Rebel is allowed to post in the meeting chat but can’t share an answer, it may ask you to follow up with the meeting owner. If posting is turned off before Rebel sends its reply, the chat gets no answer or handoff message.

Anyone in the meeting can ask Rebel to do work, such as drafting a follow-up. Rebel passes what they asked to the meeting owner’s Rebel app, and never takes it as the owner asking. Private work, such as notes and drafts, goes ahead under the same [permission settings](permissions.md) as the owner’s own requests. Before anything is sent, shared or deleted, Rebel is quicker to stop and ask the owner, who can say no. Any approval request appears in the owner’s Rebel, where the owner can read the full request, the meeting and the name the participant gave, which is unverified. Choosing **This conversation** there applies to this meeting. Results stay private in the owner’s Rebel and aren’t posted back to the meeting automatically; if someone in the meeting explicitly asks for a send or share, the owner is asked in the same way.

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

1. **Transcript saved** — Open the meeting file in **Library → Private Space** for the transcript link. If there's no meeting file yet, Rebel creates one when it saves the transcript.
2. **AI summary generated** — Key points, action items, decisions, and participants extracted
3. **Follow-up saved** — Rebel can save your next steps, requests to hand work off, and follow-up drafts as Actions. For a meeting you missed, Rebel can save an outcome worth knowing about, such as a signed deal, under **For you to know**. A meeting joins your conversations when you're on its list of people, you speak, or you recorded it yourself. It also does when Rebel can't tell who was there. Otherwise you can find its recap by choosing **Meeting recaps** under **Show** in the conversation filter. Rebel follows [your Actions guidance](library://rebel-system/help-for-humans/actions.md#what-goes-in-your-actions) when it decides what to file.

If you promised an email, the Action can include a prepared draft. Choose **Start**, make your changes and **Send** when it is ready.

### Recaps for everyone who came

After a meeting the notetaker joined, Rebel can prepare a recap email for each verified attendee it saw there. The email covers the outcome, what is theirs, what is still open and what changed since last time. A map image and link are included when a meeting map is available. Invitees who didn’t join are excluded, and the meeting platform may not identify every attendee.

Open the recap Action to read, edit and send the emails from your mailbox. With **Send them for me**, Rebel sends when your Safety Rules allow it, asks when it needs your approval and leaves blocked emails unsent. The Action marks itself done after every send is confirmed.

### Your meeting, from prep to follow-up

A calendar meeting has one conversation: open **Prep me**, come back when the recording starts,
or open it afterward and you return to the same place. Each date of a repeating meeting has its own.

When Rebel finds a video call link in the invite, the meeting card has **Join**, on your computer, the
web and your phone. It opens the call in your browser or the call's own app, and leaves anything you were
typing as it was. **Join** stands out from ten minutes before the start, except while
the notetaker is recording, and goes away once the card says **Meeting ended**. While Rebel records a
meeting on your computer, cards there and on the web have no **Join**: opening another tab in front of
the call can leave gaps in that recording. So can covering the call with another window, Rebel's
included, or minimising it. Keep the call visible, with its tab in front, until you stop. If there is no
**Join** at other times, or nothing opens when you press it, use the link in your calendar.

When your prep is ready, the meeting card has **Open prep** in its header, before, during and
after the meeting. It opens the prep file as a plain document, with its lists, web links and tables:
beside the conversation on your computer, in a file window on the web, full screen on your phone.
Once Rebel has checked how the meeting went, the same button shows **How it went** and its score,
such as **How it went · 5/7** (just **5/7** where space is tight and on your phone), and opens the
same file, where your private feedback is.

Rebel’s own prep opens with the key points. If Rebel is still working, the card says
**Preparing your meeting…**. If you see **Prep file is no longer available**, ask Rebel for fresh prep.
During a recording, the card folds to one line with **Recording**.
On your computer the recording controls sit on that line. On your phone they’re in the recording banner.
When the card has more to show, the arrow on the right folds it to one line or opens it again. Rebel remembers your
choice on your computer, your phone and the web until the meeting moves on: when the recording
starts or ends, the card goes back to how that part of the meeting starts.

Before a calendar meeting, Rebel can write you a short briefing, called prep: the key points, saved
in the meeting's file. It does this for meetings you're attending, including in-person and phone
meetings, whether or not you send the notetaker (Rebel's recorder that joins video calls). It includes
invitations you've marked maybe or haven't answered, and skips all-day entries. If automatic
prep is on and there's no prep yet, Rebel starts in the 15 minutes before the meeting. Prep can start
while your computer sleeps if **Cloud continuity** is on and your cloud is up to date. If you open
Rebel late, it can prepare when the recording starts. Prep runs quietly without a notification or a
sudden change of screen. A failed prep stays visible in the conversation for you to retry.

Your own calendar entries with nobody else invited start with automatic prep off, even with a video
link. So "Lunch with Sam" stays off if you never invited Sam. If you record one of these, Rebel can
still prepare when the recording starts, unless you or Rebel turned prep off for it. If someone else
set up the event, automatic prep starts on, even when the calendar doesn't show you the guests. You
can switch either kind.

To change it, open the meeting before it ends. Under its date you'll see **Automatic prep is on** or
**Automatic prep is off**: choose **Turn off** or **Turn on**. If the meeting repeats, pick **This
meeting** or **Entire series**. You can also ask Rebel, for one meeting or several: "Turn off prep for
my gym sessions this week." Rebel tells you which meetings it changed. It only changes this when you
ask, or when instructions you wrote ask, such as a weekly calendar clean-up. The last change wins,
whether you or Rebel made it.

With automatic prep off, Rebel also won't add a "Prep for …" reminder to your Actions, its to-do list
for you. Prep that has already started will finish, and a reminder already on the list stays there.
You can still ask for prep at any time: choose **Prep me** on the meeting and Rebel writes the
briefing then, or ask in a conversation.

### How it went

Each morning, Rebel’s **Daily meeting check** looks back at yesterday’s saved meetings.
By default, it covers the agenda, decisions, owners and one suggestion for next time.
In Calendar, **Week** sums up last week and **Table** shows each meeting’s result.

Ask Rebel to change your **Daily meeting check** to give you the feedback you want, with or
without a score. For example, “Change my Daily meeting check to suggest one thing I could
do differently next time and skip the score.”
Each check rewrites the whole **How it went** section.

When you edit the meeting file, use **Heading 3** (`###` in Markdown) for a heading within
a section. **Heading 2** (`##`) starts a new section.

### Your part

Rebel’s usual check includes **Your part** in **How it went**. It gives you one strength and one next step, with six checks
under **Checks and evidence**. It considers your role: attending a meeting doesn't mean you
had to chair it. There is no personal score and no comparison with colleagues.

If Rebel cannot be certain which recorded words are yours, it says **Not enough data** and
gives no personal feedback. Missing parts of the recording stay unknown, never a mark against you.

**How it went is private to you.** Rebel leaves it out when you share the meeting or send an agenda
and never uses it to draft the next agenda. **Add to the next agenda** uses only the meeting's
suggestion from How it went. Meetings already checked keep their existing feedback.


### Keep the meeting map close

The meeting conversation's **Meeting map** can follow topics, decisions and open questions as people talk, usually updating about every two minutes when updates are available. When nobody could tell from the words who took on a task, the map aims to say that the owner is unclear, in the meeting's own language, instead of guessing a name. It can still get one wrong, so check the owners before you act on them. If an update fails, the last map stays marked **Paused** until an update succeeds. **Pin** keeps the map in sight. Your own **My notes** stay as you wrote them. If a live map is linked, **Open the meeting map** in the meeting file takes you back to the conversation with its map pinned.

When **Share live notes** is on, the notetaker's video tile can show decisions, actions and open questions to the room when the meeting supports it. Use the board icon beside **Listen / Coach / Join in** to hide or restore it. A board you ask Rebel to share is separate from these automatic live notes. With wider context on, you can also ask it to show a saved app, then ask for the board back.

During the meeting, Rebel builds a structured understanding of the conversation — tracking topics, decisions, and questions as they happen. This feeds into richer post-meeting analysis and more useful Q&A answers.

**Note:** Transcript quality may improve a few minutes after the meeting ends as AI-powered cleanup processes the full recording.


## Record locally instead

While the Notetaker is joining, the meeting bar may offer **Record locally instead**. If joining fails, times out or is rejected, the same option is labelled **Plan B** when available. Choose the option to start recording from your computer and grant any permissions Rebel asks for. Check the meeting bar for the local recording indicator and its Stop button before relying on the recording.

If the Notetaker stops before local recording starts, you may miss audio in between. If local recording fails to start, Rebel shows a message explaining what happened. Local capture records on your computer. Rebel still uses cloud services to transcribe the audio and saves the transcript in your workspace. If the meeting bar says **No words found**, the transcription finished without finding any words. Rebel has no **Show file** for this kind of recording. For a record of the meeting, use your own notes or another transcript.


## How the Notetaker Works Behind the Scenes

The notetaker runs as a cloud service, not on your computer. When you send a notetaker to a meeting, Rebel's backend dispatches a bot that joins as a participant.

- **Cloud-based capture** — Rebel sends your meeting request to the backend, where the notetaker bot is launched.
- **Infrastructure** — The notetaker uses a Mindstone backend service (Cloudflare) and Recall.ai for meeting capture. Meeting data is temporarily processed through these services to generate your transcript.
- **Data flow** — Your meeting link is sent to the backend, which dispatches a bot to join. The bot captures audio and generates a transcript, which is then downloaded to your computer and saved in your workspace.
- **Temporary storage** — Meeting metadata and limited meeting artifacts (such as chat messages used for interactive features) are stored temporarily (up to 7 days) for coordination — for example, to avoid duplicate bots when multiple Rebel users are in the same meeting. Transcripts are not permanently stored on the backend.
- **Local capture** — When Rebel offers **Record locally instead** or **Plan B**, you can [record on your computer](#record-locally-instead). Transcription still uses cloud services.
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

Click (or tap) the meeting in **Calendar**, or open **Library**, go to your **Chief of Staff** space and open the file named after the meeting. Renamed meetings keep their original filenames. A meeting that moved to another day still opens the same file. For your own calendar meetings, the file's header holds the meeting's name, which you can edit to rename it in your calendar, and **Delete event**, with Undo for a moment afterwards. The file holds your prep, **My notes** and a transcript link added after the call. Its filename ends in `-prep.md`, even if the meeting had no prep. **Actions from this meeting** is a list of links inside the file; the action items themselves live on Rebel's **Actions** page, each with a link back to the meeting file. Less filing, more remembering why you agreed to things.

**My notes** is yours: type there yourself, or ask Rebel in the **meeting companion** — the conversation Rebel opens for the meeting — to “note that…” and it adds your note there. Speaking to the notetaker in the call is a separate conversation. Rebel never changes your notes otherwise. When Rebel analyzes the transcript afterward, it uses your prep and notes to compare what you intended to discuss with what actually came up.

The weekly and monthly briefing automations also classify each meeting relative to your goals—flagging whether it's productive, a blocker, noise, or travel—so your prep reflects what actually matters. Weekly briefings check previous briefings for follow-up accountability, surfacing anything that slipped through the cracks.


## Transcript Storage

Transcripts are routed to your spaces based on meeting type:

| Meeting Type | Default Location |
|--------------|------------------|
| 1:1 meetings | Chief of Staff space |
| Group meetings | Team or Company space |

Configure routing in **Settings → Meetings → Transcript storage**.

The meeting file in **Library → Private Space** links to the transcript. If you recorded the same call twice, the one meeting file links to both transcripts once both are saved and the times or what was said show it was the same call. An imported transcript, or an in-person recording that gave a transcript, gets its own meeting file if it matches no calendar event and no meeting Rebel already has, with the same notes and meeting map as your other meetings. A second sync still leaves you with one meeting. A transcript you paste into a conversation gets all of this too, once you ask Rebel to save it as a meeting note. If that meeting already has a transcript, Rebel adds yours to the end of that transcript's file and tells you where. Prefer them apart? Ask for its own file, and it stays one meeting.


## Recording In-Person Meetings

For a conversation in the room, you can import a Plaud transcript or record directly with Quick Capture.

### Plaud

Connect Plaud under **Settings → Meetings → Voice recorder**, record as usual, then sync through the Plaud app. Plaud transcribes the recording; Rebel imports that finished transcript and files it with your other meetings. Your Voice provider in Rebel is not used for Plaud.

If a transcript is missing, let Plaud finish it in the Plaud app. Rebel checks again automatically, and recordings made while Plaud couldn't be reached import once it is back. See [Voice Recorders](rebel://library/rebel-system%2Fhelp-for-humans%2Fvoice-recorders.md) for help with recording sync.

### Quick Capture

Open the Notetaker menu at the top of Rebel and choose **Record from mic**. Quick Capture records a voice note with the current Voice provider—including your Rebel plan or OpenRouter—and shows progress while long recordings are transcribed in several pieces.

On success, the transcript and audio are filed in your meeting destination. If transcription fails, Rebel keeps the WAV. If **Show file** is there, choose it to find the recording. The provider may have had a bad day; your only copy of the recording needn't join it.

For setup and troubleshooting, see [Voice Recorders](rebel://library/rebel-system%2Fhelp-for-humans%2Fvoice-recorders.md).


## External Providers

Already using Fireflies or Fathom? Rebel can import transcripts from these services:

1. Go to **Settings → Meetings**
2. Select your provider and enter your API key
3. Click **Connect**
4. Click **Sync now** to import recent transcripts

Imported transcripts get the same AI analysis as native recordings.

When the **Source Capture** automation later files information from a meeting into memory, Rebel checks the note's source details and folder location. If something is wrong, it requests one corrected version; if that still fails, it keeps a note rather than quietly throwing the capture away. This check is separate from transcript syncing itself.

When a new meeting note is saved from any recorder (Fireflies, Fathom, Plaud or Rebel Notetaker), Rebel also considers it once for the shared Spaces it might belong in, on your computer or in the cloud. Where a meeting might fit a Space but Rebel isn't sure it does, it asks you in [Actions](rebel://tasks) with the summary it would share, instead of sharing or skipping it quietly. Sensitive meetings stay private as before, and each save still follows that Space's saving permissions and your Safety Rules. Meetings saved before this change aren't considered automatically; you can still ask Rebel to share one.

### How Sync Works

- **Automatic sync:** Rebel checks for new transcripts every 30 minutes in the background. If a model on your computer is answering you at the time, the check waits until the reply ends
- **Manual sync:** Click **Sync now** in Settings → Meetings to import immediately
- **Where they go:** Open the meeting file in **Library → Private Space** to find the transcript link, notes and meeting map. If Rebel finds a calendar match, or already has a meeting for the same call, it uses that meeting. Otherwise it creates a meeting for the transcript and files it once.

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

Meeting notes usually don't need that button. If you close Rebel, or your computer goes to sleep, while Rebel is still writing them, open Rebel on that computer again, or wake it, within a week and it tries to finish them by itself. If the notes still don't come and the meeting is listed under **Automations → Runs**, choose **Retry** there.

**General tips:**

- **Check your Actions:** Once Rebel has reviewed the transcript, check for follow-up Actions and, for meetings you missed, **For you to know** updates.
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
| Meeting has no video link | Rebel may notice that a meeting has opened, but it only sends the notetaker when it can confirm the Zoom, Meet, or Teams link. If you have the link, paste it into Rebel chat and ask Rebel to send the notetaker |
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
| Notetaker connection issue | If the meeting bar offers **Record locally instead** while joining or **Plan B** after a failure, timeout or rejection, choose it and check that local recording starts. |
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
