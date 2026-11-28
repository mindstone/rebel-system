---
description: "Connect Kling AI to generate videos from text or images"
---

# Kling AI

Generate videos with AI: create videos from text prompts or transform images into video clips.


## What You Can Do

- **Text-to-video**: Generate videos from text descriptions
- **Image-to-video**: Animate still images into video
- **Check status**: Monitor video generation progress
- **Check balance**: View your API credits
- **Download results**: Keep generated videos on your computer

The default model is **Kling 2.6** (`kling-v2-6`). You can ask for **Kling 3.0** (`kling-v3`), which costs about twice as much per second. Kling 2.5 Turbo and older models are also available.


## Setup

Kling requires two API credentials: an **Access Key** and a **Secret Key**.

1. Open **Settings → Connectors**
2. Find **Kling** and click **Set up with Rebel**
3. Open [Kling API Keys](https://app.klingai.com/global/dev/api-key), create a key, and copy both values
4. Paste the **Access Key** and **Secret Key** into Rebel

Kling videos are usually 5–10 seconds long and take around 2–5 minutes to generate. Generated result URLs are valid for 30 days, so download anything you want to keep.


## Alternatives

Other video generation tools with MCP support:

- [Runway](rebel://library/rebel-system%2Fhelp-for-humans%2Fconnectors%2Frunway.md) — Video, image, audio, and voice generation
- [Luma MCP](https://github.com/lumalabs/luma-api-mcp) — Official Luma Dream Machine
- [Replicate MCP](https://replicate.com/docs/reference/mcp) — Access multiple video models
- [fal.ai MCP](https://docs.fal.ai/model-apis/mcp) — Multi-model video platform
- [MiniMax MCP](https://github.com/MiniMax-AI/MiniMax-MCP) — Official MiniMax video generation

Each platform has different strengths in video quality, style, and pricing. Explore alternatives based on your creative needs.


## See Also

- [MCP-tools-and-other-knowledge-sources](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md) — overview of all connectors
