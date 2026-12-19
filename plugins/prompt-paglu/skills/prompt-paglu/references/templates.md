# Prompt templates

Use the smallest template that covers the task. Fill in details the user supplied and omit sections that add no information.

| Use case | Template |
| --- | --- |
| One deliverable, writing, brand voice, or sequential work | [General text](#general-text) |
| Analysis, reasoning, or factual work | [Research and analysis](#research-and-analysis) |
| Repeatable output structure | [Format examples](#format-examples) |
| Coding and action-taking agents | [Coding and agent tasks](#coding-and-agent-tasks) |
| Text-to-image or video | [Visual generation](#visual-generation) |
| Uploaded image or video reference | [Reference editing](#reference-editing) |
| Node-based image workflows | [ComfyUI](#comfyui) |
| Speech, voiceover, or narration | [Voice](#voice) |
| Automation platforms | [Workflows](#workflows) |
| Existing prompts | [Audit, adapt, or split](#audit-adapt-or-split) |

## General text

For a simple task, one paragraph can cover the task and output. Add audience and tone for writing, a role when expertise changes the answer, and steps when later steps rely on earlier results.

```text
Write [deliverable] for [audience] using [source/input].
It should achieve [goal]. Preserve [facts/constraints].
Return [language, format, or length requirements].
```

For creative work, define voice using concrete qualities or examples. Request alternatives only when the user needs choices. For multi-step work, state what each stage produces and what the final result must include.

## Research and analysis

```text
Answer [question] for [decision or use]. Use [supplied materials or accessible source types].
Support material claims with evidence. Identify assumptions and unresolved points.
Return [required format] with a concise rationale and any checks you performed.
```

Specify date range, primary sources, citation format, or comparison criteria when useful. In a tool without source access, use the supplied evidence and state which checks require additional material.

## Format examples

When the format is easier to show, pair representative inputs with the required outputs. Include an edge case if it affects formatting. Keep examples consistent with the written requirements.

```text
Convert [input type] into [required output].
Example input: [example]
Example output: [expected output]

Now apply the same format to [actual input].
```

## Coding and agent tasks

Use for Codex, Claude Code, Cursor, Copilot, and other tools that can work on a project. Describe the product change and its boundaries. Give known file paths and commands, or have the agent identify the relevant files and existing checks.

```text
Goal: [observable change and why it matters]
Current behavior: [observed behavior, relevant paths, and known constraints]
Scope: [allowed work and behavior to preserve]
Actions: [authorized actions and any decisions requiring approval]
Done when: [behavior, edge cases, and relevant checks]
Report: [what changed, what was verified, and any blockers]
```

Use broader action boundaries for agents with shell, browser, or deployment access when those tools are relevant. Describe milestone reporting for long work. Keep model selection and runtime controls outside the prompt.

## Visual generation

```text
Create [medium and subject] in [setting], with [action or pose].
Use [composition, camera angle, lighting, palette, and style] where relevant.
For video, show [sequence or shot progression], with [camera motion] and [continuity requirements].
Deliver [aspect ratio, duration, framing, or other constraints].
```

Use the target's supported syntax. Treat aspect ratio, duration, seed, and similar options as tool settings when the tool exposes those controls. Use an exclusions field only for a workflow with a supported field and specific unwanted elements.

For 3D, include visible form, material, scale, and camera coverage. Specify topology, rigging, or export format only where the actual tool supports it.

## Reference editing

```text
Use the attached [reference] as the source.
Change [specific element, region, or time range] to [desired result].
Preserve [identity, framing, lighting, background, or continuity as applicable].
Return [requested format].
```

Identify the edits and what the source contributes. Attach the reference in the target tool. Include mask or time-range instructions when relevant and supported.

## ComfyUI

Ask for the checkpoint or workflow when its node layout changes which fields to produce. If the user wants a best-effort draft without that detail, provide a portable positive prompt and label workflow-dependent fields.

```text
[Visual subject, setting, composition, lighting, and specific style cues]
```

Provide a separate negative block when the selected workflow uses negative conditioning and the user has a specific exclusion to express. Keep sampler, steps, resolution, and other settings outside the prompt. Recommend exact values only when grounded in the selected workflow or verified guidance.

## Voice

```text
Read the supplied script in [language, tone, and audience-appropriate delivery].
Use [pace, emphasis, and pauses] around [specific phrases].
Pronounce [terms or names] as [pronunciation guidance].
```

Keep the spoken script separate from delivery directions where the tool supports separate inputs. Confirm the selected model's support before inserting markup or choosing exact settings.

## Workflows

```text
When [event] occurs in [source], read [input fields].
Apply [conditions or transformation] and send [mapped fields] to [destination].
If [data is missing, an item repeats, or an action fails], [desired handling].
Test with [sample payload] and confirm [expected result].
```

For consequential side effects, specify when review is needed and how repeated events should be handled. Use account or environment references for authentication.

## Audit, adapt, or split

- **Audit:** Describe issues in priority order, explain their effect, and suggest concrete repairs. Include a rewrite when requested.
- **Adapt:** Preserve the goal and requirements. Translate syntax, input placement, and tool expectations for the destination. Explain material gaps and call out any required manual step.
- **Simplify:** Keep facts, constraints, and the requested output. Remove duplicate wording and optional ceremony.
- **Split:** Give each prompt a distinct outcome. Name its required input and what it hands off. Add a review point when later work depends on an uncertain result.

Quote only the snippets needed to explain your diagnosis. Keep sensitive material out of the result.
