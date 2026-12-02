# Discovery, Hidden Requirements & Minimal Questioning Protocol

This guide governs **Phase 1 (Deep Analysis)** and **Phase 2 (Minimal
Clarification Loop)** of the `cheshire` skill.

---

## 1. Silent Deep Analysis Checklist

Before asking the user a single question, systematically analyze their prompt
across every relevant dimension. Resolve as much as possible through strong,
sensible defaults.

### A. Core Product Clarity
- **Goal & Primary User:** Who uses this and what outcome defines success?
- **Delivery Form:** CLI, web app, desktop app, mobile-friendly web, library/SDK,
  background service, or game (browser, desktop, terminal)?
- **Core Workflow / Core Loop:** What is the end-to-end happy path from launch
  to completion (or from title screen → gameplay → win/loss → replay)?

### B. Hidden Requirements (Things Users Rarely Mention Explicitly)
Check every item below and decide whether it applies:

**For Software Tools:**
- **Empty, first-run, and error states:** Onboarding, missing config, corrupted
  input, permission failures, network offline/timeouts, clear actionable error
  messages.
- **Data durability & safety:** Save format, atomic writes/backups, undo/redo,
  import/export, migration path if schemas evolve later, secrets/credential
  handling, input sanitization.
- **Configuration & ergonomics:** CLI flags/help/exit codes, keyboard shortcuts,
  clean uncluttered UI with intuitive control placement, calm readable visual
  hierarchy, instant interactive feedback, responsive layouts, progress
  feedback for slow operations, cancellation/Ctrl-C cleanup,
  deterministic/machine-readable output where useful (e.g., `--json`).
- **Boundaries & scale:** Large files, huge lists, Unicode/special characters,
  timezones/DST, concurrency/race conditions, duplicate submissions, rate limits.

**For Games:**
- **Game lifecycle & state machine:** Boot/loading → title/menu → active play →
  pause → game over / victory → restart / next level, with clean state resets
  (no leaked timers, listeners, or stale entities on restart).
- **Controls & input feel:** Keyboard/mouse/gamepad/touch support, simultaneous
  key presses, key repeat vs. press-once actions, input buffering / coyote time
  where appropriate, remappable or clearly displayed controls.
- **Simulation & timing:** Fixed-timestep or delta-clamped update loop so physics
  and game speed stay deterministic across refresh rates and tab-switching
  (auto-pause on blur/tab hide).
- **Feedback, clarity & game feel:** Clean uncluttered HUD, crisp figure-ground
  visual clarity and easy-on-the-eyes palette, smooth performant transitions,
  visual/audio cues for actions and damage/scoring, difficulty curve/pacing,
  tutorialization or instant understandability, mute/volume toggle.
- **Persistence & replayability:** High scores, save/load, settings persistence,
  deterministic RNG seeding (huge win for debugging, replays, and automated
  testing).
- **Assets & zero-broken-dependencies:** Prefer procedural/programmatic visuals
  and Web Audio/synthesized SFX (or bundled self-contained assets) unless the
  user supplies external assets—so the game runs out of the box with zero
  missing files.

### C. Edge Cases & Failure Modes
For every core feature, ask:
1. What happens with zero / empty / null / extreme / malformed inputs?
2. What happens if the user repeats an action rapidly, interrupts mid-operation,
   or triggers two conflicting actions at once?
3. What happens on viewport resize, slow hardware, headless execution, or
   missing optional dependencies?

---

## 2. Gauging User Technical Depth

Inspect the user's prompt to determine how technical to be in any questions:

- **Non-technical / Product-focused prompt** (describes features, feelings,
  outcomes, no mention of languages/frameworks/databases):
  - **Do NOT** ask about programming languages, frameworks, databases, state
    management libraries, build tools, or architecture patterns.
  - Make the best technical choices on their behalf and keep any clarifying
    questions strictly in plain, user-facing terms.
- **Technically inclined prompt** (mentions specific languages, frameworks,
  APIs, deployment targets, or architectural preferences):
  - Respect their stated constraints and match their level of detail.
  - Still avoid trivial technical bikeshedding—only ask technical questions when
    there is a real architectural fork affecting direction, compatibility,
    existing system integration, or long-term maintainability.

---

## 3. The "Should I Ask?" Filter

**Default stance: Ask ZERO questions.** Only include a question if **ALL THREE**
conditions are true:

1. **High Impact:** A wrong guess would build the wrong product or require
   major rework (not just a tweakable detail).
2. **Low Confidence:** The prompt does not imply a clear, standard default.
3. **User-Only Knowledge:** Only the user can know the answer (vision, target
   audience, gameplay feel, business rules, compatibility constraints, external
   integrations, or scope boundaries).

**Never ask about:**
- Standard best practices (e.g., "Should errors be handled gracefully?",
  "Should there be tests?", "Should the UI be responsive?"). Just include them.
- Minor cosmetic/polish choices you can default cleanly and make easy to change
  later.
- Implementation details the user didn't bring up and that don't affect product
  direction or compatibility.

---

## 4. Question Format & Clarification Loop Rules

When one or more questions pass the filter above:

1. **Keep the list tight:** Group related concerns and ask the minimum number of
   questions needed (typically 2–6; rarely more unless the prompt is extremely
   broad and underspecified).
2. **Make answering effortless:**
   - Number each question clearly.
   - Briefly explain *why* it matters only if non-obvious (1 short phrase).
   - Provide a **recommended default** in parentheses for every question so the
     user can simply reply "use defaults" or override specific numbers.
   - Keep language concrete and jargon-free unless the user is technical.
3. **Loop Discipline:**
   - When the user responds, update your internal model immediately.
   - Only ask a follow-up round if an answer revealed a *new* high-impact
     ambiguity or direct contradiction.
   - Never drag out questioning for perfectionism. As soon as the vision and
     critical boundaries are clear, lock in remaining minor decisions as
     explicit documented assumptions and immediately generate the blueprint
     folder.
