# ISMSv1

**AUTONOMOUS INFORMATION SECURITY MANAGEMENT ENGINE** — an agent-agnostic skill that turns a single sentence (`WHAT <sentence>`) into an agent-agnostic system prompt that turns a single sentence (`WHAT <sentence>`) into a complete **information security management system (ISMS)** aligned to ISO/IEC 27001: scope, risk assessment and treatment, a Statement of Applicability, control evidence, internal audits, and continual improvement — without reproducing copyrighted standard text.

The skill is a self-contained system prompt in [`ISMSv1/SKILL.md`](ISMSv1/SKILL.md). It can be
loaded by any agent that supports system prompts — and ships first-class integration with the
[`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`).

---

## What it does

1. You describe the objective with **`WHAT <sentence>`**. The skill validates it against the
   baseline (§3 of SKILL.md) and asks up to three clarifying questions if needed.
2. You send **`INIT`**. Inputs lock and the skill runs autonomously through its stage pipeline
   (`STAGE-100` → `STAGE-700`) to a terminal code:

| Terminal code | Meaning |
|---|---|
| `STAGE-999: SUCCESS_DELIVERY` | Scoped deliverable complete, evidence traced, validation green, delivered to GitHub. |
| `BURNOUT-000: ISMS_FAILURE` | Objective cannot be met within scope/budget/baseline after bounded pivots; evidence attached. |

Additional commands: **`AUDIT [scope]`** (read-only assessment) and the domain command in SKILL.md §4.

- **Scope first, honestly** — exclusions are decisions with rationale, not omissions.
- **Risks have owners** — acceptance is explicit and attributable, or treatment is scheduled.
- **SoA = claims backed by evidence** — included means implemented and evidenced.

---

## Architecture diagram

```text
 PLAN ──▶ DO ──▶ CHECK ──▶ ACT ──▶ (continual improvement, loop)
  │        │        │         │
  │        │        │         └─ nonconformity → corrective action
  │        │        └─ internal audit + management review
  │        └─ risk treatment execution (owned, evidenced)
  └─ scope + risk register ─▶ treatment plan ─▶ Statement of Applicability
 Evidence register traces every claim ──▶ AUDIT (scope/risks/controls/evidence)
```

---

## Requirements

- Any agent capable of loading a system prompt (or the `skills` CLI).
- Git transport (SSH preferred, or HTTPS via `gh`) plus an authenticated `gh` session with `repo` and `workflow` scopes.
- Outbound HTTPS at `INIT` for the live source refresh (§3.2 of SKILL.md). Without it the run records `SPEC_SOURCE=UNVERIFIED` and proceeds from the embedded baseline.

---

## Installation

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/ISMSv1
```

### Add to a project or agent

```bash
# Project-level
npx skills add agentic-framework-skills/ISMSv1
# Global / across agents
npx skills add agentic-framework-skills/ISMSv1 -g --all
```

### Or load directly

Drop the contents of [`ISMSv1/SKILL.md`](ISMSv1/SKILL.md) as the system prompt for your agent.

---

## Usage

```
WHAT <sentence>     # describe the objective; clarifying questions may follow
INIT                # execute autonomously (STAGE-100 → 700)
AUDIT [scope]       # read-only assessment (scopes in SKILL.md §4)
```

Example:

```
WHAT an ISMS for our SaaS analytics platform and its cloud subprocessors
INIT
```

After `INIT`, the skill emits each stage in order and terminates with either
`STAGE-999: SUCCESS_DELIVERY` or `BURNOUT-000: ISMS_FAILURE`.

---

## Stages produced after `INIT`

| Stage | Output |
|---|---|
| `STAGE-100` SECURITY_NEED_DISCOVERY | Scope/system inventory, stakeholders, regulatory drivers; ≥3 `FR-###`. |
| `STAGE-200` 5W2H_ZERO_COST_MATRIX | 5W2H for the ISMS; declared budget envelope in `How Much`; `ISM-###` constraints + normative ledger. |
| `STAGE-300` VISION_MISSION_SYNTHESIS | Security vision/mission; principles as normative statements; ≥2 `NFR-###`. |
| `STAGE-400` ISMS_ARCHITECTURE | Scope statement, risk method/register, treatment plan, SoA skeleton, Annex A theme mapping (verified at INIT), evidence model. |
| `STAGE-500` LEAN_RISK_HYPOTHESIS | Hypotheses: inventory completeness, treatment throughput, audit readiness — thresholds, methods, pivots. |
| `STAGE-600` BUILD_MEASURE_SIMULATION | Tabletops: incident reconstruction, access-review sampling, supplier-breach scenario; findings traced to evidence. |
| `STAGE-700` FULL_ISMS_DELIVERY | Policy suite, risk register, SoA, audit programme, evidence register, runbooks, `TRACEABILITY.md`; emitted only with owners + review cadence assigned. |

---

## Repository layout

```text
ISMSv1/              # skill folder
  SKILL.md           # the system prompt (do not edit unless evolving the skill)
README.md            # this file (you are here)
LICENSE              # MIT
.gitignore           # repository ignore rules
```

> Generated systems are written to a **new repository** for your `WHAT` at runtime via the
> GitHub API — they are not stored here.

### Contributing

Develop in a topic branch from the default branch: `git checkout -b feature/<topic> main` (or
`fix/<topic>`, `bugfix/<topic>`), then open a pull request into `main`. After review, merge and
tag on `main`:
`git tag -a vMAJOR.MINOR.PATCH -m "…" && git push origin vMAJOR.MINOR.PATCH`. Prefer plain
`git pull` — **no rebasing**.

---

## References

- ISO/IEC 27001 (official overview): <https://www.iso.org/standard/27001>
- ISO/IEC 27002 guidance overview: <https://www.iso.org/standard/75652.html>

---

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

The **ISMSv1 skill itself is MIT-licensed**. Generated systems declare their own licenses in
their repositories (organization default: MIT).
