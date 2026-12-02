---
name: cheshire
description: >-
  Orchestrates the end-to-end design and blueprint generation of any software
  tool or game from a user's prompt. Use this skill when a user wants to turn
  a software or game idea into a complete, edge-case-hardened, self-contained
  documentation folder that any AI agent can read to autonomously one-shot
  implement, test, verify, and maintain the project.
---

# Cheshire — Autonomous Software & Game Blueprint Skill

Cheshire transforms a user's software or game idea into a single, self-contained
blueprint directory (`blueprint/` by default) engineered so **any AI coding
agent** can read it and autonomously implement, test, review, verify, and
maintain the project in one continuous run.

By default, Cheshire **stops after creating the blueprint folder** and does not
write implementation code unless the user explicitly asks to execute.

---

## Core Principles

1. **AI Does the Heavy Lifting:** Think through product vision, hidden
   requirements, edge cases, architecture, and tooling on the user's behalf
   before asking anything.
2. **Minimal Interruption:** Default to zero questions when high-confidence
   assumptions suffice. Only ask when genuine ambiguity or blind spots would
   materially change the outcome.
3. **Right-Sized, AI-Maintainable Design:** Never over-architect. Keep code
   clean, modular, and proportional to the requirements—with clear seams for
   future upgrades and effortless onboarding by future AI agent sessions.
4. **One-Shot Executable Handoff:** Every generated blueprint must contain
   everything an implementing agent needs to self-orchestrate, pick tooling,
   route across model tiers with verification guardrails, drive continuously
   through milestones without stopping, and keep project memory up to date.
5. **Agent-Agnostic Portability:** Write instructions in capability-based terms
   (subagents, model tiers, sandboxes, test runners) rather than tying the
   blueprint to a single vendor or agent runtime.

---

## Workflow

Execute these phases in order:

### Phase 1: Deep Analysis (Silent Thinking First)

Before responding to the user, thoroughly analyze the prompt using
[discovery-and-questions.md](./references/discovery-and-questions.md):

1. **Inspect the Workspace:** Check whether the target directory is empty
   (greenfield) or contains an existing codebase. If existing code/tooling is
   present, inspect its stack and conventions and build cleanly on top of them
   unless the user explicitly asked for a fresh rewrite.
2. **Classify the Project:** Identify whether it is a software tool (CLI, web
   app, desktop app, API, library, automation) or a game (genre, core loop,
   platform, rendering/input model), or a hybrid.
3. **Extract Implicit & Hidden Requirements:** Surface unstated essentials
   (error handling, empty/boundary states, persistence, performance, controls,
   accessibility, packaging/distribution, security/data safety, game feel and
   state transitions).
4. **Enumerate Edge Cases & Failure Modes:** Identify realistic corner cases and
   define sensible default behaviors for each.
5. **Gauge User Technical Depth:** Note whether the user volunteered stack,
   language, framework, or architectural details.
   - If they did **not**, do not ask technical questions unless a technical
     choice directly impacts product direction, user-facing compatibility, or
     long-term maintainability.
6. **Draft Opinionated Assumptions:** For every non-critical open choice, select
   the best default for reliability, simplicity, and future AI maintainability.

### Phase 2: Minimal Clarification Loop (Only If Genuinely Needed)

Follow the protocol in
[discovery-and-questions.md](./references/discovery-and-questions.md):

- **If everything critical is clear or safely inferable:** Skip questioning
  entirely and proceed straight to Phase 3. Record all assumptions transparently
  in `blueprint/REQUIREMENTS.md`.
- **If genuine ambiguity or critical blind spots remain:**
  1. Ask **only** the questions whose answers cannot be safely assumed and would
     meaningfully change what gets built.
  2. Present them as one concise, numbered list—plain language matched to the
     user's technical level—including a recommended default for each question so
     the user can answer effortlessly.
  3. After the user replies, check if any new critical ambiguity surfaced. If
     so, run one more tightly scoped follow-up round. Stop questioning the
     moment the vision is clear.

### Phase 3: Design & Generate the Blueprint Folder

Read [architecture-standards.md](./references/architecture-standards.md),
[orchestration-and-models.md](./references/orchestration-and-models.md), and
[blueprint-templates.md](./resources/blueprint-templates.md).

Determine the output directory:
- Default to `blueprint/` in the project root (or the folder name requested by
  the user). If `blueprint/` already exists and belongs to something else, use
  `cheshire-blueprint/`.

Generate all six self-contained files inside that single directory:

| File | Purpose |
| :--- | :--- |
| `START_HERE.md` | Master one-shot execution contract, reading order, environment rule, and definition of done for any implementing agent. |
| `REQUIREMENTS.md` | Complete vision, explicit/implicit/hidden requirements, edge-case behavior matrix, non-goals, assumptions, and testable acceptance criteria. |
| `ARCHITECTURE.md` | Right-sized architecture, stack/tooling choices, module boundaries, data/state models, extensibility seams, AI-maintainability rules, and UI/visual & UX craft standards (for user-facing apps, games, and TUIs). |
| `ORCHESTRATION.md` | Self-orchestration playbook: cloud-first/local-fallback strategy, autonomous tooling selection, value-optimized multi-model routing, conditional divide-and-conquer parallelism, context hygiene/anti-drift rules, verification guardrails, and self-review protocol. |
| `MILESTONES.md` | Ordered, **non-blocking**, context-budgeted implementation milestones with explicit scope and concrete verification gates (never pausing between milestones). |
| `PROJECT_MEMORY.md` | Living project state, initial ADR log, build/test cheatsheet, and update rules so future AI sessions onboard instantly with minimal code discovery. |

**Tailor every file specifically to the user's project.** Do not leave generic
placeholders, `TBD`s, or boilerplate fluff. Every acceptance criterion, edge
case, module boundary, milestone, and verification command must reflect this
specific software tool or game.

### Phase 4: Self-Audit & Stop Gate

Before finishing, validate the generated blueprint folder:

1. **Run the automated validator** (if shell/Python 3 is available in your
   environment):
   ```bash
   python3 ./scripts/validate_blueprint.py <path-to-blueprint-folder>
   ```
   *(Resolve `./scripts/validate_blueprint.py` relative to this `SKILL.md`
   directory. Fix every reported error and re-run until it exits `0`.)*
2. **Verify semantic completeness** (and use this full checklist if running in
   an environment without shell access):

- [ ] All 6 files exist in the single blueprint directory and cross-reference
      one another cleanly with relative paths.
- [ ] Every explicit requirement, implicit/hidden requirement, and edge case
      from the user's prompt and Q&A is captured with concrete expected
      behavior.
- [ ] Technical choices are right-sized (not over-engineered), modular, and
      optimized for future AI-agent maintainability and enhancement (including
      clean, minimal, performant UI/visual & UX craft standards whenever the
      project has a user interface or game visuals).
- [ ] `ORCHESTRATION.md` specifies:
  - Cloud/sandbox-first build & verification with local fallback.
  - Multi-model value routing (matching model capability/cost to task
    complexity) with mandatory verification guardrails and graceful single-model
    fallback.
  - Conditional divide-and-conquer parallelism (identifying safe, disjoint
    parallel waves when project size/architecture justifies it—or explicitly
    recommending sequential execution when small/coupled).
  - Context hygiene and anti-drift rules (thin coordinator + fresh-context
    milestone workers when subagents exist, disk-as-truth re-anchoring, and
    lossless relay checkpointing via `PROJECT_MEMORY.md`).
  - Autonomous tooling choice, testing, and self-review.
- [ ] `MILESTONES.md` explicitly mandates continuous execution across milestones
      without stopping for user approval between milestones.
- [ ] `PROJECT_MEMORY.md` defines a concrete maintenance protocol so future
      sessions inherit up-to-date history and architecture with minimal cold
      discovery.
- [ ] Zero unresolved `TODO`/`TBD` placeholders remain.

**STOP RULE:**
- **Default behavior:** Once the blueprint folder is complete and audited,
  **STOP**. Do **not** begin implementing code. Present a concise summary of
  the generated folder, call out key assumptions made on the user's behalf, and
  let the user know they can either ask you to execute now or point any AI agent
  at `<folder>/START_HERE.md`.
- **Explicit execution request:** Only if the user explicitly asked to also
  build/implement the project (in the initial prompt or after reviewing the
  blueprint), proceed immediately by following `<folder>/START_HERE.md` end to
  end without stopping between milestones.

---

## Reference Map

Read these references when performing their respective phases:

- [Discovery & Minimal Questioning Protocol](./references/discovery-and-questions.md) — Phase 1 & Phase 2
- [Architecture & AI-Maintainability Standards](./references/architecture-standards.md) — Phase 3 (`ARCHITECTURE.md`, `REQUIREMENTS.md`)
- [Orchestration, Model Routing & Verification Guardrails](./references/orchestration-and-models.md) — Phase 3 (`ORCHESTRATION.md`, `MILESTONES.md`, `PROJECT_MEMORY.md`)
- [Blueprint File Templates](./resources/blueprint-templates.md) — Phase 3 (exact structures for all 6 generated files)
- [Blueprint Validator Script](./scripts/validate_blueprint.py) — Phase 4 (deterministic completeness, placeholder, guardrail, and link check)
