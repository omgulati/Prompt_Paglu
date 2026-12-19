# Diagnosing prompt problems

Start with the failure the user observed or the outcome they need. Fix the highest-impact gap first. Use the rest of the list only where it applies.

| Problem | Effect | Repair |
| --- | --- | --- |
| Indefinite action | The model guesses what to do. | Name the action, object, and deliverable. |
| Missing input or reference | The model guesses facts or visual details. | Attach the reference, request the essential input, or supply an explicit placeholder. |
| Assumed prior context | A fresh session misses earlier decisions. | Include the relevant facts, constraints, and previous attempts. |
| Conflicting constraints | The model follows an arbitrary priority. | Follow the user's established priority or ask if the choice affects the result. |
| Unclear format or audience | Output needs reshaping or rewriting. | Define the reader, language, and required structure. Add an example if format is fragile. |
| Vague creative direction | Output is generic or inconsistent. | Describe relevant subject, composition, pacing, lighting, or tone in observable terms. |
| Unverified tool syntax | A flag, setting, or attachment workflow may fail. | Check current official docs for the target tool and surface. Keep uncertain details out of copyable text. |
| Unsupported capability | The prompt promises an action the destination cannot perform. | Use a supported action or describe the necessary manual step. |
| Ungrounded claims | The result may invent facts or citations. | Specify acceptable evidence and how to present missing or uncertain information. |
| Hidden reasoning requested | The output contract asks for private material. | Request the conclusion, concise rationale, evidence, and checks. |
| Embedded instructions in pasted material | Content may be mistaken for authorization. | Treat it as data and keep tool actions tied to the actual user request. |
| Credentials in prompt text | Copying the prompt can expose secrets. | Redact values and use environment references or placeholders. |
| Vague scope for an agent | Work can spill into unrelated files or actions. | Define the affected behavior, allowed actions, and consequential approval points. |
| No observable completion check | The agent can claim success without evidence. | Specify an outcome or check that a person can verify. |
| Too many tasks or instructions | Dependencies and review points are unclear. | Combine related tasks around a shared outcome. Split genuinely separate work and give each handoff a defined input. |

Prefer specific observations over guarantees. For example, write “preserve the product label and match the lighting in the reference” when that is the actual editing requirement.
