---
description: "How to power Rebel's AI — a flat-fee Mindstone plan or bring your own (ChatGPT Pro, OpenRouter, Anthropic) — then choose Everyday work, Planning, and Behind the scenes models, why one task can use several models, and how your plan tier affects model choices"
last_updated: "2026-12-30"
---

# AI models

Rebel gives you two ways to power its AI:

- **Let Mindstone handle it** — a flat-fee [Mindstone plan](rebel://library/rebel-system%2Fhelp-for-humans%2Fmindstone-plans-and-billing.md) where Mindstone covers the AI bill. No API keys, no separate accounts. The simplest option.
- **Bring your own** — connect an AI account or key you already have. Three first-class choices: **ChatGPT Pro**, **OpenRouter**, or **Anthropic**.

You only need **one** of these to get started.

In onboarding and in [Settings → Agent & Voice](rebel://settings/agents), you pick how you want to power Rebel, then choose which models Rebel should use for **Everyday work**, **Planning**, and **Behind the scenes**. Everyday work also has a **For long conversations** fallback for conversations that are too long for it. In Settings, model choices are under **Customise**.

**You're not locked to one model or one provider.** Connect more than one and switch whenever you like — and through OpenRouter alone you can reach Claude, GPT, Gemini, DeepSeek, Grok, and others on a single account. You can also run a model on this computer, free and working offline — see [The model on this computer](rebel://library/rebel-system%2Fhelp-for-humans%2Fmodel-on-this-computer.md) — or point Rebel at a company gateway — see [Custom models and gateways](rebel://library/rebel-system%2Fhelp-for-humans%2Fcustom-models-and-gateways.md). And with [Council Mode](rebel://library/rebel-system%2Fhelp-for-humans%2Fmulti-model-council-mode.md) you can put a question to several models at once.

In **Settings → Agent & Voice**, **AI for everyday work** shows sign-ins, plans and your Anthropic key for everyday work. The Anthropic row is labelled **API key**. Other keys appear in **Keys for more models**, where **Add model** lets you add models from a key. That card becomes **Keys and connections for more models** when it includes TrustedRouter or your own AI service. Use **Add an account or key** below the cards for either kind. Each row explains what it does and who pays.

## The providers, one by one

- **Bring your own account or key:**
  - [ChatGPT Pro](rebel://library/rebel-system%2Fhelp-for-humans%2Fproviders%2Fchatgpt-pro.md) — sign in with your ChatGPT account
  - [OpenRouter](rebel://library/rebel-system%2Fhelp-for-humans%2Fproviders%2Fopenrouter.md) — one account, many model families
  - [Anthropic (Claude)](rebel://library/rebel-system%2Fhelp-for-humans%2Fproviders%2Fanthropic-claude.md) — direct Claude API access
  - [OpenAI](rebel://library/rebel-system%2Fhelp-for-humans%2Fproviders%2Fopenai.md) — pay-as-you-go GPT API billing
  - [Google Gemini](rebel://library/rebel-system%2Fhelp-for-humans%2Fproviders%2Fgoogle-gemini.md) — Gemini API key
  - [Together AI](rebel://library/rebel-system%2Fhelp-for-humans%2Fproviders%2Ftogether-ai.md) — hosted open-source models
  - [Cerebras](rebel://library/rebel-system%2Fhelp-for-humans%2Fproviders%2Fcerebras.md) — very fast open-model inference
  - [Fireworks AI](rebel://library/rebel-system%2Fhelp-for-humans%2Fproviders%2Ffireworks-ai.md) — pay-per-use Qwen and DeepSeek models
  - [Doubleword](rebel://library/rebel-system%2Fhelp-for-humans%2Fproviders%2Fdoubleword.md) — cheap models for background work
- **Let Mindstone handle it:** [Mindstone plans](rebel://library/rebel-system%2Fhelp-for-humans%2Fmindstone-plans-and-billing.md) — flat-fee subscription, no keys
- **A model on this computer:** [The model on this computer](rebel://library/rebel-system%2Fhelp-for-humans%2Fmodel-on-this-computer.md) — free, private, works offline
- **Your own or company-hosted models:** [Custom models and gateways](rebel://library/rebel-system%2Fhelp-for-humans%2Fcustom-models-and-gateways.md) — Ollama, LM Studio, company gateways, and subscription services such as OpenCode Go and codingpass

A Mindstone plan is **in use** when its row in **Settings → Agent & Voice** says **In use**; having a subscription alone is not enough. While it is in use, Rebel can cover paid models from your other accounts and API keys with your plan's allowance, then use their own paid connection when the allowance runs out. Models supplied by the plan use its allowance. Local services stay on your computer, work that runs through your ChatGPT subscription uses your ChatGPT allowance, and company-managed models stay company-paid. An organisation's OpenRouter connection isn't used while the plan is in use.

Your Working model handles everyday replies. OpenRouter lets you choose a model your connected subscriptions don't include. If the Working model picker says **Uses your OpenRouter credits for new messages you send**, choosing that row allows charges to your personal OpenRouter account when you send a new message and none of your connected subscriptions offers that model. OpenRouter is a separate AI account with its own charges. Before choosing the paid row, check the selected model's rates and your available credit in [OpenRouter](https://openrouter.ai/). The cost varies with the model and how much work each message requires.

Pick the model in **Settings → Agent & Voice** for new conversations, or in one conversation before its first message. **Global** uses your Settings choice. **Save as default · your OpenRouter credits for new messages** applies the paid choice to new conversations. To stop using that choice for future conversations, select a model your plan includes in Settings. Choose the paid row again after replacing the access key that connects Rebel to your OpenRouter account. For a conversation that already has messages and its own Working choice, start a new conversation and pick the model there.

If Rebel starts a separate reply after you answer its question or approve a tool, it uses your plan when available. The picker names the plan model when Rebel knows which one it can use. An answer or approval that Rebel handles within a response already in progress stays part of that response. Automations (scheduled work), background work and automatic retries don't use this permission.

## Backup connections

In **[Settings → Agent & Voice](rebel://settings/agents#backupConnections)**, choose **Use as Backup** for an account, then put your Backups in the order you want Rebel to try them. If your main account is busy or hits its limit, Rebel automatically switches to the next Backup. There is one Backup list in the everyday card; the separate keys card has none.

If you add no Backup, Rebel won't switch accounts when one is busy. The exception is a Mindstone plan whose allowance has run out: your saved OpenRouter account or Anthropic key, or a key model you selected, can take over for some model choices and bill you. Saving an account does not change every task's model; check your choices under **Customise**. A Mindstone plan becomes a Backup only if you choose **Use as Backup** for it.

## See also

- [Mindstone plans](rebel://library/rebel-system%2Fhelp-for-humans%2Fmindstone-plans-and-billing.md) — the flat-fee subscription, monthly allowance, and billing
- [Settings and configuration](rebel://library/rebel-system%2Fhelp-for-humans%2Fsettings-and-configuration.md) — where these controls live
- [Council Mode](rebel://library/rebel-system%2Fhelp-for-humans%2Fmulti-model-council-mode.md) — getting second opinions from multiple models
- [Troubleshooting](rebel://library/rebel-system%2Fhelp-for-humans%2Ftroubleshooting.md) — if model setup goes sideways
- [The Open Build](rebel://library/rebel-system%2Fhelp-for-humans%2Ffair-source-and-open-source-build.md) — in the open build you bring your own AI account or access code; there's no Mindstone plan

## Letting Mindstone handle it

The simplest path: pick a flat-fee **Mindstone plan** and Mindstone covers the AI bill — no keys, no separate accounts. Two plans (**Dash** and **Rogue**) share the same monthly usage allowance and differ in the calibre of models you get.

Subscribe from onboarding's **"Let Mindstone handle it"** option, or in [Settings → Agent & Voice](rebel://settings/agents). Full details — plans, allowance, billing, upgrades, and cancellation — are in [Mindstone plans](rebel://library/rebel-system%2Fhelp-for-humans%2Fmindstone-plans-and-billing.md).

### Models outside your plan

You can keep Mindstone as your main connection and still choose your **Everyday work** model in **Settings → Agent & Voice → Customise**, or for a single conversation. When you pick the model and let Rebel choose the connection, Mindstone covers it first if your plan includes that exact model. If your plan doesn't include it, an eligible connected subscription can cover the same model on its own allowance.

If you pick a named subscription setup directly, such as **OpenCode Go** or **codingpass**, that connection's allowance covers the work.

When you pick the model in **Settings → Agent & Voice → Customise → Everyday work** and Rebel itself selects your ChatGPT subscription, Rebel checks that the model works with your subscription before saving. If this check fails, Rebel explains the problem and keeps your earlier choice.

Models outside your tier that have no eligible connection remain greyed out under **Your Mindstone plan doesn't include these models**. If you've let Rebel choose the connection and a conversation still has a saved model outside your tier without an eligible subscription — for example, after a plan change — Rebel uses an included model for that turn when running on your Mindstone plan. It tells you: "Your plan runs on … Using it for this one."

Want access to stronger models? Upgrade **Dash → Rogue** in [Mindstone plans](rebel://library/rebel-system%2Fhelp-for-humans%2Fmindstone-plans-and-billing.md).

The rest of this page covers the **bring-your-own** route.

## Bringing your own: ChatGPT Pro, OpenRouter, or Anthropic

If you'd rather use an account or key you already have, Rebel has three first-class choices:

| Provider | Best for | What you need |
|---|---|---|
| **ChatGPT Pro** | Easiest setup if you already pay for ChatGPT Pro | Your OpenAI login |
| **OpenRouter** | One account that can access Claude, GPT, Gemini, and more | An OpenRouter account with credits |
| **Anthropic** | Direct Claude access and pay-as-you-go billing | An Anthropic API key |

## Connecting and switching accounts

In onboarding, choose a provider card to connect your AI. In Settings:

1. Choose **Add an account or key** in **Settings → Agent & Voice**
2. Choose a sign-in method or **Paste an API key**, then finish connecting
3. On the account's row in **Settings → Agent & Voice**, choose **Use for everyday work** to make it your main connection
4. To switch later, choose **Use for everyday work** on another account's row

One connection is enough. More than one is optional.

## Setup options

### ChatGPT Pro

If you already have ChatGPT Pro, this is the quickest route.

1. Open **Settings → Agent & Voice**
2. Choose **Add an account or key** → **Sign in with ChatGPT**
3. Sign in with your OpenAI account
4. On the ChatGPT row in **Settings → Agent & Voice**, choose **Use for everyday work** if you want it as your main connection

Good fit if you want a simple setup and already live in ChatGPT anyway. By default, **GPT-6.3 Astra** plans, **GPT-6.2 Sol** handles everyday work, and **GPT-6 Luna** handles background tasks. If your account can't use Astra, Sol plans too. If Rebel updates a model it set up for you, it tells you once. A model you picked yourself stays as it is.

### OpenRouter

OpenRouter is a first-class option in Rebel, not a workaround.

1. Open **Settings → Agent & Voice**
2. Choose **Add an account or key** → **Sign in with OpenRouter**
3. Finish the sign-in flow
4. Add credits to your OpenRouter account
5. On the OpenRouter row in **Settings → Agent & Voice**, choose **Use for everyday work** if needed

Good fit if you want one billing account for multiple model families. On your own OpenRouter connection, **Gemini 4 Neon** plans, **Gemini 4 Hydrogen** handles everyday work, and **DeepSeek V4.1 Flash** handles background tasks by default.

You can also enter any OpenRouter model ID directly. Kimi K3.1 Pro is an AI model now available as an OpenRouter choice; add or choose it in **Settings → Agent & Voice**. If your company or organisation uses Fireworks for its AI, ask your admin whether Kimi K3.1 Pro is available to you. If you work with very large documents, MiniMax M3 is now available here as a long-context option. OpenAI's newest models are here too: GPT-6.3 Astra, GPT-6.2 Sol and GPT-6.1 Terra (Sol and Terra each with a Pro mode for harder problems), and GPT-6 Luna; the earlier GPT-6.2 Astra (with its Pro mode), GPT-6 Astra and GPT-6.1 Sol stay available. In Rebel these GPT-6 models read up to about 272,000 tokens of context, because above that OpenAI charges more for the whole message.

### Anthropic

Use Anthropic if you want direct Claude access.

1. Open **Settings → Agent & Voice**
2. Choose **Add an account or key** → **Paste an API key**
3. Choose **Anthropic** and paste your API key; Rebel checks it when you leave the field
4. On the Anthropic row in **Settings → Agent & Voice**, choose **Use for everyday work** if needed

Good fit if you want the most direct Claude setup and pay-as-you-go pricing. By default, **Claude Opus 5.5** plans, **Claude Sonnet 5.5** handles everyday work, and **Claude Haiku 5.5** handles background tasks. Unless you pick another background model, Rebel uses Claude Haiku 5.5 for its safety checks and Claude Sonnet 4.6, a steadier judge for this one job, to check whether a task is done. A model you picked yourself stays as it is.

If you want extra help with Anthropic-specific setup, see [Claude Max setup](rebel://library/rebel-system%2Fhelp-for-humans%2Fclaude-max-setup.md).

Sonnet 5.5 always does some thinking before answering, even at its lowest setting. Haiku 5.5 is also available on OpenRouter. It's quick and inexpensive, and it thinks before answering unless you turn thinking off. On Anthropic, Haiku 5.5 costs five times as much per token for a request over 100,000 input tokens.

## Model jobs: Everyday work, Planning, and Behind the scenes

Rebel splits model choices into three main jobs. Plan first, then do the work, and keep background tasks moving. For long conversations is Everyday work's fallback when a conversation is too long for it.

### Planning

This is optional.

It handles deeper planning before the Everyday work model gets on with it. For harder jobs, this can improve quality. For simple jobs, it can be overkill.

You can leave it on **Same as everyday work** for the simplest setup — your Everyday work model does the planning too, so there's one model to think about.

### Everyday work

This is the main model you notice most.

It handles the actual conversation work:

- writing
- editing
- using tools
- producing the answer you see

If you're only going to change one thing, change this.

You can pick the model and let Rebel choose the connection. See [Models outside your plan](#models-outside-your-plan) for how Mindstone and connected subscriptions cover your choice.

### Behind the scenes

This model handles quieter jobs in the background, such as:

- safety checks
- memory updates
- file indexing
- conversation titles

### The jobs at a glance

Each job has its own model, so Rebel can use the right model for each kind of work.

The jobs are:

- **Everyday work** — the model you talk to most, handling writing, editing, and tool use; its **For long conversations** fallback steps in when a conversation is too long for it
- **Planning** — an optional separate planning model that thinks harder before Everyday work starts (leave it on Same as everyday work and Everyday work plans too)
- **Behind the scenes** — background jobs like safety checks, memory updates, and file indexing

If a chosen model can't be found, Rebel quietly switches to a working one and carries on instead of stopping with an error. And if a reply stutters mid-stream for a moment, Rebel retries on its own — you usually won't even notice.

Every model menu lists **every model Rebel offers**, including models you can't use yet. If you have both a subscription (e.g. ChatGPT Pro) and an API key for the same provider, the choices stay separate so the two don't get muddled.

With an OpenAI or Gemini API key, you can pick that provider's models directly from a menu. Picking one adds it to **Your models** once, and Rebel can then use it when it picks a model for each step.

Each job shows its **real status** at a glance. If a model is genuinely ready to use, it says so; if it would fail or still needs setup, it tells you that honestly rather than giving a false all-clear (or warning you about a model that's actually running fine). The **Everyday work** job's **For long conversations** fallback — the model that steps in for very long conversations — gets its own **Pick fallback** nudge so it doesn't quietly go unset.

Choose a model for each job in **Settings → Agent & Voice → Customise**. In **Your models**, turn on **Second opinions** for each model you want [Council Mode](rebel://library/rebel-system%2Fhelp-for-humans%2Fmulti-model-council-mode.md) to ask for a second opinion.

### Why one task can use several models

Because Rebel works as a team, a single task — even something as ordinary as searching your email — can touch **several models**, each doing its bit:

- **Planning** maps out the approach on bigger jobs (your Everyday work model, unless you've picked a separate Planning model)
- **Everyday work** does the actual searching and writes the answer you see
- **Behind the scenes** quietly runs safety checks, updates memory, indexes what it finds, and names the conversation

So if you notice a task used four or five models, nothing's gone wrong and there's nothing to tidy up — that's Rebel matching each step to the right model on its own.

**You don't have to choose models step by step, and by default you don't. Rebel routes each job to the model set for that job — using sensible defaults where you haven't chosen — so the optimising is already done for you.** That's the whole point of the team: you set (or accept) a model for each job once, and Rebel handles which model runs which part.

If you'd rather keep things to fewer moving parts, you can:

- leave **Planning** on **Same as everyday work**, so Everyday work handles the planning too
- set the **same model** for Everyday work and Behind the scenes
- or ignore the individual jobs entirely and just use the **Quality Tier** slider inside a conversation

**Smart picking is now the default.** When Rebel plans a task, it matches the AI model to each step. You can still have Rebel stick to the models you've assigned to the jobs above.

### Smart picking

With **Rebel picks the best model for each step**, Rebel chooses which of your models runs each step of a job, rather than using one model for everything — a fast, cheap model for routine steps, a stronger one for the hard thinking, without you having to decide. Choose **Always use the models I choose** when you want to keep using the models assigned to each job.

To switch back, open **Settings → Agent & Voice** in the Rebel desktop app, find **Which models does the work use** and choose **Always use the models I choose**.

To change which models Rebel can pick, choose **Rebel picks the best model for each step** in the same setting, then open **Customise**. In **Your models**, turn on **Rebel can pick it** for each extra model you'd like to include. Rebel needs at least two eligible models to make a choice.

A few things worth knowing:

- It only kicks in when Rebel **plans** a job first, as it does for bigger jobs. For an ordinary one-shot reply, your Everyday work model handles it.
- If you've **explicitly picked a model** for the conversation, Rebel honours that and steps aside — Smart picking won't override your choice.
- It picks from the models *you* marked eligible and, while a Mindstone plan is in use, the models your plan includes; it won't reach for anything else.
- It only hands part of a job to a model it can actually use right now. If a part it handed off still can't run on that model (say the connection dropped since), Rebel won't quietly swap in another one and carry on in its name. A note in the conversation says why: the model isn't on the list Rebel can pick from, its connection is off, or it just wasn't available. It names the model too, when Rebel knows which one it was. Where the fix is a setting, the note points you to [Settings → Agent & Voice](rebel://settings/agents), or to your admin if your organisation looks after it.
- The model choices can affect how good the answer is. A planned task can take more or less time and use more or less of your plan allowance or API credit.
- It **learns from you**. For each kind of task, Rebel notices which models' answers you keep and which you redo, edit, stop or rate low, and it weighs cost and speed too. Pressing **Go deeper** or **Just a quick answer** teaches it how much depth you like. Now and then it tries a different model so it keeps learning. Rating an answer is one tap on the stars under it, and the comment is optional. All of this stays in your own Rebel, and Private Mode conversations are never used.

If you'd rather just dial overall quality up or down without thinking about individual models, use the **Quality Tier** slider below — that's the simpler control for most people.

## Quality Tier selector (per-conversation)

Inside any conversation, Rebel offers a **Quality Tier** slider that lets you pick an outcome rather than juggle model names. Each tier has a cost indicator so you can see the trade-off at a glance:

| Tier | Cost | Best for |
|---|---|---|
| **Quick** | $ | Fast responses for simple tasks |
| **Balanced** | $$ | Deep reasoning for everyday work |
| **Maximum** | $$$$ | Rebel's most capable model for the hardest work |

The tier overrides your global **Planning** and **Everyday work** settings for that conversation only — your Settings defaults are untouched. Pick the tier that matches the job, not the model catalogue.

If you prefer the old way, power users can still open the advanced panel inside the conversation's model selector to override specific Planning / Everyday work / effort fields directly.

Choosing **Maximum** now uses **Claude Fable 5.1** for new selections. Conversations already set to Maximum stay on **Claude Fable 5** and show as **Custom** until you pick Maximum again; Fable 5 also remains available in the model picker.

Claude Fable 5.2 is available in the model pickers when you use an Anthropic key or OpenRouter. If Fable 5 or 5.1 is your Everyday work or Planning model (Maximum counts), Rebel offers 5.2 once. Choose **Keep** or close the pop-up and Rebel won't suggest the switch again; you can still switch any time in **Settings → Agent & Voice**. **Maximum** still uses Fable 5.1; switching from Maximum shows your setting as **Custom** until you pick **Maximum** again.

## A simple starting point

For most people, the honest answer is: **you don't need to manage models at all.** Rebel optimises which model runs which part of a task for you, out of the box. If you want to steer it anyway:

- Use your preferred provider card
- Pick a strong **Everyday work** model
- Use the **Quality Tier** slider to balance quality and speed for each conversation. For tasks Rebel plans, Smart picking chooses the models for each step by default.
- Leave **Planning** on **Same as everyday work** unless you do lots of complex work — picking a separate model here gives planning a model of its own
- Leave **Behind the scenes** on the default unless you have a reason to change it

That keeps Rebel fast without turning settings into a hobby.

## If your company manages your models

If your team brings its own AI accounts, a company admin can choose which models everyone uses for each kind of work — either as a **default** you're free to change, or as a **set choice** that stays put. Wherever a choice has been made for you, Rebel shows a small **“Set by {your company}”** note, so a picker that won't budge is never a mystery. Change a default and your pick sticks — Rebel only switches you back if your admin actually changes the company default.

And if a company-set Everyday work or Planning choice that stays put can't run — say it needs an AI account you haven't connected — Rebel tells you whose move it is: a **Connect** button when the fix is yours, or “ask your admin” when it isn't. It won't quietly run a different model for Everyday work or Planning. Behind-the-scenes work may still switch to another model after a genuine failure. On Mindstone plans, nothing changes.

Company models carry a **Managed** badge in **Settings → Agent & Voice**, with no Edit or Delete: "Managed by your company. Contact your admin to change." Some messages name the kinds of work differently: **Main work** is Everyday work and **Planner** is Planning. If one says Rebel "couldn't verify which account owns this organization setting", sign out and back in. When your company also provides the AI keys, see [Company-provided keys](rebel://library/rebel-system%2Fhelp-for-humans%2Fcompany-provided-keys.md) for how they arrive and what to do if they don't.

## Your models

You can ask Rebel to set up models for you, for example “use this model for everyday work and that one for planning, with smart picking on”. Rebel shows the proposed changes and applies them with one approval. Ask it to undo if you change your mind.

Open **Customise** in **Settings → Agent & Voice** to find **Your models**, the list of models Rebel can use. The job choices below it assign jobs like Planning and Everyday work; the list controls which models are available.

- **On/Off per model** — each row has a clear On/Off toggle. Switch a model off and Rebel stops using it. It stays in your list so you can turn it back on without deleting and re-adding it.
- **Add a model** — opens a picker with a live **search** (by name or provider), a **Recommended for most people** shortlist for when you're not sure where to start, and — if you're on a Mindstone plan — an **Included with your Mindstone plan** group surfacing the models your subscription already covers, one click to add.

New models start with **Rebel can pick it** on, even for dearer models; models you already added keep their choices. Untick it to leave a model out of smart picking.

Each model's **Thinking level** sets how hard it thinks. **Automatic** lets Rebel choose for each task, where the model allows it, and is where new models start; pick Low, Medium, High or Extra High to fix a level. To change several at once, ask Rebel, for example "set all my models to Automatic" or "put this model on High". Model menus use the same order and names, with any name you gave a model shown after its real name.

When a newer version of a model you chose offers the same thinking level at no higher price, Rebel can offer a switch once. **Switch** updates the jobs that used it; **Keep** or closing the offer leaves them alone and stops that suggestion. You can still change models in Settings. Company-set choices and the Mindstone plan's choices are handled separately.

Models you can't use yet are greyed out under a heading that says what needs attention: **Connect ChatGPT**, **Add your Anthropic key**, **Add your Gemini key**, **Add your OpenAI key**, **Connect OpenRouter**, **Your Mindstone plan doesn't include these models**, or **Your company doesn't allow these models**. Other reasons, such as a model being switched off, appear beside the model.

If a model you've already chosen can't run because an account is disconnected, a key is missing, the model is switched off or your company doesn't allow it, Rebel keeps your saved choice and explains what needs attention. It won't silently replace that choice. Follow the reason shown to reconnect an account, turn a model you control back on in **Your models**, choose another allowed model or ask your admin.

## Other providers and model profiles

The accounts and key above are the main setup options.

If you want to go further, Rebel also lets you add:

- extra provider API keys
- custom model profiles
- local or specialised models

These appear in **Settings → Agent & Voice**, with model profiles under **Customise**. They're optional — useful if you like tinkering, unnecessary if you don't.

Connecting your own model or a company gateway? See [Custom models and gateways](rebel://library/rebel-system%2Fhelp-for-humans%2Fcustom-models-and-gateways.md) — it covers setup, what **Test now** checks, and how Rebel handles gateways that can't take certain settings.

## Have each answer reviewed

For a second look at each answer, turn on **Auto review** in the session settings beside the message box and choose a **Reviewer**. Rebel revises the answer or confirms it stands. It keeps the first answer back until the review ends; if the review fails or is stopped, you get that first answer in full. **Use for new conversations too** keeps that reviewer for future conversations.

It is off by default and adds time and usage. See [Auto review](rebel://library/rebel-system%2Fhelp-for-humans%2Fmulti-model-council-mode.md#auto-review) for setup, costs and the replies it skips.

## Cost tracking

Rebel tracks AI spend across the providers you use. Open [Settings → Usage](rebel://settings/usage) for an honest **You paid** total (what actually left your wallet, with any subscription coverage shown as context), plus expandable breakdowns by model, provider, automation, and day.

That is especially handy if you use one model for **Planning** and another for **Everyday work** — or if you want to know which conversation ran up the bill.

## When your key is rejected

If a provider turns down your credentials, Rebel names the **specific provider** and says the **saved** key was rejected — not that you mistyped it this turn. That matters: re-entering the same key won't help if it's been revoked or expired. The error points you to **Update key** and the right field in [Settings → Agent & Voice](rebel://settings/agents).

If the bad key belongs to an automation's provider, scheduled runs may pause until you fix it — see [Automations](rebel://library/rebel-system%2Fhelp-for-humans%2Fautomations.md).

