---
description: "Setting a Finish line — a success criterion that tells Rebel when to stop"
last_updated: "2026-12-10"
---

# Finish Line

A Finish line is a short, written criterion that tells Rebel when to consider its work done. Set one when you want Rebel to stop precisely when your goal is met — not before, not after.

> **Trivia for the curious:** the "keep going until the goal is met" pattern has a nickname among AI folks — the **"Ralph Wiggum" loop**, after the cartoon kid who cheerfully keeps helping until someone confirms the job's done. We just call it the Finish line. It's less sticky, but it fits on a button.

---

## When to use it

- "I want Rebel to draft the email and stop, not generate five alternatives."
- "Research this topic until I have three citable sources, then stop."
- "Summarise the meeting notes and stop — no follow-up actions yet."

It's most useful when the default "this feels complete" judgment isn't precise enough for your situation. Setting a Finish line is an explicit choice, not a default — Rebel works fine without one.

---

## How Rebel uses it

The criterion becomes the dominant stop signal in Rebel's decision-making. When Rebel believes the Finish line is met, it stops — without asking for confirmation.

If it has not reached the Finish line, Rebel can keep working for up to three more tries, or ten in Unleashed mode. If it still stops short, it says so and asks whether to carry on.

> **Note:** There's no "Crossed the finish line" message yet. Rebel simply stops when the criterion is met. This is expected to improve in a future release.

---

## When a Squadron Role works through a plan

When a Squadron Role (any Role other than your Chief of Staff) makes a plan for a bigger piece of work, the plan says what "done" looks like. If you haven't set a Finish line of your own, Rebel uses those points instead: once it has an answer, it quietly checks the answer, and any text files it wrote along the way, against each point. It takes as long as that check needs.

If something is not done yet and Rebel can still fix it, it has another go, within the same number of tries as any other reply (three, or ten in Unleashed mode). If a point really can't be done, the reply says so in a plain sentence: what is missing and why. There's no checklist under the reply, and a check that couldn't run is never shown to you.

If Rebel can't confirm every point is met, a conversation you sent with **Send & done** stays visible instead of being filed away, so the gap doesn't slip out of sight. Your own Finish line always wins: when you've set one, Rebel works to that instead of the plan's points.

---

## Setting it on desktop

In the composer, click the **Flag** icon on the right side of the session controls.

- **Empty state:** outline Flag icon. Tooltip reads "Tell Rebel what finished looks like."
- **Click the icon:** an inline editor opens in the composer area.
- **Enter your criterion** (up to 500 characters), then **Save**.
- A **chip** appears above the composer showing "Finish line: {criterion}" — click it to edit again. Click the **×** on the chip to clear it.
- If you'd started typing a message but hadn't sent it yet, setting a Finish line no longer erases that draft — it stays put.

---

## Setting it on mobile

In an open conversation, tap **Set finish line** in the row just above the message box (beside **Review**, when Review is available).

- A sheet opens with a text field.
- Enter your criterion and tap **Save**.
- The same chip then shows your Finish line. Tap it to edit or clear.

---

## Setting it for Automations

In the **Automations** panel, open an automation's detail view.

- A **Finish line** field appears alongside the description editor.
- The criterion is inherited by every session this automation runs.
- Editing at the conversation level overrides the automation's default for that run specifically.

---

## Setting it via CLI or MCP

**CLI:**
```bash
rebel run -p "draft the Q3 brief" --finish-line "Brief is ready to send"
rebel chat --finish-line "Stop when 3 sources are gathered"
```

The `--finish-line` flag sets the criterion for that single run, overriding any session or automation default.

**MCP:**
```json
rebel_run_turn({ "prompt": "...", "finishLine": "Email is ready to send" })
```

---

## Precedence

When multiple Finish lines are set, the most specific one wins:

| Source | Precedence |
|---|---|
| Per-turn override (CLI / MCP) | Highest — applies to this run only |
| Session-level (composer) | Overrides automation defaults |
| Automation default | Used if no session-level criterion is set |

**Example:** You set an automation's default Finish line to "Three sources gathered." Later, during one specific conversation, you set a session-level criterion of "Five sources gathered." That conversation uses the session-level value. Other sessions from the same automation still use the automation's default.

---

## What happens when it's met

Rebel stops. It doesn't send a special confirmation yet — it simply ends the turn. If it overshot or undershot, you can continue the conversation and clarify.

Future releases will surface an explicit "Crossed the finish line" message when Rebel stops on this criterion.

---

## What happens when it *isn't* confirmed

If a conversation has a Finish line and Rebel had to stop before it could confirm the criterion was actually met — say it ran out of steps, hit a point where it needed your go-ahead, or something went sideways — it **keeps the conversation visible** rather than quietly filing it away as done. You'll get a brief "kept visible — finish line not met yet" note so nothing with an unmet goal slips out of sight. Conversations without a Finish line behave exactly as before, except that a Squadron Role's plan can keep one visible quietly when one of its points isn't met.
