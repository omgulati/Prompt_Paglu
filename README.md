# Prompt Paglu

<p align="center">
  <img src="plugins/prompt-paglu/assets/logo.png" alt="Prompt Paglu mascot" width="180">
</p>

Prompt Paglu is a Codex plugin for writing, improving, and adapting prompts. Give it a rough idea or a draft and tell it which AI tool you plan to use.

## Install in Codex

Run these commands in a terminal with the Codex CLI installed.

```sh
codex plugin marketplace add omgulati/Prompt_Paglu
codex plugin add prompt-paglu@prompt-paglu-marketplace
codex plugin list --marketplace prompt-paglu-marketplace
```

You can also open `/plugins` in Codex after adding the marketplace and install **Prompt Paglu** there. Start a new Codex chat after installing. This repository distributes Prompt Paglu through a GitHub-hosted Codex marketplace.

## Try it

In a new chat, select **Prompt Paglu** from the skill picker or start with one of these requests.

| Goal | Example |
| --- | --- |
| Create a prompt | “Write a ChatGPT prompt that turns lecture notes into a 10-question quiz with an answer key.” |
| Improve a prompt | “Improve this video prompt for Runway. Keep it as one continuous shot. [Paste draft.]” |
| Adapt a prompt | “Adapt this Midjourney prompt for ChatGPT image generation and preserve the composition. [Paste draft.]” |
| Audit a prompt | “Audit this Codex prompt. Tell me where the agent might make the wrong changes. [Paste draft.]” |

Prompt Paglu produces prompt text and guidance. You paste the result into the destination tool and run it there.

## Update

```sh
codex plugin marketplace upgrade prompt-paglu-marketplace
codex plugin add prompt-paglu@prompt-paglu-marketplace
codex plugin list --marketplace prompt-paglu-marketplace
```

### What changed in 1.1.2

- Clarified copyright for original contributions and included the upstream MIT notice separately.

### What changed in 1.1.1

- Restored the original PNG mascot for the plugin icon.

### What changed in 1.1.0

- Requests with enough context can go straight to a draft. Tool-specific questions appear when the answer changes the result.
- Prompt audits, adaptations, and splits each have a clear output format, with separate guidance for references, voice, and workflow prompts.
- Tool settings belong in a short setup note. Pasted prompts are treated as material to review, and credentials are redacted.

## Feedback and licensing

For a bug report, share the target tool, expected behavior, and a sanitized example in [GitHub Issues](https://github.com/omgulati/Prompt_Paglu/issues).

Om Gulati's original software and documentation contributions to Prompt Paglu are available under the MIT License. [License](LICENSE)

Prompt Paglu includes material adapted from Prompt Master. Its original MIT license and copyright notice are included in the repository and the distributed plugin. [Third-party notices](THIRD_PARTY_NOTICES.md) · [Prompt Master](https://github.com/nidhinjs/prompt-master)

The Prompt Paglu mascot and branding are separate assets.
