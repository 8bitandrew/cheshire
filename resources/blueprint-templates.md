# Blueprint File Templates

Use these templates when generating the target project's single blueprint
directory (default: `blueprint/`). Replace every `<placeholder>` with concrete,
project-specific content. Remove any template notes and leave zero `TBD` or
`TODO` placeholders behind.

---

## File 1: `START_HERE.md`

```markdown
# <Project Name> — Autonomous Implementation & Maintenance Entry Point

> **For any AI agent reading this folder:** This directory contains the
> complete specification, architecture, orchestration rules, milestones, and
> living memory for **<Project Name>**. You have everything needed to implement,
> test, verify, and maintain this project autonomously.

## Quick Context
- **What we are building:** <1–2 sentence product summary>
- **Category:** <Software Tool (CLI/Web/Desktop/API/Library) | Game (Genre & Platform)>
- **Current Phase:** Blueprint Complete — Ready for One-Shot Implementation *(update to "Implemented / Maintenance" once complete)*

## Reading Order

### If Implementing From Scratch (First Build)
Read all files in this folder in order before writing code:
1. [`REQUIREMENTS.md`](./REQUIREMENTS.md) — Complete functional, hidden, and edge-case specification + acceptance criteria.
2. [`ARCHITECTURE.md`](./ARCHITECTURE.md) — Right-sized system design, stack, module boundaries, invariants, and extension seams.
3. [`ORCHESTRATION.md`](./ORCHESTRATION.md) — Environment rules (cloud-first/local-fallback), tooling autonomy, multi-model value routing, verification guardrails, and self-review protocol.
4. [`MILESTONES.md`](./MILESTONES.md) — Ordered, continuous milestones and verification gates.
5. [`PROJECT_MEMORY.md`](./PROJECT_MEMORY.md) — Initial decision log and living state file you will keep updated.

### If Returning in a Future Session (Maintenance / Enhancements)
To onboard rapidly with minimal cold-start code discovery:
1. Read [`PROJECT_MEMORY.md`](./PROJECT_MEMORY.md) first for current status, recent history, exact commands, and file map.
2. Read [`ARCHITECTURE.md`](./ARCHITECTURE.md) for boundaries, invariants, and extension seams.
3. Consult [`REQUIREMENTS.md`](./REQUIREMENTS.md) as needed, and inspect source code selectively to confirm exact implementation details.
4. Before finishing your session, update [`PROJECT_MEMORY.md`](./PROJECT_MEMORY.md) (and [`ARCHITECTURE.md`](./ARCHITECTURE.md) if structure changed).

## Autonomous Execution Contract

When instructed to build/execute this project:
1. **Drive Continuously:** Execute all milestones in `MILESTONES.md` from start
   to finish **without pausing to ask for user approval between milestones**.
   Only stop early for an unresolvable external blocker (e.g., missing required
   credentials or external service outage).
2. **Environment Strategy:** Follow `ORCHESTRATION.md` §1 — if a cloud or
   isolated sandbox environment is available and better suited for tooling and
   testing, build and fully verify there first before syncing the clean result
   to the user's local machine; otherwise work cleanly on the user's machine.
3. **Self-Manage Tooling & Models:** Choose and configure appropriate tooling
   autonomously. When multi-model routing or subagents are available, match
   model tiers to task complexity for best value while enforcing every
   verification guardrail in `ORCHESTRATION.md`.
4. **Protect Context Fidelity:** Follow `ORCHESTRATION.md` §5 — on medium/large
   builds with subagents, run as a thin coordinator delegating milestones to
   fresh-context workers; on single-agent runs, re-anchor from `blueprint/` on
   disk at every milestone (and after any compaction) rather than relying on
   stale conversation memory.
5. **Verify Everything:** Do not declare done until every acceptance criterion,
   edge case, build/lint/typecheck gate, test suite, and fresh-eyes self-review
   in `ORCHESTRATION.md` passes cleanly.
6. **Keep Memory Alive:** Update `PROJECT_MEMORY.md` (including its Resume
   Pointer) at every milestone and finalize it before reporting completion.

## Definition of Done
- [ ] All milestones in `MILESTONES.md` completed and verified.
- [ ] Every acceptance criterion and edge case in `REQUIREMENTS.md` implemented and covered by passing automated tests.
- [ ] Clean build, strict typecheck, lint, and real runtime smoke test pass with zero errors.
- [ ] Independent / fresh-eyes self-review completed and all discovered issues resolved.
- [ ] `PROJECT_MEMORY.md` updated with final architecture map, commands, decisions, and history.
```

---

## File 2: `REQUIREMENTS.md`

```markdown
# <Project Name> — Requirements & Edge-Case Specification

## 1. Product Vision & Goals
- **Problem / Purpose:** <Why this tool or game exists>
- **Target User / Player:** <Who it is for and how they interact with it>
- **Core Experience:** <End-to-end happy path or core gameplay loop>
- **Success Criteria:** <Concrete definition of a great v1>

## 2. Explicit Requirements
*(Captured directly from the user's prompt and any clarifications)*
- **REQ-01:** <Specific, testable requirement>
- **REQ-02:** <Specific, testable requirement>

## 3. Implicit & Hidden Requirements
*(Inferred to ensure completeness, polish, and zero surprise gaps)*
- **HID-01 (Error & Empty States):** <Behavior on first run, missing data, invalid input, failures>
- **HID-02 (State & Persistence):** <Saving, loading, atomic writes, resets, migration/versioning>
- **HID-03 (UX, Visual Craft & Ergonomics):** <Minimal, uncluttered, easy-on-the-eyes UI/visual direction, intuitive control placement, responsive layout, immediate interactive feedback, keyboard/accessibility support, pause/blur handling, audio/mute>
- **HID-04 (Performance, Security & Portability):** <Timing determinism, resource cleanup, safe input handling, cross-platform behavior>

## 4. Edge-Case & Failure-Mode Matrix

| ID | Scenario / Edge Case | Required Behavior | Verification Method |
| :--- | :--- | :--- | :--- |
| EC-01 | <e.g., Empty input / zero items / boundary value> | <Exact expected behavior> | <Unit / Integration / E2E test> |
| EC-02 | <e.g., Rapid repeated input / conflicting actions> | <Exact expected behavior> | <Test type> |
| EC-03 | <e.g., Corrupted save/config or interrupted action> | <Exact expected behavior> | <Test type> |

## 5. Documented Assumptions
*(Defaults chosen on the user's behalf so implementation requires no guesswork)*
- **ASM-01:** <Assumption + brief rationale>
- **ASM-02:** <Assumption + brief rationale>

## 6. Non-Goals (Out of Scope for v1)
- <Explicitly excluded feature so the implementing agent avoids scope creep>

## 7. Acceptance Criteria Checklist
Every criterion below must be verified before completion:
- [ ] **AC-01:** <Concrete, observable, verifiable criterion>
- [ ] **AC-02:** <Concrete, observable, verifiable criterion>
```

---

## File 3: `ARCHITECTURE.md`

````markdown
# <Project Name> — Technical Architecture & Maintainability Guide

## 1. Architectural Philosophy
- **Right-Sized:** Built strictly to satisfy `REQUIREMENTS.md` with clean,
  minimal abstractions—no speculative frameworks or enterprise over-engineering.
- **AI-Agent Maintainable:** Strong static typing/schemas, explicit module
  boundaries, deterministic pure core logic separated from IO/rendering, and
  clear extension seams so future AI sessions can safely modify and enhance the
  codebase.

## 2. Tech Stack & Tooling Choices

| Concern | Choice | Rationale |
| :--- | :--- | :--- |
| Language & Runtime | <e.g., TypeScript (strict) / Python 3.11+> | <Why it fits + why it helps future AI agents> |
| Build / Packaging | <Tool> | <Why> |
| UI / Rendering / CLI | <Tool or native API> | <Why> |
| Persistence / Data | <Format or storage> | <Why> |
| Testing & Static Checks | <Test runner, linter, typechecker, E2E tool> | <Why> |

*(Note: The implementing agent may adapt specific tool versions or swap an
equivalent dev tool if required by the runtime environment, logging the change
in `PROJECT_MEMORY.md`.)*

## 3. Planned Directory & Module Map

```text
<project-root>/
├── blueprint/             # Living specification, orchestration & project memory
├── src/
│   ├── core/              # Pure deterministic domain / simulation logic (zero IO/DOM imports)
│   ├── <adapters/ui/...>  # Thin IO, rendering, audio, input, or CLI boundary layer
│   └── main.<ext>         # Application entry point & wiring
└── tests/
    ├── unit/              # Pure core logic & edge-case tests
    └── integration/       # End-to-end / runtime smoke tests
```

| Module / Path | Responsibility | Allowed Dependencies |
| :--- | :--- | :--- |
| `<path>` | <Single crisp responsibility> | <What it may import> |

## 4. Core Data Models, State & Interfaces
- **Primary Entities / Schemas:** <Concise type/struct definitions or contracts>
- **State Machine / Lifecycle:** <Explicit states and legal transitions>
- **Persistence / Config Format:** <Schema, versioning, atomic write strategy>

## 5. System Invariants (Must Never Be Violated)
1. <e.g., `src/core/` never imports rendering, DOM, filesystem, or network APIs>
2. <Domain-specific invariant>
3. <Domain-specific invariant>

## 6. Extension Seams (For Future Upgrades & Enhancements)
- **Adding <common future extension A>:** <Exact file/registry/interface to touch>
- **Adding <common future extension B>:** <Exact file/registry/interface to touch>

## 7. Complexity Guardrails (Do Not Over-Engineer)
- <Explicit things NOT to introduce in v1, e.g., no custom ECS engine, no external DB server, no plugin loader>

## 8. UI, Visual Craft & UX Direction *(Omit if pure headless library/API)*
- **Visual Style & Palette:** <Calm, cohesive, easy-on-the-eyes palette with accessible contrast, clean typography, and centralized design tokens>
- **Layout & Minimalism:** <Simple uncluttered primary layout, intuitive placement of primary vs. secondary/destructive actions, progressive disclosure where appropriate, clean responsive behavior>
- **Interactions & Performance:** <Crisp hover/focus/active/loading/empty/error feedback, keyboard navigation, GPU-friendly transitions (`transform`/`opacity`), zero layout shift, smooth 60fps+ feel>
- **Game Visual Clarity *(games only)*:** <Figure-ground separation between entities and background, minimal unobtrusive HUD, fluid state transitions>
````

---

## File 4: `ORCHESTRATION.md`

```markdown
# <Project Name> — Autonomous Self-Orchestration Playbook

This playbook governs *how* any AI agent executes the implementation of
**<Project Name>** end-to-end with high reliability, optimal token value, and
zero unnecessary interruptions.

---

## 1. Execution Environment Strategy (Cloud-First, Local Fallback)

At the start of Milestone 0, inspect the available environment:

1. **Cloud / Isolated Sandbox Preferred (When Available):**
   - If you have access to a cloud workspace, container, or isolated sandbox
     where installing toolchains, running headless browsers/runtimes, and
     testing is cleaner or more reliable than the user's local machine:
     1. Build, install dependencies, run all automated checks, and complete all
        milestones in the cloud/sandbox environment first.
     2. Only after **all milestones and final verification pass**, write/sync
        the clean verified source files and updated `blueprint/` docs to the
        user's local machine (excluding ephemeral caches/build output like
        `node_modules/`, `.venv/`, `dist/`, `__pycache__/` unless needed).
     3. If the local machine has the required runtime, run a final quick sanity
        check locally; otherwise clearly note the exact local run command.
2. **Local Machine Fallback:**
   - If no cloud/sandbox environment is available (or local OS/hardware access
     is required), develop and verify directly on the user's machine using
     strictly project-local dependency isolation (e.g., `.venv`, local
     `node_modules`).

---

## 2. Autonomous Tooling Selection & Self-Setup

- Select and configure the exact build, lint, typecheck, and test tooling
  needed for `<Project Name>` during Milestone 0 (starting from the choices in
  `ARCHITECTURE.md`).
- Prefer lightweight, fast, zero-flakiness tools with clear CLI exit codes.
- If a planned tool is unavailable or fails in the environment, autonomously
  choose the best working alternative, verify it works, and record the decision
  in `PROJECT_MEMORY.md`.

---

## 3. Multi-Model Value Routing (Best Output Per Token)

If your runtime supports subagents or switching models, route work by task
complexity to maximize quality-per-cost. If only a single model is available,
use it for all steps while keeping every guardrail below unchanged.

| Tier | Model Role | Use For in This Project |
| :--- | :--- | :--- |
| **Tier 1 (High Reasoning / Frontier)** | Architect, Auditor, Escalation Lead | Complex state/algorithm design, tricky multi-file debugging, edge-case & security audit, final holistic review, resolving any task that failed twice on a lower tier. |
| **Tier 2 (Balanced / Workhorse)** | Core Engineer & Test Author | Implementing core modules (`<list key modules>`), wiring UI/IO adapters, writing comprehensive unit/integration/edge-case tests, reviewing Tier 3 output. |
| **Tier 3 (Fast / Economy)** | Scaffolder & Mechanical Editor | Initial boilerplate/config files, repetitive data/content entries, formatting/lint fixes, routine doc updates with explicit specs. |

### Routing Discipline
- **Scope cleanly:** When delegating to a subagent or lower-tier model, pass
  exact target files, interfaces from `ARCHITECTURE.md`, and the exact command
  that must pass.
- **No blind trust:** Every output from Tier 3 (and Tier 2) MUST pass
  automated deterministic checks before acceptance.
- **Fast escalation:** If a lower tier fails a verification gate twice on the
  same issue, escalate immediately to the next tier up—do not burn tokens
  looping.

---

## 4. Divide-and-Conquer Parallel Execution (Conditional)

- **Suitability for `<Project Name>`:** <State either "Recommended for M2/M3/M4 waves below" OR "Sequential execution recommended — project is compact enough that multi-agent overhead isn't warranted">
- **Candidate Parallel Waves (only if subagents are supported and interfaces are frozen):**
  - <Wave 1: e.g., Worker A owns `src/ui/*`, Worker B owns `src/storage/*`, Worker C owns `tests/unit/*` — zero overlapping files; Lead owns `src/main.*` wiring>
  - <Wave 2: e.g., Read-only parallel M4 review — Reviewer A audits `REQUIREMENTS.md` edge cases while Reviewer B audits architecture/invariants>
- **Guardrails Against Conflicts & Token Waste:**
  1. Freeze shared types/interfaces before fanning out; never parallelize M0
     bootstrap or shared entry-point edits.
  2. Enforce strictly disjoint file ownership per worker and cap fan-out at
     2–4 workers with lean, scoped briefs.
  3. After every parallel wave, the lead agent integrates wiring and runs full
     automated verification before moving on.
  4. If subagents are unavailable, run all tasks sequentially with the same
     verification gates.

---

## 5. Context Hygiene & Anti-Drift Rules

Prevent context exhaustion and compaction drift across long runs:

1. **Thin Coordinator + Fresh-Context Workers (When Subagents Available):**
   - For medium/large builds, keep the main agent lightweight—delegate each
     milestone (or parallel slice) to a fresh subagent that reads only
     `PROJECT_MEMORY.md`, its scoped `REQUIREMENTS.md`/`ARCHITECTURE.md`
     sections, and its target files, updates `PROJECT_MEMORY.md`, and returns a
     concise 5–10 line status receipt.
2. **Disk-as-Truth Re-Anchoring (Every Milestone & Post-Compaction):**
   - Never rely solely on earlier chat memory. At every milestone boundary—and
     immediately after any context compaction—re-read `PROJECT_MEMORY.md` and
     the active milestone's exact `REQ-*`/`EC-*` items from disk.
   - Keep command output terse (targeted test runs and concise failure
     summaries instead of raw multi-thousand-line logs).
3. **Lossless Relay Escape Hatch (Single-Thread Saturation Only):**
   - If running without subagents on a very large build and context nears
     saturation, finish and verify the current milestone cleanly, update the
     `Resume Pointer` in `PROJECT_MEMORY.md`, and hand off to a fresh session
     using the one-line resume prompt rather than continuing in degraded
     context.
4. **Fresh-Context Final Audit:**
   - Run the final review pass in a brand-new context (when subagents exist)
     with zero implementation history bias.

---

## 6. Mandatory Verification Guardrails

Every change and every milestone must pass these verification layers:

### A. Deterministic Automated Gates
Run after every milestone (and after any core edit):
- **Typecheck / Compile:** `<project-specific command or tool category>`
- **Lint / Format Check:** `<project-specific command or tool category>`
- **Unit & Edge-Case Tests:** Every `EC-*` item in `REQUIREMENTS.md` must have
  at least one automated test verifying it.
- **Integration / Runtime Smoke Test:** Actually launch/run the built artifact
  and verify real execution with zero runtime/console errors
  (`<project-specific smoke check, e.g., CLI invocations or headless browser render/playthrough>`).

### B. Self-Review & Bug-Hunt Pass (Before Final Completion)
Before finishing the final milestone, perform an independent review pass (Tier
1 or fresh reviewer subagent if available):
1. Check every `REQ-*`, `HID-*`, `EC-*`, and `AC-*` in `REQUIREMENTS.md` one by
   one—confirm both implementation and test coverage.
2. Verify all invariants in `ARCHITECTURE.md` hold (e.g., pure core isolation,
   no dead code, no leftover debug logs, clean error handling).
3. Exercise the actual software/game end-to-end like a real user trying to break
   it (invalid inputs, rapid actions, restarts, resize/interrupts) and, when a
   UI or game viewport exists, verify visual polish, comfortable contrast,
   clean layout alignment, responsive performance, and intuitive control flow.
4. Fix every bug found, re-run the full verification suite, and confirm a clean
   green run.

---

## 7. Living Memory Protocol (Future-Session Continuity)

At the end of every milestone—and before concluding the final run—update
`blueprint/PROJECT_MEMORY.md` so that any future AI agent opening this project
in a brand-new session immediately understands:
- What exists and where each responsibility lives (file map)
- Exact build, run, lint, typecheck, and test commands
- All key technical decisions and any deviations from initial plans
- Latest changes, current verification status, and any known limitations

If implementation necessitated a structural change, update `ARCHITECTURE.md` to
stay truthful to the codebase. Never leave stale docs behind.
```

---

## File 5: `MILESTONES.md`

```markdown
# <Project Name> — Continuous Implementation Milestones

> **NON-BLOCKING EXECUTION RULE:** Execute milestones sequentially from M0 to
> the final milestone **without stopping to ask the user for approval between
> milestones**. At each milestone boundary: pass every gate, update
> `PROJECT_MEMORY.md` (including its Resume Pointer), and immediately begin the
> next milestone (using a fresh-context worker subagent per milestone on
> medium/large builds when supported per `ORCHESTRATION.md` §5).
>
> **CONTEXT-BUDGETED SIZING:** *(Authoring rule — remove this note in generated
> blueprints)* Split large milestones into focused sub-milestones (e.g., `M1a`,
> `M1b`, `M2a`, `M2b`) so every milestone fits comfortably inside one fresh
> context window, and list exact `In-Scope IDs & Files` for each milestone.

---

## Milestone 0: Environment Assessment, Project Bootstrap & Tooling
- **Objective:** Inspect environment (select cloud/sandbox vs. local per
  `ORCHESTRATION.md` §1), scaffold directory layout from `ARCHITECTURE.md`, and
  configure build, lint, typecheck, and test tooling.
- **Recommended Model Tier:** Tier 3 (scaffolding) + Tier 2 (tooling/config verification)
- **Deliverables:**
  - <Exact starter files, package/project manifest, test harness>
- **Verification Gate (must pass before M1):**
  - Clean empty build, typecheck, lint, and sample test pass with exit code 0.
  - `PROJECT_MEMORY.md` updated with exact commands and environment choice.

## Milestone 1: Core Domain / Simulation Engine
- **Objective:** Implement the pure, deterministic core logic and state models
  with zero UI/IO coupling.
- **In-Scope IDs & Files:** `<REQ-01..REQ-XX, EC-01..EC-XX; src/core/*, tests/unit/*>`
- **Recommended Model Tier:** Tier 2 (implementation & unit tests), Tier 1 (if tricky algorithm/state machine)
- **Deliverables:**
  - <Specific core modules and invariants>
  - Unit tests covering core behavior and invariants.
- **Verification Gate (must pass before M2):**
  - Typecheck, lint, and all core unit tests pass.
  - `PROJECT_MEMORY.md` updated.

## Milestone 2: User Interface / Boundary Adapters & Full Feature Wiring
- **Objective:** Connect core logic to the user-facing layer (CLI / Web UI /
  Canvas / Audio / Storage) so the full happy path works end-to-end.
- **Recommended Model Tier:** Tier 2 (integration & adapters), Tier 3 (repetitive UI/data wiring under Tier 2 review)
- **Parallelization:** <None (sequential) OR list disjoint worker slices from `ORCHESTRATION.md` §4 once M1 contracts are frozen>
- **Deliverables:**
  - <Specific UI, rendering, input, storage, or CLI modules>
  - Integration tests covering primary user flows.
- **Verification Gate (must pass before M3):**
  - Full build, typecheck, lint, unit + integration tests, and real runtime launch pass.
  - `PROJECT_MEMORY.md` updated.

## Milestone 3: Edge Cases, Hidden Requirements & Visual/UX Polish
- **Objective:** Implement and test every `HID-*` and `EC-*` item from
  `REQUIREMENTS.md` (error handling, empty/boundary states, persistence safety,
  minimal/intuitive UI polish, visual readability, responsive performance,
  controls/game feel, accessibility).
- **Recommended Model Tier:** Tier 2 (implementation & edge-case tests) + Tier 1 (edge-case audit)
- **Deliverables:**
  - Complete coverage of every edge case in `REQUIREMENTS.md`.
  - Dedicated automated test cases mapped to `EC-01`..`EC-N`.
- **Verification Gate (must pass before M4):**
  - All unit, edge-case, and integration tests pass with zero warnings/errors.
  - `PROJECT_MEMORY.md` updated.

## Milestone 4: Fresh-Eyes Audit, Final Verification & Delivery
- **Objective:** Run holistic independent self-review, end-to-end smoke testing,
  cloud-to-local sync (if built in cloud/sandbox), and finalize documentation.
- **Recommended Model Tier:** Tier 1 (holistic review & bug hunt)
- **Deliverables:**
  - 100% of `AC-*` acceptance criteria verified.
  - Clean repository delivered to target workspace (no stray temp/debug files).
  - Finalized `PROJECT_MEMORY.md`, updated `ARCHITECTURE.md` (if anything shifted),
    a concise user-facing `README.md` for running/using `<Project Name>`, and a
    concise root `AGENTS.md` pointer (or appended section if one already exists)
    directing future AI sessions to read `blueprint/PROJECT_MEMORY.md` and
    `blueprint/ARCHITECTURE.md` first and update `blueprint/PROJECT_MEMORY.md`
    before finishing.
- **Final Verification Gate:**
  - Clean build + typecheck + lint + full test suite + real runtime smoke test all green.
  - `START_HERE.md` status updated to "Implemented / Maintenance".
```

---

## File 6: `PROJECT_MEMORY.md`

```markdown
# <Project Name> — Living Project Memory

> **READ THIS FIRST IN FUTURE SESSIONS.** This file gives any returning or new
> AI agent an accurate, up-to-date map of the project, its history, decisions,
> and commands—minimizing cold-start code discovery (still verify exact details
> in source code when making edits).
>
> **MAINTENANCE RULE:** Every agent working on this repository MUST update this
> file at each milestone and at the end of every session.

---

## 1. Current Status & Resume Pointer
- **State:** Blueprint Generated (Not Yet Implemented)
- **Execution Environment Used:** Not yet started
- **Last Verified Build / Test Run:** None yet
- **Next Milestone:** M0 (Environment Assessment, Project Bootstrap & Tooling)
- **Next Target Files:** `<initial scaffold files from M0>`
- **Resume Prompt (for fresh session / worker):** `Read blueprint/START_HERE.md and blueprint/PROJECT_MEMORY.md, then execute from the Next Milestone without pausing between milestones.`
- **Known Limitations / Follow-Up Ideas:** None yet

## 2. Run, Build & Test Cheatsheet
*(Populate with exact working commands during Milestone 0 and keep current)*

| Action | Command |
| :--- | :--- |
| Install dependencies | `<to be confirmed in M0>` |
| Run / Dev mode | `<to be confirmed in M0>` |
| Production build | `<to be confirmed in M0>` |
| Typecheck | `<to be confirmed in M0>` |
| Lint | `<to be confirmed in M0>` |
| Full test suite | `<to be confirmed in M0>` |

## 3. Fast-Onboarding File Map
*(Update whenever files/modules are created, renamed, or removed)*

| Path | Responsibility |
| :--- | :--- |
| `blueprint/START_HERE.md` | Agent entry point & execution/maintenance contract |
| `blueprint/REQUIREMENTS.md` | Full specification, edge cases, assumptions & acceptance criteria |
| `blueprint/ARCHITECTURE.md` | System design, module boundaries, invariants & extension seams |
| `blueprint/ORCHESTRATION.md` | Environment, model routing, verification & review rules |
| `blueprint/MILESTONES.md` | Continuous implementation plan & milestone gates |
| `blueprint/PROJECT_MEMORY.md` | This living memory & changelog |

## 4. Architectural Decision Log (ADR-Lite)

| Date | ID | Decision | Rationale / Tradeoff |
| :--- | :--- | :--- | :--- |
| <YYYY-MM-DD> | ADR-001 | <Initial stack / architecture choice> | <Concise why> |
| <YYYY-MM-DD> | ADR-002 | <Key product/technical assumption> | <Concise why> |

## 5. Change History (Reverse Chronological)

### <YYYY-MM-DD> — Blueprint Created
- Generated initial self-contained `blueprint/` specification and orchestration package via the `cheshire` skill.
- Captured requirements, edge cases, architecture, non-blocking milestones, and verification guardrails.
```
