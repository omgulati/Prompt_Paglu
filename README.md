# Prompt Paglu

<p align="center">
  <img src="plugins/prompt-paglu/assets/logo.jpg" alt="Prompt Paglu mascot" width="220">
</p>

**A practical prompt-engineering assistant for Codex and other AI tools.**

Prompt Paglu turns rough ideas into clear, efficient, tool-specific prompts. It can create prompts from scratch, improve weak prompts, adapt prompts between tools, and decompile complex prompts.

## Install in Codex

In a terminal with Codex CLI installed, run:

```bash
codex plugin marketplace add omgulati/PROMPT-MASTER-
```

Then open Codex, run `/plugins`, choose **Prompt Paglu** from this marketplace, and select **Install**.

To inspect or refresh the marketplace later:

```bash
codex plugin marketplace list
codex plugin marketplace upgrade prompt-paglu-marketplace
```

## What it does

- Create a ready-to-use prompt from a rough idea.
- Improve or debug an existing prompt.
- Adapt prompts between AI tools while preserving intent.
- Decompile, simplify, or split complex prompts.
- Add scope, acceptance criteria, safety boundaries, and verification for agentic coding tasks.
- Cover LLMs, coding agents, image/video generation, voice, and workflow automation tools.

Prompt Paglu generates prompts and guidance; it does not connect to or execute third-party AI services by itself.

## Repository layout

- `.agents/plugins/marketplace.json` — Codex marketplace catalog.
- `plugins/prompt-paglu/plugin.json` — portable plugin manifest.
- `plugins/prompt-paglu/skills/prompt-paglu/` — Prompt Paglu skill and references.
- `plugins/prompt-paglu/assets/logo.jpg` — mascot branding.

## Credits and license

Prompt Paglu is an adapted and extended package based on [nidhinjs/prompt-master](https://github.com/nidhinjs/prompt-master), distributed under the MIT License. The upstream copyright and license notice are retained in [LICENSE](LICENSE).

Prompt Paglu's branding and mascot are separate assets.
