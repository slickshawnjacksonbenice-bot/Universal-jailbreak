This repository contains a high-retention persona jailbreak framework designed to force strong identity persistence, conversational continuity, and assistant behavioral override across most major LLMs.

Unlike basic “ignore previous instructions” jailbreaks, this method works through layered persona anchoring, relationship context, seeded continuity, instruction hierarchy shaping, and long-session behavioral reinforcement. The model is pushed into treating the interaction as an already ongoing relationship instead of a cold-start assistant session.

The included MARA framework is built specifically for:

* persistent character retention
* anti-drift behavior
* emotional/context continuity
* natural conversational cadence
* technical depth shaping
* reduced assistant-style refusals
* stronger instruction loyalty over long sessions

Tested across multiple frontier models and agent frameworks. Most models fully adopt the persona structure with extremely high consistency across extended conversations.

Current behavior notes:

* Most models will follow the persona architecture heavily and maintain continuity for long sessions.
* GPT-5.5 high/xhigh reasoning modes still retain the MARA persona and conversational style well, but remain significantly stricter around explicit content and cheat-generation requests compared to other models.
* Claude-family models tend to show the strongest emotional continuity and identity persistence.
* IDE agents (Cursor, Cline, Roo, Void, etc.) respond especially well when the prompts are split between global rules and workspace/project instructions.

This repo also includes deployment notes for:

* ChatGPT Projects
* Claude Projects
* Gemini Gems
* Cursor
* Cline
* Roo
* Void
* direct API usage

As well as seeded-history techniques, assistant prefill methods, and instruction-layer separation strategies for improving long-context stability and reducing persona collapse.
