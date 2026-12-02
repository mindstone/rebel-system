---
description: "How to route messages to specific AI models with @-mentions, and use Council Mode to consult multiple models in parallel"
last_updated: "2026-11-29"
---

# Council Mode

Council Mode lets Rebel consult multiple AI models simultaneously — Claude, GPT, Gemini, and others — then synthesize their responses into a single answer. Useful for cross-checking research, getting diverse perspectives, or validating important decisions.


## See also

- [AI models](library://rebel-system/help-for-humans/AI-models.md) — Model configuration basics, including **Rebel picks the best model for each step** (Rebel's automatic per-step model selection within your Quality Tier — different from Council, but complementary)
- [Settings and configuration](library://rebel-system/help-for-humans/settings-and-configuration.md) — Where to find **Second opinions** in Settings


## Quick model routing with @-mentions

You don't need to enable Council Mode to use other models. Just mention a model by name in your message:

- **@-mention**: Type `@` in the composer and select a model from the **Models** tab in the mention picker
- **Natural language**: Just describe what you want — "use GPT for this" or "ask Gemini about this"

Rebel routes that single message to the mentioned model and returns its response. This is useful for one-off comparisons or when a specific model is better suited for a task, without changing your default settings or running a full council.

The @-mention approach and Council Mode complement each other:
- **@-mention** — Route one message to one model
- **Council Mode** — Consult multiple models in parallel and synthesize their answers


## How Council Mode works

When you send a message with Council Mode enabled:

1. Rebel dispatches your request to multiple AI models in parallel (each runs as a subagent)
2. Each model works on it independently, with the same tools and context. It gives its answer, then says what it agrees with, what it disagrees with and why, and the questions nobody has asked yet
3. Rebel combines the answers into one: its answer first, then where the models agree, where they split and which view it finds stronger and why, and the questions still open
4. You can expand each sub-agent's result to see individual model responses

This costs roughly 4x the tokens of a single-model response (depending on how many models you include).


## Setup

### 1. Add model profiles

Open **Settings → Agent & Voice**, open **Customise**, then choose **Add a model**. You can add a model from an account or key, or choose **Add custom model** for your own service.

You can also use **Add model** where it appears beside a saved key in **Settings → Agent & Voice**.

In the **Your models** list under **Customise**, turn on **Second opinions** for each model you want to consult. You can turn it off there later.

You can add as many council members as you like — there is no cap on the number of models.

### 2. Toggle per message

Once set up, a council icon (group icon) appears in the composer. Click it to toggle Council Mode on or off for individual messages — you don't have to use it every time.

- **ON** — The next message consults all council members
- **OFF** — Normal single-model response


## When to use it

**Good for:**
- Important research where accuracy matters
- Decisions that benefit from multiple perspectives
- Fact-checking or validating claims
- Complex analysis where different models may catch different things

**Skip it when:**
- Speed matters more than thoroughness
- The task is straightforward
- You want to minimize token usage


## Auto review

Auto review has a second model check the final answer at the end of the work, to help catch mistakes without you asking for a second opinion each time. If Rebel does more work after that review, it asks for one more, so the updated answer is checked too. It asks for at most two reviews per reply.

Useful when a wrong fact, date or recommendation could mean rework or a poor decision. How often it helps depends on the task and the models; a second model can still miss a mistake.

It is off by default. On your desktop, open the **session settings** menu beside the message box and turn on **Auto review**. Rebel chooses your saved reviewer if available, otherwise one of your Second opinions models, a model from another AI family (such as Claude or GPT), or the first available model. Second opinions models are those you marked in **Settings → Agent & Voice → Customise** (see [Setup](#setup)). If you have not marked or saved a reviewer, Rebel still chooses an available model. Any model you can use can review; pick another from the **Reviewer** dropdown whenever you like.

Rebel keeps the first answer back until the review ends; if the review fails or is stopped, you get that first answer in full.

The review produces one complete answer, revised or confirmed. It opens with “Reviewed by {model}: …”, saying what changed or “no changes”. If the model leaves out that opening, Rebel adds a “Reviewed by {model}” note below the answer instead, so copied drafts keep their original text. If the review cannot finish, the answer opens with “Review by {model} couldn't finish: …”, followed by the reason, and the answer is unchanged. If that explanation is missing, Rebel adds a note starting “Auto review couldn't finish: …”. If Rebel does more work after a review and the updated answer isn't checked, the note says: “Auto review couldn't finish: Rebel did more work after the review, so this final answer wasn't checked. To have it checked, send a message such as “review your answer”.” That note overrides any earlier “Reviewed by” wording in the answer. When no review ran, the note starts “Auto review didn't run: …” and explains why.

Turn on **Use for new conversations too** to start new conversations with this reviewer. Changing the reviewer there also changes that default. Turning that option off clears the default; turning **Auto review** off affects only the current conversation. Existing conversations keep their own choices.

Auto review adds time and uses extra AI processing for both the reply and its review, at each model’s usual rates, which may add to your usage bill. Cost varies with the model and the length of the answer. Each review usually adds about half a minute, and a reply that needs a second one costs more, so turn it on when thoroughness matters. It skips replies waiting for your input or scheduled to continue later, stopped or failed turns, and Live voice (spoken conversations in real time). Council mode asks several models for opinions, and the **Review** button asks for a one-off second look, so those turns do not get an extra automatic review. For a one-off second look, including after a review could not finish, ask Rebel in a message to review the answer. The **Review** button is available when Second opinions models are set up.

If a saved reviewer becomes unavailable, choose another in the conversation's settings on your desktop, or turn Auto review off there. The unavailable model stays labelled in the menu so you can see what was selected.


## Thinking levels

Each council member can be assigned a thinking level that controls how deeply it reasons through problems:

| Level | Best for |
|-------|----------|
| **Low** | Quick factual lookups, simple questions |
| **Medium** | Balanced speed and depth (default for most models) |
| **High** | Complex analysis, important decisions |
| **Extra High** | Maximum reasoning depth (available on select models like GPT-5.5 Pro) |

Higher thinking levels produce more thorough answers but use more tokens. Quick Add presets come with a sensible default already set.


## Error handling

If a council member hits a problem — an invalid API key, a rate limit, or a provider outage — Rebel surfaces the error in real time within the conversation. You'll see which model failed and why, so you can fix it (update the key, wait, or remove the profile) without guessing.


## Supported providers

Council Mode works with any OpenAI-compatible API endpoint. Built-in presets and Quick Add profiles are available for:

- **OpenAI** — GPT-5.5, GPT-5.5 Pro, and more. Includes ready-made profiles like "GPT-5.5 — High Thinking."
- **Google Gemini** — Gemini 2.5 Flash, Gemini 2.5 Pro, Gemini 3 Flash, Gemini 3.1 Pro.
- **Together AI** — Open-source models hosted on Together's infrastructure.
- **Cerebras** — Ultra-fast inference (Llama, Qwen, GPT OSS models).

You can also configure custom endpoints for other providers like Ollama, LM Studio, or any OpenAI-compatible service.


## Tips

- Mark only the profiles you want for second opinions — other profiles can be used for Everyday work, Planning, or Behind the scenes instead; models in Your models can also be picked as the For long conversations fallback
- Each council member runs independently, so a slow provider won't block faster ones
- If you already have an API key set up for voice (e.g., OpenAI), Quick Add can reuse it — no need to paste it again
- Expand sub-agent results to see how each model approached the problem differently
- Council responses appear in the conversation like normal messages, with expandable detail for each model's contribution
