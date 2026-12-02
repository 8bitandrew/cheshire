# Architecture & AI-Maintainability Standards

This guide governs technical decisions, stack selection, and system design when
generating `blueprint/ARCHITECTURE.md` and `blueprint/REQUIREMENTS.md`.

---

## 1. Core Engineering Philosophy

Every design choice made on the user's behalf must balance three goals:

1. **Right-Sized Simplicity (Anti-Over-Engineering):**
   - Match complexity strictly to the actual requirements.
   - Do **not** introduce microservices, event buses, DI containers, ORMs,
     plugin registries, or abstract factory hierarchies unless the requirements
     genuinely demand them.
   - Prefer standard, boring, battle-tested technologies with strong ecosystems
     and clear error messages over niche or experimental stacks.
2. **AI-Agent Maintainability (First-Class Requirement):**
   - Future work on this repository will likely be performed by AI agents in
     fresh sessions. Design the codebase so an agent can reason about it
     accurately with minimal context loading.
   - Favor **explicit, predictable structure** over magic conventions or hidden
     metaprogramming.
   - Favor **strong static typing / schemas** (e.g., TypeScript strict mode,
     Python type hints + Pydantic/dataclasses, Rust, Go) because compiler and
     type-checker diagnostics act as instant automated guardrails for AI agents.
   - Keep files cohesive and reasonably sized (aim for single clear
     responsibility per module; avoid 2,000-line monoliths *and* avoid
     over-fragmented 10-line wrapper files).
3. **Clean Upgradability & Enhancability:**
   - Build clean **extension seams** where future features naturally attach
     (e.g., data-driven config/registries for levels, entities, commands, or
     rules; clean interfaces between storage, core logic, and UI/rendering).
   - Avoid premature generalization—design seams for *likely* evolution, not
     hypothetical infinite flexibility.

---

## 2. Structural Patterns That Maximize Correctness & Testability

### Separate Pure Core Logic from Side Effects & UI
This is the single highest-leverage architectural rule for both tools and games:

- **Software Tools:** Put business rules, parsing, validation, transformations,
  and state transitions in pure, deterministic core modules. Keep filesystem,
  network, database, CLI arg parsing, and UI rendering in thin boundary
  adapters.
- **Games:** Separate the **simulation/engine state** (entities, rules,
  collision, scoring, state machine, deterministic RNG, fixed-step `tick(dt,
  input)`) from the **renderer, audio, and input capture** layers.
  - Why: An AI agent can run fast, deterministic headless tests simulating
    hundreds of frames, edge-case collisions, win/loss transitions, and full
    playthroughs without needing flaky pixel-clicking tests—and then layer
    visual/browser verification on top.

### Single Source of Truth
- Never duplicate schemas, constants, state enums, or config defaults across
  files. Derive types, validation, and UI/CLI options from one canonical
  definition wherever feasible.

### Deterministic & Observable Execution
- Make errors loud, structured, and contextual (no silent `catch {}` swallowing).
- Support seeded randomness for games and procedural generation.
- Provide clean dev/test entry points (e.g., CLI flags, debug state inspection,
  or deterministic test fixtures) so verification is effortless.

---

## 3. Stack & Tooling Selection Defaults

When the user has not mandated a stack, choose the simplest widely supported
stack that fits the product, runs cleanly in both cloud sandboxes and local
machines, and has fast feedback loops:

| Project Type | Preferred Default Characteristics |
| :--- | :--- |
| **Web App / Browser Game** | TypeScript + Vite (or lightweight vanilla TS/Canvas/WebGL for 2D/3D games; React/Svelte only when UI state complexity justifies a framework) + Vitest + Playwright (when UI/canvas verification is needed). |
| **CLI / Automation Tool** | Python 3.11+ (`uv`/standard `venv`, `pytest`, `ruff`, `mypy`/`pyright`) or TypeScript/Node (`tsx`/`tsup`, `vitest`) or Go/Rust if single-binary performance/distribution is a primary requirement. |
| **Desktop Tool / Native Game** | Choose based on requirements: web-wrapped/Tauri/Electron for rich UI tools, Python/Pygame or Godot/Love2D/SDL/Bevy only when native desktop game runtime is clearly requested; otherwise browser-based HTML5 Canvas/WebGL is often the highest-portability, easiest-to-test default unless native OS integration is needed. |
| **Backend API / Service** | TypeScript (Node/Fastify/Hono) or Python (FastAPI) or Go (`net/http`), SQLite for single-node local/embedded persistence before reaching for external database servers. |

Always document the **rationale** for the chosen stack in `ARCHITECTURE.md`
along with what makes it easy for future AI agents to build, test, and extend.

---

## 4. Documenting Extensibility & Boundaries

In `blueprint/ARCHITECTURE.md`, explicitly specify:
1. **Directory & Module Map:** Exact planned folder tree with a one-line
   responsibility per module.
2. **Data & State Contracts:** Core types, schemas, state machines, and storage
   formats.
3. **Key Invariants:** Rules that must *always* hold (e.g., "player health never
   exceeds maxHealth or drops below 0", "config writes are atomic", "simulation
   never imports DOM/canvas APIs").
4. **Extension Seams:** Concrete notes on how a future agent should add common
   enhancements (e.g., "To add a new enemy type, add an entry in
   `src/game/enemies.ts`...").
5. **Explicit Anti-Goals / Complexity Cap:** What *not* to build or over-engineer
   in v1.
