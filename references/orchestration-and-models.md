# Orchestration, Multi-Model Routing & Verification Guardrails

This guide defines the autonomous execution rules written into every generated
`blueprint/ORCHESTRATION.md`, `blueprint/MILESTONES.md`, and
`blueprint/PROJECT_MEMORY.md`.

---

## 1. Environment Strategy: Cloud/Sandbox First, Local Fallback

The implementing agent must evaluate its runtime environment at the start of
execution (Milestone 0):

1. **Check for Cloud / Isolated Build Environment:**
   - Determine whether a cloud workspace, remote container, ephemeral sandbox,
     or isolated build/test environment is available where the agent has better
     access to runtimes, package managers, browsers, or clean test isolation.
   - **If available and advantageous:** Build, install tooling, run the full
     verification suite, and complete all milestones in the cloud/sandbox
     environment first. Only after the complete project passes every
     verification gate should the agent sync/write the clean, verified codebase
     and updated `blueprint/` folder to the user's local machine (excluding
     build artifacts/caches like `node_modules/`, `.venv/`, `dist/`, `__pycache__/`
     unless required), and run a quick local sanity check if local tooling is
     present.
2. **Local Fallback:**
   - **If no cloud/sandbox environment is available** (or if the project
     requires direct local hardware/OS access): Work directly in the user's
     local workspace, keeping dependencies cleanly isolated inside project-local
     environments (e.g., `.venv`, local `node_modules`, Cargo target dir) so
     the user's machine stays tidy.

---

## 2. Continuous, Non-Blocking Milestones

Milestones exist for **structured engineering, clean verification checkpoints,
and incremental memory updates**—NOT as user approval gates.

- **Rule:** Once execution begins, the agent drives continuously from Milestone
  0 through the final delivery milestone **without stopping to ask the user for
  permission between milestones**.
- **At each milestone boundary:**
  1. Run every automated verification command defined for that milestone.
  2. Fix any failures before advancing (never carry broken builds or failing
     tests forward).
  3. Perform a quick self-review against `REQUIREMENTS.md` and `ARCHITECTURE.md`.
  4. Update `blueprint/PROJECT_MEMORY.md` with completed work, changed files,
     and any architectural decisions made.
  5. Immediately start the next milestone.
- **Only stop early** if blocked by a genuine external blocker that cannot be
  resolved autonomously (e.g., missing required secret/API key, unavailable
  external service, hardware requirement, or unresolvable ambiguity that
  threatens data safety).

---

## 3. Value-Optimized Multi-Model Orchestration

When the executing agent supports subagents or multi-model switching, route
tasks across three capability/cost tiers to maximize **output quality per
token/dollar** while never compromising correctness:

| Tier | Profile | Ideal Tasks |
| :--- | :--- | :--- |
| **Tier 1 — High Reasoning / Frontier** | Highest intelligence, highest cost | Complex architecture adjustments, subtle/multi-file bug root-cause analysis, concurrency/state-machine design, security & edge-case audits, final holistic code review, resolving repeated failures from lower tiers. |
| **Tier 2 — Balanced / Workhorse** | Strong coding accuracy, moderate cost | Core feature implementation, non-trivial business/game logic, writing meaningful unit & integration tests, refactoring modules, code-reviewing Tier 3 output. |
| **Tier 3 — Fast / Economy** | Lowest cost, fastest throughput | Project scaffolding, boilerplate generation, repetitive CRUD/data entries, config/lint setup, documentation formatting, straightforward mechanical edits with clear specs. |

### Routing & Escalation Rules
1. **Default to the lowest tier that can reliably execute the task** given a
   clear, self-contained specification.
2. **Never use Tier 3 without a deterministic guardrail** (compiler, typecheck,
   linter, schema validator, or automated test) + a Tier 2/1 review pass when
   touching core logic.
3. **Automatic Escalation:** If a lower-tier model fails a verification gate
   twice on the same problem, immediately escalate that task to the next tier
   up rather than burning tokens in retry loops.
4. **Single-Model Graceful Fallback:** If the executing agent environment only
   exposes a single model, ignore tier switching and execute all steps with the
   available model while keeping **every verification guardrail and self-review
   gate strictly intact**.

---

## 4. Conditional Divide-and-Conquer (Parallel Subagents)

Parallelizing work across multiple subagents can significantly cut wall-clock
build time and keep each worker's context focused—**but only when the project's
size and architecture justify the coordination overhead.** Blindly parallelizing
small or tightly coupled work wastes tokens on duplicated context and creates
merge conflicts.

### When to Use vs. Skip
- **Skip parallelism (execute sequentially) when:**
  - The project is small (roughly fewer than 6–8 source files) where one agent
    can implement cleanly in a single pass.
  - Running Milestone 0 bootstrap, shared dependency setup, or designing shared
    types/contracts.
  - Modules are tightly coupled or frequently modify the same files.
- **Use divide-and-conquer when** the runtime supports parallel subagents
  **and** shared interfaces are frozen with strictly disjoint file ownership.

### Best-Fit Use Cases
1. **Independent Modules After Contract Freeze:** Once the lead agent locks
   core types/interfaces, fan out decoupled layers in parallel (e.g., UI or
   renderer, storage/persistence adapter, CLI/input layer, audio engine).
2. **Parallel Feature or Content Slices:** Independent CLI subcommands,
   importers/exporters, or game content modules (levels, enemies, item/ability
   tables, procedural assets) conforming to a single shared schema.
3. **Decoupled Test Authoring:** Writing edge-case unit tests against frozen
   core interfaces in parallel with independent adapter modules.
4. **Zero-Conflict Parallel Review (Final Milestone):** Read-only verification
   passes running simultaneously (e.g., one reviewer auditing `REQUIREMENTS.md`
   traceability & edge cases while another reviews architecture, invariants,
   and security).

### Anti-Conflict & Token-Efficiency Rules
1. **Contract-First Gate:** The lead agent defines and verifies shared types,
   schemas, and module interfaces *before* spawning any worker wave.
2. **Strict Disjoint File Ownership:** Assign every worker an explicit list of
   files it may create/edit. Two active workers must never edit the same file,
   and shared entry points/manifests stay owned by the lead agent.
3. **Bounded Fan-Out & Lean Briefs:** Keep waves modest (typically 2–4 workers)
   and pass each worker only its target files, exact interface contract, and
   verification command—avoid re-sending unrelated repo context.
4. **Lead-Owned Integration:** After each parallel wave completes, the lead
   agent wires integration points and runs the full deterministic verification
   suite before advancing.
5. **Graceful Single-Agent Fallback:** If subagents are unavailable (or not
   worth the overhead for a given project), execute sequentially with identical
   verification gates.

---

## 5. Context Hygiene & Anti-Drift Protocol (Large-Project Protection)

Long single-session builds can fill an agent's context window and trigger lossy
compaction/summarization, which degrades accuracy and increases hallucinations.
Every generated blueprint must protect context fidelity using five mechanisms:

1. **Thin Coordinator + Fresh-Context Workers (Preferred for Medium/Large Projects):**
   - When the agent runtime supports subagents, the main agent stays a
     **lightweight coordinator** that does not load raw source trees or verbose
     build/test logs into its own context.
   - Each milestone (or parallel workstream) is delegated to a **fresh-context
     worker subagent** that reads only `PROJECT_MEMORY.md`, the relevant
     `ARCHITECTURE.md` / `REQUIREMENTS.md` slice, and its owned files.
   - After passing the milestone verification gate and updating
     `PROJECT_MEMORY.md` on disk, the worker returns only a **compact status
     receipt** (5–10 lines: status, files touched, verification command result,
     and any ADR/notes) to the coordinator.
2. **Context-Budgeted Milestone Sizing:**
   - Scale `MILESTONES.md` to project complexity—splitting large phases into
     focused sub-milestones (e.g., `M1a`, `M1b`, `M2a`, `M2b`) so **every
     milestone fits comfortably inside one fresh context window**.
   - Explicitly list each milestone's `In-Scope IDs & Files` so workers load
     only what they need.
3. **Disk-as-Truth Re-Anchoring & Log Discipline (Single-Agent Protection):**
   - Treat `blueprint/` files on disk—never conversation memory—as the source
     of truth.
   - At every milestone boundary (and immediately after any context compaction),
     re-read `blueprint/PROJECT_MEMORY.md` and the next milestone's exact
     `REQ-*`/`EC-*` requirements from disk before editing code.
   - Keep command output concise (run targeted tests, filter/tail failure
     output rather than dumping thousands of log lines into context).
4. **Lossless Relay Checkpoint (Massive Single-Thread Escape Hatch):**
   - Keep the structured **Resume Pointer** block in `PROJECT_MEMORY.md`
     updated at every milestone (`Next Milestone`, `Next Target Files`, `Last
     Verified Baseline`, and `Resume Prompt`).
   - If a single-threaded agent without subagents approaches heavy context
     saturation on a very large project, cleanly finish and verify the current
     milestone, flush state to `PROJECT_MEMORY.md`, and hand off to a fresh
     session (automatically if the platform supports spawning a fresh session,
     or cleanly presenting the one-line resume prompt) rather than pushing into
     degraded, hallucinated edits.
5. **Fresh-Context Final Auditor:**
   - Whenever subagents are supported, always execute the final review and
     bug-hunt pass in a **brand-new context** with zero accumulated
     implementation history so it verifies the code on disk objectively against
     `REQUIREMENTS.md`.

---

## 6. Mandatory Verification Guardrails

Cost optimization is only safe when paired with strict, non-negotiable
verification. Every generated blueprint must enforce three layers of guardrails:

### Layer 1: Automated Deterministic Checks (After Every Meaningful Change)
- **Build / Compile / Bundle:** Clean build with zero errors.
- **Static Analysis:** Strict type checking and linting with zero unresolved
  errors.
- **Automated Tests:**
  - Unit tests covering core logic, invariants, and state transitions.
  - Explicit edge-case tests mapped 1-to-1 to the Edge Cases section in
    `REQUIREMENTS.md`.
  - Integration / end-to-end tests verifying real user flows (and for games:
    headless simulation playthrough tests + runtime launch/render smoke test
    verifying zero console/runtime errors).

### Layer 2: Autonomous Tooling Selection
- The agent chooses and configures its own build, lint, typecheck, and test
  tooling cleanly during Milestone 0 (respecting any constraints in
  `ARCHITECTURE.md`).
- If a chosen tool is missing or broken in the environment, the agent adapts
  autonomously, picks the best working alternative, and logs the adjustment in
  `blueprint/PROJECT_MEMORY.md`.

### Layer 3: Self-Review & Fresh-Eyes Audit (Before Final Completion)
Before declaring the project done, run a dedicated **Verification & Review Pass**
(using Tier 1 if multi-model routing is available):
1. **Requirements Traceability Check:** Walk through every single acceptance
   criterion and edge case in `REQUIREMENTS.md` and verify both implementation
   and test coverage.
2. **Architecture & Maintainability Check:** Confirm no over-engineering crept
   in, module boundaries match `ARCHITECTURE.md`, no dead code or debug junk
   remains, and extension seams are clean.
3. **Real Execution & Visual/UX Verification:** Actually run the built tool or
   game as a user would (CLI commands, dev/prod build, headless browser smoke
   test for web/games) and inspect outputs/logs—never assume passing unit tests
   alone means the app launches cleanly. When the project has a visual UI or
   game viewport, also verify layout clarity, intuitive control placement,
   readable contrast, smooth responsiveness, and zero clipping/overlap.
4. **Cross-Model / Independent Critique:** Whenever subagents are available,
   have a fresh reviewer agent (without implementation bias) audit the diff
   against `REQUIREMENTS.md` and hunt for missed edge cases or subtle bugs.

---

## 7. Living Project Memory (Future-Session Continuity)

`blueprint/PROJECT_MEMORY.md` is the canonical onboarding document for future
AI agent sessions. It eliminates redundant full-repo discovery while remaining
honest about verifying details in code when needed.

### Required Sections & Maintenance Rules
The executing agent (and any future agent modifying the codebase) MUST update
`blueprint/PROJECT_MEMORY.md` at every milestone and at the end of every work
session:

1. **Current Project Status:** Implemented vs. remaining scope, known
   limitations, and current verification state (last passing test/build command
   and result).
2. **Fast-Onboarding Map:** Concise table mapping key files/directories to
   their responsibilities and entry points.
3. **Run, Build & Test Cheatsheet:** Exact copy-pasteable commands to install,
   run, build, lint, typecheck, and test.
4. **Architectural Decision Log (ADR-Lite):** Short dated entries recording
   *what* was decided, *why*, and any tradeoffs (including any deviations from
   initial `ARCHITECTURE.md`—and update `ARCHITECTURE.md` if structure changed).
5. **Change History (Reverse Chronological):** Brief, high-signal summary of
   each milestone or session's changes and touched files.

Future agents opening the repo are instructed in `START_HERE.md` to read
`PROJECT_MEMORY.md` and `ARCHITECTURE.md` **first** to build an accurate mental
model quickly, then inspect source files selectively as needed.

### Auto-Discovery Pointer (Added During Build Delivery)
To ensure future AI sessions discover `blueprint/PROJECT_MEMORY.md`
automatically without the user having to remind them, the implementing agent
creates (or appends to) a concise 5-line `AGENTS.md` at the repository root
during the final delivery milestone pointing directly to
`blueprint/PROJECT_MEMORY.md` and `blueprint/ARCHITECTURE.md` (with the rule to
update `PROJECT_MEMORY.md` before finishing). Blueprint-only generation keeps
all output strictly inside the single `blueprint/` folder.
