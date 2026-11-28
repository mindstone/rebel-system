---
description: "Connect Runway to generate video, images, speech, sound effects, and other media"
---

# Runway

Generate and manage AI media from Rebel with Runway: videos, images, speech, sound effects, voice work, and more.

## What You Can Do

- **Generate video** from text, images, or another video
- **Generate images** from text, with optional reference images
- **Create speech and sound effects**
- **Dub or isolate voices**, and create or manage custom voices
- **Check, wait for, cancel, and download** generation tasks
- **Check your credit balance and usage**

## Models You Can Ask For

Ask Rebel for a model by name:

- **Video:** Gen-4.5, Gen-4 Turbo, Veo 3.1 and Veo 3.1 Fast. Newer choices include Kling 4.0 and Flash, Seedance 2.5 and Flash, Gemini Omni Flash, MiniMax Hailuo 3 and H3 Max, Wan 3 and Prime, Grok Imagine and Lite, and HappyHorse.
- **Images:** Gen-4 Image and Turbo, Gemini 2.5 Flash, Nano Banana Pro, GPT Image 2.6 Sunburst and Flare, Nano Banana 2.1, Gemini 3.1 Flash and Flash Lite, Seedream 5.5, MiniMax H3, Ideogram 4.5, Grok Imagine, Muse, and Bria Fibo.
- **Speech:** ElevenLabs Multilingual v2, v3, and v4. Version 4 accepts up to 2,500 characters, including cues such as `[whispers]` and `[pause]`.

Kling 4.0 and the other newer additions, including ElevenLabs v4, were added from Runway's documentation and haven't been tested against the live service yet. For these additions, unsupported settings are rejected before anything is sent or charged. Veo 3 is no longer offered; use Veo 3.1 instead.

## Setup

Runway needs an API key and account credits:

1. Open **Settings → Connectors** in Rebel.
2. Find **Runway ML** and click **Set up with Rebel**.
3. Open the [Runway Developer Portal](https://dev.runwayml.com/), create an API key, and copy it.
4. Add credits in Runway's Billing tab. Runway's current setup requires at least $10 in credits.
5. Paste the API key into Rebel and save the connection.

## Good to Know

- Generation tasks run asynchronously. Rebel can wait for a task or check its status later.
- Runway supports several video, image, and speech models. The available options depend on the kind of media you are generating.
- Download generated files if you want to keep them. Runway's uploaded media is temporary, and local downloads go to the location Rebel allows.

## See Also

- [Kling AI](rebel://library/rebel-system%2Fhelp-for-humans%2Fconnectors%2Fkling.md) — another video-generation connector
- [MCP tools and other knowledge sources](rebel://library/rebel-system%2Fhelp-for-humans%2Fmcp-connectors-tools-and-integrations.md) — overview of all connectors
