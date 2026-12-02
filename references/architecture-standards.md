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

---

## 5. UI, Visual Craft & Frontend UX Standards (When Applicable)

Whenever the project has a visual UI, game viewport/HUD, or interactive
terminal UI (omit for pure headless libraries or backend-only APIs), bake
strong frontend craft directly into `blueprint/ARCHITECTURE.md` and
`blueprint/REQUIREMENTS.md` so the result feels seamless, intentional, and easy
on the eyes:

### A. Minimal, Calm & Cohesive Aesthetics
- **Simple where it can be simple:** Keep primary views uncluttered with
  generous breathing room/whitespace. Use progressive disclosure (secondary
  menus, drawers, collapsible panels) instead of crowding advanced controls
  onto the main screen.
- **Easy on the eyes:** Choose a cohesive, harmonious color palette with
  comfortable contrast (WCAG AA readability for text/controls; avoid harsh
  clashing neons or noisy backgrounds), a clear typographic hierarchy (2–3
  consistent sizes/weights), and a single small set of design tokens
  (colors, spacing scale, radii, shadows/borders) defined in one place.

### B. Intuitive Frontend UX ("Things Are Where They Should Be")
- **Natural mental models & placement:** Follow established layout and
  navigation conventions so controls sit where users instinctively look for
  them. Make primary actions visually distinct from secondary and destructive
  actions (with safe confirmation or undo for destructive steps).
- **Clear affordances & immediate feedback:** Every interactive element must
  look interactive and respond immediately (hover, focus-visible, active,
  disabled, loading, empty, success, and inline error states—no dead clicks or
  silent no-ops).
- **Keyboard & accessibility basics:** Sensible tab/focus order, visible focus
  rings, keyboard shortcuts for frequent actions, and responsive layouts that
  never clip, overlap, or break across viewport sizes.

### C. Performant, Seamless Feel
- **Fast & jank-free:** Target smooth 60fps+ rendering and transitions. Animate
  only compositor-friendly properties (`transform`, `opacity`), prevent layout
  shift (reserve dimensions for dynamic content), and keep interactions snappy
  with zero bloated visual dependencies that slow startup or frame pacing.

### D. Game Visuals & Readability (For Games)
- **Instant figure-ground clarity:** Interactive entities, projectiles,
  hazards, and collectibles must read immediately against calmer background
  layers.
- **Unobtrusive HUD & smooth flow:** Keep HUD information minimal, crisp, and
  anchored cleanly out of the gameplay focal zone. Ensure title → play → pause
  → game-over → restart transitions feel fluid, responsive, and visually
  consistent.

### E. CLI / TUI Ergonomics (For Terminal Tools)
- Clean scannable hierarchy, aligned columns/tables, restrained purposeful
  color (respecting `NO_COLOR` / non-TTY pipes), and crisp actionable error
  formatting.
