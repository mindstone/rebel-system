---
description: "How Plaud transcript sync and Rebel's Quick Capture recorder handle in-person meetings, finished transcripts and recoverable audio"
last_updated: "2026-08-29"
---

# Voice Recorders

For a conversation happening in the room, Rebel offers two routes: connect Plaud and import the transcript Plaud has already made, or use **Quick Capture** to record from your computer's microphone.

## See Also

- [Voice and Audio](rebel://library/rebel-system%2Fhelp-for-humans%2Fvoice-and-audio.md) — Voice providers, dictation, and audio settings
- [Meetings and Notetaker](rebel://library/rebel-system%2Fhelp-for-humans%2Fmeetings-and-notetaker.md) — Video meetings, imports, and meeting transcripts
- [Spaces](rebel://library/rebel-system%2Fhelp-for-humans%2Fspaces.md) — Where transcripts and successful recording audio are stored
- [Actions](rebel://library/rebel-system%2Fhelp-for-humans%2Factions.md) — Where meeting follow-ups appear

## Plaud Devices

Plaud devices such as NotePin, Note, and NotePro sync through Plaud's cloud. Record on the device, open the Plaud app, and let Plaud upload and transcribe the recording. Rebel imports Plaud's finished transcript; it does not download the recording and transcribe it again.

Your Voice provider in Rebel therefore does not affect Plaud imports.

### Setup

1. Open **Settings → Meetings → Voice recorder**.
2. Choose **Connect Plaud** and sign in on the Plaud connector card. If you already signed in through Connectors, choose **Enable recording sync** on the Plaud row instead.

### After you record

1. Upload the recording in the Plaud app and let Plaud finish the transcript.
2. Leave Rebel open. It checks for finished transcripts every 15 minutes by default and files them in **Library → Private Space**.

If a transcript is missing, check that it is finished in the Plaud app. If Meetings says sync is paused, choose **Sign in again**. Rebel checks again automatically.

Recordings you make while Rebel can't reach Plaud, or while you need to sign in again, aren't lost. The Plaud row in **Settings → Meetings → Voice recorder** says they are waiting, and Rebel imports them once Plaud is back.

## Quick Capture

Quick Capture is Rebel's built-in voice-note recorder. Open the Notetaker menu at the top of Rebel and choose **Record from mic**. Speak for as long as you need, then stop the recording.

Quick Capture uses whichever Voice provider you configured in Rebel. That includes your Rebel plan, OpenRouter, your own provider key, and supported on-device transcription. Long recordings are handled in several pieces at once, with visible **Transcribing n of total…** progress.

### Where the recording goes

On success, Rebel saves the transcript in your configured meeting transcript destination and keeps the audio beside it.

If transcription fails, Rebel keeps the original WAV instead of throwing away the only copy. If **Show file** is there, choose it to reveal the recording on your computer. You can preserve or transcribe it elsewhere while you sort out the Voice setting or provider error.

If a recording has no sound, or Rebel can't make out any words in it, Rebel tells you which. It doesn't save an empty transcript or add a meeting to your Calendar. If **Show file** is there, your recording is kept and the button takes you to it. If Rebel can't confirm the recording was kept, the message says so and there is no **Show file**. A recording with no sound isn't sent for transcription.

If you selected an on-device provider and it fails, Rebel tells you. It does not silently send that recording through a managed cloud key. You can choose a different provider in **Settings → Agent & Voice → Voice & Audio** and make a new recording when you are ready.

### Quick Capture troubleshooting

| Problem | What to do |
|---------|------------|
| **Record from mic** cannot start | Check microphone permission, then try again |
| Transcription failed | If **Show file** is there, choose it first so you know where the kept WAV is. Then check **Settings → Agent & Voice → Voice & Audio** |
| "No sound was recorded…", or **No sound recorded** in the meeting bar | Check that your microphone is on and that your computer's settings allow Rebel to use it, then record again |
| "Couldn't make out any words…", or **No words found** in the meeting bar | If **Show file** is there, choose it and play the recording to check it. Then move closer to the microphone and record again |
| On-device model is not ready | Download or repair it in **Settings → Agent & Voice → Voice & Audio**, or explicitly choose another provider |
| A long recording seems busy | Leave Rebel open; the progress count shows completed pieces |

## Transcript notes

In-room recordings usually contain one mixed audio stream, so they may not have reliable speaker labels. The resulting transcript still follows the same storage and meeting-analysis workflow as other meeting sources.

If you recorded a call twice, say with Notetaker and Plaud, Rebel keeps one meeting with both transcripts when the times or what was said show it was the same call. A Plaud import or Quick Capture transcript that matches no calendar event and no meeting Rebel already has gets its own meeting. Rebel names the meeting from what was said, not "Plaud Recording" or the time it started. Open its file in **Library → Private Space** for the transcript link, notes and meeting map. Rebel files each recording once, even if you sync again.
