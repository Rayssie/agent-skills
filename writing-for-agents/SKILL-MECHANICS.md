# Skill mechanics

The skill-specific branch of [`writing-for-agents`](SKILL.md): frontmatter, the invocation choice, and router skills. Everything else about writing a skill is the universal reference in `SKILL.md`.

## Frontmatter

`name` (lowercase, hyphenated, unique) and `description` are required. The description is the skill's context pointer; apply the pointer rules in `SKILL.md` in full.

## Invocation

Two choices, trading the two loads:

- **Model-invoked**: keep a `description` that carries the trigger branches. The agent can fire it autonomously and other skills can reach it. You can still type its name; a description only adds agent discovery, never removes the human's. Cost: permanent context load. A model-invoked skill whose content is all reference is also the one home for reference shared by several skills.
- **User-invoked**: set `disable-model-invocation: true` _(observed, not documented)_. The description becomes a one-line human-facing summary with trigger lists stripped. Zero context load, but you are the index who must remember it exists, and no other skill can fire it.

Pick model-invocation only when the agent must reach the skill on its own, or another skill must. If it only ever fires by hand, make it user-invoked.

Reference needed by two user-invoked skills lives in neither: with no descriptions, neither can fire the other. Put it in a plain file outside the skill system that any skill can point at.

## Splitting by invocation

Split off a model-invoked skill when a distinct leading word, one you actually use in prompts, should trigger it on its own, or another skill must reach it. The new always-loaded description costs context load, so the independent reach has to be worth it.

## Router skills

When user-invoked skills multiply past what you can remember, add a **router skill**: one user-invoked skill that names the others and when to reach for each. The human remembers one name instead of many. It can only hint, never fire them.
