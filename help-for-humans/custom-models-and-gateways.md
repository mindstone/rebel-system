---
description: "How to connect your own model, a company gateway or a ready-made service such as OpenCode or codingpass (a custom OpenAI-compatible endpoint), what the Test button checks, and how to fix common gateway issues like thinking and tool use"
last_updated: "2026-12-17"
---

# Custom models and gateways

Most people only need one of Rebel's built-in providers (ChatGPT Pro, OpenRouter, or Anthropic). But Rebel can also talk to **your own model** — a model you host yourself, or one reached through a **company gateway** that sits in front of a provider. This is the "advanced" path, and it's entirely optional.

## When you'd want this

- A **company gateway** — many organisations route all AI traffic through their own endpoint (often built on something like litellm in front of Vertex, Bedrock, or Azure) for control and billing.
- A **model running on your own machine** (e.g. via Ollama or a local server). For one Rebel downloads and runs for you, see [The model on this computer](rebel://library/rebel-system%2Fhelp-for-humans%2Fmodel-on-this-computer.md).
- A **specialised or fine-tuned model** from a provider that isn't in Rebel's model catalogue.
- A **subscription service** such as OpenCode Go, OpenCode Console or codingpass, which Rebel already knows how to reach.

The common thread: the endpoint speaks the **OpenAI-compatible** API, and you point Rebel at it.

## Adding one

To save a service and reuse it for several models:

1. Open [Settings → Agent & Voice](rebel://settings/agents), then choose **Add an account or key** → **Connect your own AI service**.
2. Pick it from **Service**. For **OpenCode Go**, **OpenCode Console** and **codingpass**, Rebel fills in the name and address for you; use **Get API key** to make a key on the service's site, paste it into **API Key**, and choose **Save**. For anything else, pick **Other**, then enter a **Name**, the service's address in **Base URL**, and an **API Key** if needed, and choose **Save**.
3. Rebel asks the service which models it offers and shows **Choose models from** that service. Tick the ones you want (or **Select all**) and choose **Add**. No model codes to copy.
4. If the service doesn't list its models, choose **Type a model name instead**, enter a **Name** and the exact **Model ID** your service expects, then choose **Add**. Use **Test now** first if you want to check the connection before adding it.

Later, **Find models** on the service's row in **Settings → Agent & Voice** shows the list again, for models the service has added since. **Add model** on the same row still lets you type a model by hand.

For a service that needs no key, open **Customise** in **Settings → Agent & Voice**, then choose **Add a model** → **Add custom model** → **Other (OpenAI-compatible)**. Enter its **Name**, **Model ID** and **Server URL**. For example, a local server might use `http://localhost:8000/v1`. Choose **Add** to check and save the model. If your service needs a key, save it first using the steps above.

## What "Test now" does

**Test now** sends a few requests and shows what the connection established. **Add** runs its own check, even if you already chose **Test now**. Checking thinking levels can add up to four requests per model during each check. Your provider may charge for them.

- **Works** — it answers as a chat model at all.
- **JSON** — it can return structured data (Rebel uses this behind the scenes).
- **Tools** — it can call functions (needed for Rebel to take actions).

For models with adjustable thinking levels, a check can also establish which levels your connection accepts. Rebel crosses out a level the provider refused and keeps your saved choice selected. A working connection can still leave a thinking level unconfirmed.

Choose **Automatic** to let Rebel pick a thinking level for each step, or choose a fixed level the connection supports. A failed or incomplete check leaves a level unconfirmed. Rebel keeps your saved choice if the provider refuses it and can retry the step without sending a level.

Open the work details to see which model and level Rebel sent for a step. Open that step to see any earlier refusal. **No level sent** means Rebel sent the request without specifying a level.

## Common gateway issues

### A thinking level is crossed out

The provider refused that level for this connection. The model can still work. If you change the key, service address or model, use **Test now** again to check the new connection. If your gateway has been updated, another check can establish what it accepts now.

### Tool calls fail with a "missing signature" message

A model reached through a gateway can fail on **tool use** if the gateway doesn't carry the model's tool-call data across steps (most often seen with Gemini-family models behind a gateway). Rebel can't fix this from its side — the gateway has to preserve that data. Until it does, use that model for chat/writing rather than tool-heavy tasks, or pick a model your gateway fully supports for the work that needs tools.

### "Not compatible" on the very first test

Usually a setup detail:

- Double-check the **Server URL** and that the server is actually running.
- Make sure the **Model ID** matches exactly what the endpoint expects.
- Confirm the **API key** (if the endpoint needs one).
- Check that your network/firewall allows the connection.

Fix the detail, then **Test now** again.

## See also

- [AI models](library://rebel-system/help-for-humans/AI-models.md) — connecting the built-in providers and choosing your Everyday work, Planning, and Behind the scenes models, plus Everyday work's For long conversations fallback.
- [Settings and configuration](library://rebel-system/help-for-humans/settings-and-configuration.md) — where these controls live.
