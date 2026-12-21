---
description: "Mindstone plans — the flat-fee subscription (Dash and Rogue tiers) where Mindstone covers your AI bill, which models each tier includes, monthly allowance, billing, upgrades, cancellation, and company-wide plans for whole teams"
last_updated: "2026-11-13"
---

# Mindstone plans

A **Mindstone plan** is the no-fuss way to power Rebel: you pay one flat monthly fee and Mindstone picks up the AI bill behind the scenes. No API keys, no separate AI accounts, no metering your own spend. It's the "let someone else handle the plumbing" option.

If you'd rather use your own AI account instead, that's the [bring-your-own route](rebel://library/rebel-system%2Fhelp-for-humans%2FAI-models.md) (ChatGPT Pro, OpenRouter, or an Anthropic key) — both work, and you can switch between them.

These plans can power **one person or a whole company**: individuals subscribe for themselves (below), or a company can arrange plans for its people centrally — one bill to the company, no per-person checkout (see [Plans for a whole company](#plans-for-a-whole-company)). For the other parts of a team rollout — central admin controls, recommended connectors, standardised models — see [Teams and admin controls](rebel://library/rebel-system%2Fhelp-for-humans%2Fteams-and-admin-controls.md) and [Licensing, explained](rebel://library/rebel-system%2Fhelp-for-humans%2Flicensing-and-fair-source.md).

## What you get

- **We cover the AI bill.** Your plan fee is all you pay for Rebel's AI — there's no separate token bill arriving from another provider.
- **No setup.** No API keys to paste, no third-party account to create. Subscribe and Rebel sorts out the rest.
- **Sensible models, chosen for you.** Each plan comes with a curated set of models, and Rebel picks good defaults for Planning, Everyday work, and Behind the scenes so you don't have to. (You can still adjust them in Settings if you like to tinker.)
- **Your main connection, not a silent backup.** A Mindstone plan is never used as an automatic fallback if another provider hits a limit — see [Backup connections](rebel://library/rebel-system%2Fhelp-for-humans%2FAI-models.md#backup-connections) in AI models.

## The two plans

Both plans share the **same monthly usage allowance**. The difference is the *calibre of models* you get — not how much you can do.

| Plan | Price | Best for |
|---|---|---|
| **Dash** | $199/mo | Capable models that handle your daily workload |
| **Rogue** | $499/mo | Frontier-class models for work that demands the best |

So "Rogue" doesn't mean "more turns" — it means stronger models. If your work is mostly everyday drafting, triage, and research, Dash is plenty. Step up to Rogue when you want the sharpest models on harder problems.

### Models included in your plan

Each tier includes a curated set of models. You can see exactly which ones in **Settings → Agent & Voice** — open **Customise**, then **Add a model**. The picker groups them under **Included with your Mindstone plan**.

Mindstone updates that set as better models arrive, so this page doesn't list them, and models named elsewhere in these help pages don't tell you which ones your plan includes. Ask Rebel which models your plan includes and it reads your plan's own list.

When you pick an **Everyday work** model and let Rebel choose the connection, Mindstone covers that exact model if your plan includes it. Otherwise, an eligible connected subscription can cover the same model. If neither covers your saved choice, Rebel uses an included model for the turn when running on your Mindstone plan and says so ("Your plan runs on … Using it for this one.").

If you pick a named subscription setup directly, that connection's allowance covers the work. Need frontier-class models? **Upgrade to Rogue** from the same settings section. Full behaviour is in [AI models](rebel://library/rebel-system%2Fhelp-for-humans%2FAI-models.md#models-outside-your-plan).

A Mindstone plan is **in use** when its row in **Settings → Agent & Voice** says **In use**; having a subscription alone is not enough. While it is in use, Rebel can cover paid models from your other accounts and API keys with your plan's allowance, then use their own paid connection when the allowance runs out. Models supplied by the plan use its allowance. Local services stay on your computer, work that runs through your ChatGPT subscription uses your ChatGPT allowance, and company-managed models stay company-paid. An organisation's OpenRouter connection still uses the Mindstone allowance first while that plan is in use.

## Plans for a whole company

A company doesn't have to send every employee through checkout one at a time. With a **company arrangement**, Mindstone sets the company up once, and from then on the company's own admins hand out the plans:

- **Admins assign plans; employees just sign in.** A company admin assigns **Dash** or **Rogue** to each person from the company's page on Mindstone's web platform — one person at a time, or the whole team in one go. There's no per-person checkout and nothing for employees to set up; the plan is simply there next time they open Rebel.
- **One bill, to the company.** Mindstone invoices the company centrally rather than charging each employee's card.
- **Same plans, same allowance.** A company-assigned Dash or Rogue works exactly like a personal one — same included models, same monthly allowance — except there's no personal subscription (or personal bill) to manage.
- **Already paying personally?** That's sorted out deliberately, person by person — a company plan won't silently replace someone's personal subscription, and nobody ends up paying twice by accident.
- **Offboarding is tidy.** Plans stay active until an admin removes them; when someone leaves the company, their plan ends with their membership.

Company arrangements aren't self-serve — email **hello@mindstone.com** and we'll set the company up. For the rest of the team picture (central admin controls, shared skills and spaces), see [Teams and admin controls](rebel://library/rebel-system%2Fhelp-for-humans%2Fteams-and-admin-controls.md).

## Subscribing

You can subscribe during onboarding (the **"Let Mindstone handle it"** option) or any time afterwards:

1. Open [Settings → Agent & Voice](rebel://settings/agents)
2. Choose **Add an account or key** → **Get a Mindstone plan**, then pick **Dash** or **Rogue**
3. Click **Subscribe** — checkout opens in your browser (payment is handled by Stripe)
4. Finish payment and return to Rebel

After checkout, Rebel provisions your AI automatically. You may briefly see *"Your AI is being set up — we'll switch you over automatically"* — that's normal, and Rebel switches you over as soon as it's ready.

## Your monthly allowance

Once you're on a plan, open **Plan details and subscription** on your plan's row in [Settings → Agent & Voice](rebel://settings/agents). The **Monthly allowance** meter shows roughly how much of your allowance you've used this month, as a simple percentage.

- **It resets on the 1st of each calendar month** — *not* on your subscription's renewal day. Those two dates are deliberately different, so your first reset may land sooner than your next bill. Rebel flags this the first time so it isn't a surprise.
- **Rebel nudges you as you get close.** As you approach your allowance, you'll get a gentle heads-up so there's no silent cliff-edge.
- **The meter is a guide, not a gate.** It keeps you informed; Rebel won't abruptly cut you off mid-task at exactly 100%. If you regularly bump up against your allowance and want to keep working beyond it, **connect your own AI account** (ChatGPT Pro, OpenRouter, or Anthropic) and switch to it — that usage is billed separately, to that account. If your Mindstone plan is in use, your saved OpenRouter or Anthropic account, or a key model you selected, can also take over automatically when its allowance runs out and bill you. Upgrading **Dash → Rogue** won't help with capacity: it gives you stronger models, not a bigger allowance (both plans share the same allowance). See [AI models](rebel://library/rebel-system%2Fhelp-for-humans%2FAI-models.md).

## Managing your plan

In **Settings → Agent & Voice**, open **Plan details and subscription** on your Mindstone plan row. You'll find (if your plan comes from a company arrangement, your company's admins handle changes instead — there's no personal billing to manage):

- **Manage subscription** — opens the billing portal in your browser, where you can update your payment method, view invoices, or cancel.
- **Upgrade to Rogue** — moves a Dash plan up to Rogue.
- **Use for everyday work** — on your plan's row, this makes it your main connection. The plan details also offer **Use this** when another account is in use.

### If something needs attention

- **Payment issue (past due).** If a payment fails, Rebel keeps your access going for a short grace period and shows a **Payment issue** notice with an **Update payment method** button. Update your card to avoid interruption.
- **Subscription ended.** If you cancel, you keep full access until the end of the period you've paid for. After it ends, your settings stay put — **re-subscribe** whenever you're ready and your allowance picks back up automatically.
- **Checkout in progress.** If you've just paid but the plan hasn't activated yet, Rebel shows that checkout is still completing; it activates on its own once payment clears.

## A quick note on names

"Mindstone plan" (this page — *who pays for the AI*) is a different thing from **Mindstone Cloud**, the optional hosted service that keeps Rebel running and in sync across your devices (*where Rebel runs*). They just share the word "Mindstone." For the cloud service, see [Cloud continuity and mobile](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md).

## Using your plan on mobile

On a Mindstone plan, messages and recordings from the Rebel mobile app run through the cloud — same allowance, same models. See [Cloud continuity and mobile](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md) for setup, pairing, and what to expect when you're away from your desk.

## Privacy

Being on a Mindstone plan doesn't decide where Rebel stores your data — it only changes who pays the AI bill. Cloud Continuity is a separate choice: off means the data stays on your device; your own provider means a copy goes to a machine 100% under your control and Mindstone does not get it; Mindstone Cloud means Mindstone holds a copy and never looks at it.

For AI inference, your conversations travel from the Rebel runtime straight to OpenRouter — a broker that routes to the underlying model providers — tagged so those providers won't retain your data for training. Separately, if you choose Mindstone Cloud, Mindstone holds the Cloud Continuity copy and never looks at it.

See the [Privacy Policy](rebel://library/rebel-system%2Fhelp-for-humans%2FRebel-privacy-policy.md) for the full picture.

## See also

- [AI models](rebel://library/rebel-system%2Fhelp-for-humans%2FAI-models.md) — the full provider picture, including the bring-your-own options
- [Settings and configuration](rebel://library/rebel-system%2Fhelp-for-humans%2Fsettings-and-configuration.md) — where these controls live
- [The open build](rebel://library/rebel-system%2Fhelp-for-humans%2Ffair-source-and-open-source-build.md) — note that the open build has no Mindstone plan; you bring your own AI account
- [Cloud continuity and mobile](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md) — the separate Mindstone Cloud service
