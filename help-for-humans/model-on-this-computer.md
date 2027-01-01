---
description: "Run Rebel on an AI model on your own computer: works offline, free to use, and your questions go to no AI company. How to set it up, the switch, the offers when you're offline, auto mode, and what changes while it's on"
last_updated: "2026-12-28"
---

# The model on this computer

Rebel can run on an AI model that lives on your own computer, as well as your usual online ones. It's worth having for three reasons:

- **Works offline.** Rebel keeps going when the internet doesn't.
- **Free to use.** No usage costs, however much you ask.
- **Private.** What you ask it isn't sent to any AI company.

The catch: it's slower and less clever than the online models. Good for drafting, summarising and short jobs; for big research or long tasks, your usual models do better.

## Setting it up

Open [Settings → Agent & Voice](rebel://settings/agents) and find **Model on this computer**. Rebel checks how much memory your computer has and recommends the strongest model that will run well on it, with the others that fit listed under it. Choose **Download**: it's a big file (several gigabytes), so it may take a while, and you can keep working meanwhile.

If you already run models yourself with an app such as Ollama or LM Studio, Rebel looks for them: a model it finds running on this computer shows up here with **Use it**, which adds it and picks it for the switch. If yours isn't found (it uses an unusual address, for example), choose **Add another model** and pick it under **Models on this computer**; either way it then works with the same switch.

If the app serving your model stops, the model stays listed as **not running**, and the switch and the offline offers wait until it answers again. Turning the switch off always works. More on adding models: [Custom models and gateways](rebel://library/rebel-system%2Fhelp-for-humans%2Fcustom-models-and-gateways.md).

If the model on your computer is still loading, Rebel tells you, keeps trying and answers your message once the model is ready. If the model isn't running, Rebel says the model didn't answer instead of saying your internet is down. Once the model is running, choose **Try again** to send your message again.

If Rebel says **the model on your computer can't run right now**, it needs a download first. Either a Rebel update removed the small program that runs it (about 200 MB), or your computer needs a version of the model that fits its memory (several GB). Choose **Open settings**, then **Download** next to the model; the size is shown there. Your chats stay where they are.

## The switch

Turn on **Use the model on this computer** and it does all the work until you turn it off: everyday work, thinking, helpers and the jobs Rebel does behind the scenes. Your usual model choices stay as they are, so turning it off puts everything back. Models your company has set for you stay as your company set them.

While it's on, an **On this computer** pill shows above the message box; click it to turn the switch off. The same switch is in the conversation's settings menu.

If you remove the model while the switch is on, Rebel stops and says so rather than quietly sending your message to an online model.

## When you go offline

If you've set up a model, Rebel offers it where you'd notice the internet has gone:

- the offline banner shows **Keep working offline**;
- a message that couldn't reach the internet shows **Try it offline**, which turns the switch on and sends the message again, or carries on where it stopped.

With no model set up, nothing changes.

**Auto mode.** Tick **Switch by itself when I'm offline for a few minutes** under the switch. Short drops don't count: Rebel waits a few minutes and checks it really is offline before switching, and only between messages. The conversation says so, with **Undo**. Once you're back online it switches back and says that too, also with **Undo**. If you turn the switch off yourself while offline, Rebel leaves it off.

## What changes while it's on

- **Web search and online apps need the internet.** Offline, Rebel tells the AI they may not work, so it says so instead of failing quietly.
- **Council Mode is off.** Council asks several online models at once, so it doesn't run on the model on this computer; Rebel answers with the one model and says Council was set aside.
- **Smart picking.** If you use smart picking, a model Rebel downloaded joins its choices as a free option, so with the switch off Rebel may still hand it small or private steps of a bigger task. You can untick it there like any other model.
- **Cloud Continuity is unchanged.** The model answers on your computer, but if Cloud Continuity is on, your conversations still sync to your cloud as usual.

## Removing it

Choose **Remove from this computer** next to a downloaded model, or **Remove everything Rebel downloaded** to free the space entirely.
