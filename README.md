# Cheshire — Autonomous Software & Game Blueprint Skill

`cheshire` is a portable, agent-agnostic AI skill that turns a user's prompt for
a **software tool or game** into a single, self-contained `blueprint/` directory
engineered for **one-shot autonomous implementation** and **long-term AI-agent
maintainability**.

By default, `cheshire` stops after creating the `blueprint/` folder—giving you
full visibility to review or hand off the blueprint to any AI coding agent
(unless you explicitly ask it to execute right away).

---

## What It Does

1. **Deep Silent Analysis First:** Infers implicit and hidden requirements, edge
   cases, failure modes, and right-sized architecture on your behalf before
   asking anything.
2. **Minimal Clarification Loop:** Defaults to zero questions when smart
   assumptions suffice. Only asks concise, plain-language questions (with
   recommended defaults) when genuine ambiguity or blind spots exist—avoiding
   unnecessary technical jargon unless you bring up technical details yourself.
3. **Self-Contained Blueprint Output:** Generates a clean, single `blueprint/`
   folder containing everything any AI agent needs to build and maintain the
   project:
   - `blueprint/START_HERE.md` — One-shot autonomous execution & future-session entry point
   - `blueprint/REQUIREMENTS.md` — Vision, explicit/hidden requirements, edge-case matrix, assumptions & acceptance criteria
   - `blueprint/ARCHITECTURE.md` — Right-sized, AI-maintainable system design, module map, invariants & extension seams
   - `blueprint/ORCHESTRATION.md` — Cloud-first/local-fallback workflow, autonomous tooling, value-optimized multi-model routing, verification guardrails & self-review protocol
   - `blueprint/MILESTONES.md` — Continuous, non-blocking implementation milestones with automated verification gates
   - `blueprint/PROJECT_MEMORY.md` — Living changelog, decision log & fast-onboarding map for future AI sessions

---

## Repository Layout

```text
cheshire/
├── SKILL.md                              # Main Agent Skill entry point (YAML frontmatter + workflow)
├── README.md                             # Human-facing overview & usage instructions
├── references/
│   ├── discovery-and-questions.md        # Deep analysis checklist & minimal questioning protocol
│   ├── architecture-standards.md         # Anti-over-engineering & AI-maintainability standards
│   └── orchestration-and-models.md       # Cloud-first, multi-model value routing & guardrail rules
├── resources/
│   └── blueprint-templates.md            # Exact templates for the 6 generated blueprint files
└── scripts/
    └── validate_blueprint.py             # Zero-dependency deterministic validator for generated blueprints
```

---

## Using `cheshire` With Any AI Agent

`cheshire` follows the standard `SKILL.md` Agent Skill format so you can drop
this folder directly into your agent's skills directory:

- **Workspace-local (Antigravity / universal `.agents`):** copy or symlink this
  folder to `.agents/skills/cheshire/`
- **Global Antigravity:** `~/.gemini/config/skills/cheshire/`
- **Claude Code:** `.claude/skills/cheshire/` or `~/.claude/skills/cheshire/`
- **Codex / Cursor / Gemini CLI / Other Agents:** place in that tool's skills
  directory, or point the agent directly at `SKILL.md`

### Example Usage

1. **Generate blueprint only (default):**
   > *"Use the `cheshire` skill to design a local-first terminal budget tracker
   > that imports CSV bank statements."*
2. **Hand off to any AI agent for autonomous execution:**
   > *"Read `blueprint/START_HERE.md` and execute the project end to end."*
3. **Or generate and immediately build in one go:**
   > *"Use the `cheshire` skill to design and execute a browser-based tactical
   > roguelike puzzle game."*
