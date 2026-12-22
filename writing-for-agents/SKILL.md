---
name: writing-for-agents
description: Writing documents that agents consume. Use when creating or editing skills, rules, or steering files (AGENTS.md, GEMINI.md, .agents/rules/*.md), or when reviewing them for bloat, no-ops, or weak triggers.
---

Reference for writing any document an agent consumes: a skill, an `AGENTS.md` / `GEMINI.md`, a rule file, a doc reached by a pointer. The packaging differs; the writing does not. The same levers make each one predictable: the agent takes the same _process_ every run, rather than producing the same output.

When the document is a skill, also read [`SKILL-MECHANICS.md`](SKILL-MECHANICS.md) for frontmatter, invocation choice, and router skills.

When you finish a document, run the [Self-check](#self-check) at the bottom.

## Context pointers

A **context pointer** is a reference held in the agent's context that names out-of-context material and encodes the condition for reaching it. A skill's `description` is one; a line in `AGENTS.md` naming a doc is the same object. The pointer's _wording_, not its target, decides when and how reliably the agent reaches the material. A must-have target behind a weak pointer is a variance bug: sharpen the wording first; inline the material only if sharpening fails.

A pointer does two jobs: say what the material is, and list the **branches** that should trigger reaching it (a branch is a distinct case the document handles). Every word of an always-loaded pointer costs on every turn, so prune harder than the body:

- **Front-load the leading word.** That is where the pointer does its triggering.
- **One trigger per branch.** Synonyms that rename one branch are one branch written twice; collapse them.
- **Cut identity the body already carries.**
- **Use the words you actually type.** The agent matches your prompt against the pointer. A pointer in words you never use does not fire. See [Language](#language).

## The two loads

Every document or pointer you add spends one of two budgets:

- **Context load**: always-loaded material sitting in the window every turn, whether or not it fires (an `AGENTS.md` line, a skill description).
- **Cognitive load**: the human's cost of remembering which documents exist and when to reach for each. The human is the index. Spend it where human judgement matters; remove it where it does not.

Material reached only through a pointer escapes context load at the price of the pointer's own line. Material with no pointer rides entirely on cognitive load.

## Information hierarchy

A document is built from **steps** (ordered actions) and **reference** (definitions, rules, facts consulted on demand). They mix freely. The core decision is where each piece sits on a ladder ranked by how immediately the agent needs it:

1. **In-file step**: what the agent does, in order.
2. **In-file reference**: consulted on demand. A flat peer-set (every rule of a review on one rung) is a fine arrangement.
3. **Disclosed reference**: pushed to a separate file behind a context pointer, loaded only when the pointer fires. Spans a sibling file through to external reference any document can point at.

Push too little down and the top bloats; push too much and you hide what the agent needs.

**Progressive disclosure** is the move down the ladder. Branching is the test: inline what every branch needs; push behind a pointer what only some branches reach. Reference that should be disclosed but sits among steps buries them and makes attending to them a coin-flip.

**Co-location**: keep a concept's definition, rules, and caveats under one heading, so reading one part brings its neighbours. Scattering fragments one meaning across many places.

**Sprawl** is a document simply too long, even if every line is unique and live. Attention thins. Cure: disclose reference behind pointers; split by branch or sequence.

## Steps and completion criteria

Every step ends on a **completion criterion**: the condition that tells the agent the work is done.

- **Clarity**: can the agent tell done from not-done? A vague bound ("understanding reached") invites **premature completion**, with attention slipping to _being done_ because later steps are visible. Sharpen the bound first. Only if it stays fuzzy _and_ you observe the rush, hide later steps by splitting across a real context boundary (a hand-off or subagent dispatch; an inline call leaves them in context).
- **Demand**: how much it requires. "Every modified model accounted for" forces more legwork than "produce a change list". Demand also binds flat reference: "every rule applied".

The strongest criteria are both checkable and exhaustive.

## When to split

Splitting spends one of the two loads, so split only when the cut earns it:

- **By sequence**: when post-completion steps tempt the agent to rush the current one. Beware the reverse: merging sequences exposes each step to what follows.
- **By invocation** (skills only): see [`SKILL-MECHANICS.md`](SKILL-MECHANICS.md).

## Leading words

A **leading word** is a compact concept already in the model's pretraining that the agent thinks with while running the document (_lesson_, _fog of war_, _tracer bullets_). Repeat it as a token, never as a sentence; it anchors a region of behaviour in few tokens by recruiting priors the model holds. A coined word recruits no priors and costs definition tokens, so reach for an existing word first.

It anchors twice: in the body (_execution_: the same behaviour each time the word appears) and in a pointer (_invocation_: the same word in your prompts, docs, and code links the pointer to the material).

Hunt for restatements a single word can retire: a triad spelled out at three sites, a pointer spending a sentence on one idea. Example: "fast, deterministic, low-overhead" becomes _tight_.

**Negation** is the failure mode beside this lever. Steering by prohibition drags the forbidden behaviour into context and makes it more available. State the target behaviour ("write one-line comments"), not the ban. A prohibition earns its place only as a hard guardrail you cannot phrase positively; pair it with the positive target.

## Language

Documents for agents can be written in any language. Two rules hold in every language:

- The `description` and leading words must match the words **you actually use** when prompting. If you say 「審查」 and the description says only "code review", the match is weak. Write the term you type; add a second term only when it is a genuinely different branch.
- Keep one term per concept across all files. A leading word loses its anchoring when the same idea appears under two names.

## Pruning

- **Single source of truth.** Keep each meaning in one authoritative place. Duplication costs tokens and maintenance, and inflates a meaning's prominence past its rank.
- **The environment is a source of truth too** (`package.json` scripts, config files, directory layout, `--help` output). A document that restates it is a **cache**, worth its load only when the lookup is expensive. Cache what the agent cannot find by looking: the unwritten convention, the reason behind a choice, the gotcha no config confesses.
- **Relevance.** A line loses it by never bearing on the task (exposition, or a branch that should be disclosed) or by going stale. Without a pruning discipline the default fate is **sediment**: stale layers that settle because adding feels safe and removing feels risky.
- **Hunt no-ops sentence by sentence.** An instruction the model already obeys by default pays load to say nothing. The test is "does it change behaviour versus the default?", which is model-relative: settle disagreements by running the document, not by debate. When a sentence fails, delete the whole sentence. A leading word too weak to beat the default ("be thorough") is also a no-op; the fix is a stronger word ("relentless"), not a new technique.

## Antigravity specifics

Facts below come from the Antigravity customization docs. Anything marked _observed_ is not documented.

**Where documents live**
- Skills: `<root>/skills/<name>/SKILL.md`, with optional `scripts/`, `references/`, `examples/`, `resources/`. Roots: workspace `.agents/` (walked up from the working directory to the repo root) and global `~/.gemini/config/`.
- Rules: `GEMINI.md` / `AGENTS.md` in any directory, always active for that directory and below. Frontmatter is optional; only a leading `description` or `summary` is extracted.
- Priority on a name clash: workspace project, then declared configs (`skills.json` / `plugins.json`), then global, then built-in.

**Budgets that shape how you write**
- Each rule file is capped at 24,000 bytes and truncated on line boundaries above that.
- Always-on and global rules share a 20,000-token budget. Over-budget rules are demoted to file-path pointers the agent reads on demand. A rule that is demoted has become a pointer, so its first lines now decide whether it is ever read.
- Skills are never loaded by default; only name and description are injected. The description is the whole trigger.

**Skill descriptions**: state what the skill does _and_ when to use it, in the third person.

**Skill helpers**: put bulky reference in `references/` and link it; put command sequences in `scripts/` and link them; always include how the agent verifies a step worked.

**`disable-model-invocation: true`** _(observed, not in the docs)_: skills carrying it stay out of the agent's reach and fire only when the user types the slash command. Check the behaviour in your build before relying on it.

## Self-check

Run after writing or editing any steering document:

1. Does every step end on a completion criterion the agent could check?
2. Is every instruction phrased as the behaviour to do, with bans only where no positive phrasing exists?
3. Does each meaning live in exactly one place?
4. Is anything restated that the environment already answers (scripts, config, layout)?
5. Would deleting each sentence change the agent's behaviour? If not, delete it.
6. Does every pointer start with its leading word, one trigger per branch, in words you actually type?
7. Is anything needed by only some branches sitting in the main file?
8. For `AGENTS.md` / `GEMINI.md`: is it navigation pointers only, and under the size limits above?
