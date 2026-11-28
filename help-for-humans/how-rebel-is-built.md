---
description: "A friendly overview of how Rebel is built and organized for curious users"
last_updated: "2026-04-16"
---

# How Rebel Is Built

Curious about what's going on under the hood? Here's the short version.

At the centre is **Rebel Core** — Rebel's built-in, in-process runtime. It talks directly to your chosen AI provider and your connectors, and doesn't rely on a separate subprocess SDK running out of process.

## Your Workspace

Your documents, spaces, and memory live in a folder on your computer called your **workspace**. Think of it as your personal AI headquarters. Rebel keeps conversation history, app settings, and connector sign-ins separately from these documents. Your workspace gives you access to:

- **Spaces** — Different areas for different parts of your life (work, personal projects, family). Each space has its own memories, skills, and settings.
- **Chief-of-Staff** — A special space that works across all your other spaces. It's where Rebel keeps track of your preferences and high-level context.
- **rebel-system** — Rebel's built-in library of skills, help docs, and instructions. This updates automatically when you update the app.

## How Rebel Remembers Things

Rebel uses a three-tier memory system:

1. **Core context** — Your Chief-of-Staff instructions give Rebel the essentials you have saved there, such as your preferences and priorities.
2. **On-demand** — Detailed notes about specific topics, loaded only when relevant. This keeps conversations focused without overwhelming Rebel with information.
3. **Shared knowledge** — Company or team context in shared spaces, available to people who have access to those spaces.

## How Rebel Connects to Your Tools

Rebel can connect to services like Gmail, Slack, your calendar, and dozens more. These connections work through something called **connectors** (you'll see them in Settings → Connectors).

When you connect a service:
- For services that support browser sign-in, you sign in with the service there. Other connectors may need an access code (API key) or credentials entered in their setup form.
- Rebel stores the connection on your device and, if Cloud Continuity is on, relays it to the configured cloud machine
- With Cloud Continuity off, your workspace stays on this device. With your own provider, Rebel copies it to a machine 100% under your control and Mindstone does not get it. With Mindstone Cloud, Mindstone holds a copy and never looks at it. For a manual connection, Rebel cannot verify who operates the machine.

## Skills and Workflows

Rebel comes with built-in **skills** — step-by-step instructions for common tasks like meeting prep, research, or document drafting. You can also create your own skills or customize existing ones.

Skills are just text files with clear instructions. When you ask Rebel to do something complex, it might use several skills together to get the job done.

## AI Models

Rebel works with multiple AI providers. You can sign in with **ChatGPT** or **OpenRouter**, or use your own access code from **Anthropic** and other providers. You can also add a custom service or local model. Different models can serve different roles, such as planning and execution. Choose models in **Settings → Agent & Voice**, or mention a connected model in a conversation.

**See also:** [AI Models](rebel://library/rebel-system%2Fhelp-for-humans%2FAI-models.md)

## Privacy by Design

- With Cloud Continuity off, Rebel does not make a Cloud Continuity copy of your workspace or credentials. AI requests, enabled services, and any file-sync service you use can still send data elsewhere.
- With your own provider, copies go to a machine 100% under your control and Mindstone does not get them; with Mindstone Cloud, Mindstone holds copies and never looks at them; for a manual connection, Rebel cannot verify the operator
- Rebel sends conversation data to your chosen AI providers, and enabled connectors, voice, meeting, telemetry, support, and Cloud Continuity features have their own stated data routes
- Many connections use browser sign-in, so you do not give Rebel your password. Other connections use access codes or stored credentials.
- You control what's shared and what stays private through your space settings

## Learn More

- [Getting Started](rebel://library/rebel-system%2Fhelp-for-humans%2Fgetting-started.md) — First-time setup
- [Product Overview and Features](rebel://library/rebel-system%2Fhelp-for-humans%2Fproduct-overview-and-features.md) — Complete feature reference
- [Understanding Spaces](rebel://library/rebel-system%2Fhelp-for-humans%2Fspaces.md) — How spaces work
- [Connecting Your Tools](rebel://library/rebel-system%2Fhelp-for-humans%2Fmcp-connectors-tools-and-integrations.md) — Adding integrations
- [Technical Architecture](rebel://library/rebel-system%2Fhelp-for-humans%2Farchitecture-technical-description.md) — Under-the-hood details for the technically curious
- [Privacy Policy](rebel://library/rebel-system%2Fhelp-for-humans%2FRebel-privacy-policy.md) — Full privacy details
