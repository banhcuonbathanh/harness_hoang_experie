# Project Organization and Gate Checkpoints

This document explains exactly how the project is structured and where every
gate checkpoint lives — what enforces it, how strong the enforcement is, and
what happens if it is skipped.

---

## Part 1 — How the Project is Organized

The project has **two parallel layers** that work together:

```
┌─────────────────────────────────────────────────────────────────┐
│  POLICY LAYER  (markdown files — tells agents HOW to work)      │
│                                                                  │
│  AGENTS.md              ← agent entrypoint, first file read     │
│  docs/HARNESS.md        ← full operating model and task loop    │
│  docs/FEATURE_INTAKE.md ← risk classification rules             │
│  docs/ARCHITECTURE.md   ← layering and boundary rules           │
│  docs/CONTEXT_RULES.md  ← what to read and when                 │
│  docs/TRACE_SPEC.md     ← trace field requirements              │
│  docs/GLOSSARY.md       ← shared vocabulary                     │
│  docs/templates/        ← reusable story, decision, validation  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  OPERATIONAL LAYER  (SQLite + CLI — stores WHAT happened)       │
│                                                                  │
│  harness.db             ← the database (gitignored, local)      │
│  scripts/bin/harness-cli ← the Rust CLI tool                    │
│  scripts/schema/001-init.sql ← database schema                  │
│                                                                  │
│  Tables inside harness.db:                                       │
│    intake    ← every feature classification ever made            │
│    story     ← every story with its proof columns               │
│    decision  ← every architecture/product decision              │
│    backlog   ← every harness improvement proposal               │
│    trace     ← every agent execution log                        │
└─────────────────────────────────────────────────────────────────┘
```

**Policy layer** = stable human-readable instructions. Agents read these and
learn the rules. These files change slowly and deliberately.

**Operational layer** = structured queryable records. Agents write here after
work. Any future agent can query this layer to know what already happened.

---

## Part 2 — The File Organization Map

```
harness-experimental/
│
├── AGENTS.md                   ← GATE 0: entrypoint, agent reads this first
├── README.md                   ← project overview and install instructions
│
├── docs/
│   ├── HARNESS.md              ← master operating model (contains task loop)
│   ├── FEATURE_INTAKE.md       ← GATE 1: risk classification rules
│   ├── ARCHITECTURE.md         ← GATE 3: layering and boundary rules
│   ├── CONTEXT_RULES.md        ← tells agent what to read per phase/lane
│   ├── TRACE_SPEC.md           ← GATE 4: trace field requirements
│   ├── TEST_MATRIX.md          ← human-readable view of proof status
│   ├── GLOSSARY.md             ← shared vocabulary
│   ├── HARNESS_COMPONENTS.md   ← maps files to responsibilities
│   ├── HARNESS_MATURITY.md     ← meta-gate: H0 to H5 maturity levels
│   ├── HARNESS_BACKLOG.md      ← harness improvement proposals
│   │
│   ├── product/                ← product contract files (what the app does)
│   │   └── tasks.md            ← e.g. "a task has title, status, timestamps"
│   │
│   ├── stories/                ← work packets, one file per story
│   │   ├── US-001-create-task.md
│   │   └── epics/              ← groups of related stories
│   │
│   ├── decisions/              ← architecture and product decision records
│   │   ├── 0001-harness-first-development.md
│   │   └── 0004-sqlite-durable-layer.md
│   │
│   ├── templates/              ← fill-in-the-blank templates
│   │   ├── story.md
│   │   ├── decision.md
│   │   ├── spec-intake.md
│   │   ├── validation-report.md
│   │   └── high-risk-story/    ← 4-file template for high-risk work
│   │       ├── overview.md
│   │       ├── design.md
│   │       ├── execplan.md
│   │       └── validation.md
│   │
│   └── demo/                   ← example walkthrough
│
├── scripts/
│   ├── bin/harness-cli         ← the CLI binary (downloaded by installer)
│   ├── schema/001-init.sql     ← database schema (version controlled)
│   ├── install-harness.sh      ← installer script
│   └── build-harness-cli-release.sh
│
├── crates/harness-cli/         ← Rust source code for the CLI
│   └── src/
│       ├── main.rs             ← entry point
│       ├── domain.rs           ← types: RiskLane, InputType, TraceQualityTier
│       ├── application.rs      ← business logic: HarnessService
│       ├── infrastructure.rs   ← SQLite database access
│       └── interface.rs        ← CLI commands (clap parser + output formatters)
│
└── .github/
    └── workflows/harness-cli-release.yml  ← CI: builds and publishes the CLI
```

---

## Part 3 — The Gate Checkpoints

There are **4 gate checkpoints** in the workflow. They differ in how hard they
are enforced.

---

### GATE 0 — Agent Entrypoint Gate

**Location:** `AGENTS.md`

**What it is:**
The first checkpoint. Before any work, the agent must read the harness docs.
`AGENTS.md` is the hook that pulls the agent into the harness.

```
AGENTS.md says:
  "Before work, read:
   - docs/HARNESS.md
   - docs/FEATURE_INTAKE.md
   - docs/ARCHITECTURE.md
   - docs/CONTEXT_RULES.md
   - scripts/bin/harness-cli query matrix"
```

**Enforcement strength:** Convention-based (soft)

Claude Code reads `AGENTS.md` by design. Codex, Cursor, and other agents have
the same convention. If the agent skips this file, none of the other gates
activate.

**What breaks if skipped:**
Everything. The agent has no rules to follow. It will write code immediately
without intake, stories, or traces.

---

### GATE 1 — Feature Intake Gate

**Location:** `docs/FEATURE_INTAKE.md` + `scripts/bin/harness-cli intake`

**What it is:**
Before any implementation, classify the request. Answer five questions:
1. What type of input is this? (new spec / change request / maintenance / etc.)
2. What does the work touch?
3. Which of the 10 risk flags apply?
4. Which lane does the score map to? (tiny / normal / high-risk)
5. What proof is required?

**The 10 risk flags:**

| Flag | Triggers when work touches |
|---|---|
| Auth | login, logout, sessions, JWT, passwords |
| Authorization | roles, permissions, tenant scope |
| Data model | schema, migrations, deletions |
| Audit/security | audit logs, privacy, sensitive data |
| External systems | email, payments, cloud, webhooks |
| Public contracts | API shape, response format |
| Cross-platform | desktop/mobile/browser split |
| Existing behavior | already implemented behavior |
| Weak proof | unclear or missing tests |
| Multi-domain | more than one product domain |

**Flag scoring:**

```
0–1 flags  →  tiny or normal
2–3 flags  →  normal (stronger validation required)
4+ flags   →  high-risk
Auth, AuthZ, Data loss, Audit = always high-risk (hard gates)
```

**Recording the classification:**

```bash
scripts/bin/harness-cli intake \
  --type "new-spec" \
  --summary "Build todo list with create, complete, delete" \
  --lane "normal" \
  --flags "data-model,public-contracts,weak-proof"
```

**Enforcement strength:** Instruction-based (soft) + durable record (audit trail)

The file tells the agent to run this gate. There is no code that blocks
implementation if intake is skipped. But the durable record creates an audit
trail — if the trace at the end references an intake ID, you can verify it
exists and matches the lane.

**What breaks if skipped:**
- No risk classification means the agent may treat a high-risk change as tiny.
- The trace at the end cannot reference an intake ID (its quality score drops).
- Future agents see a trace with no linked intake and cannot tell what risk was
  originally assessed.

---

### GATE 2 — Lane Gate (work boundary enforcement)

**Location:** `docs/FEATURE_INTAKE.md` (lane requirements section)

**What it is:**
After classification, the lane determines what the agent is required to produce
before and during implementation:

| Lane | Required before code | Required during/after |
|---|---|---|
| **Tiny** | Run quick checks, keep docs current | No story file needed |
| **Normal** | Create or update one story file, link product docs, add validation expectations | Record proof status, run available checks |
| **High-Risk** | Create full story folder (4 files: overview, design, execplan, validation), ask for human confirmation if direction ambiguous | Record a decision when behavior changes |

**Example: "make todo list" → Normal lane requirements**

```
Before code:
  ✓ Create docs/stories/US-001-create-task.md
  ✓ Create docs/product/tasks.md
  ✓ Define validation expectations (unit, integration, E2E)

During/after:
  ✓ Update story status and proof columns in harness.db
  ✓ Run available checks before claiming done
```

**Enforcement strength:** Instruction-based (soft) + peer review (human)

Lane requirements are written in `FEATURE_INTAKE.md`. The harness CLI can show
the current story matrix, so a human reviewer can check: "Is the story file
there? Are the proof columns updated?"

**What breaks if skipped:**
- No story file → no defined acceptance criteria → "done" is subjective.
- No proof columns updated → matrix shows no evidence for the behavior.
- High-risk work done without execplan → no human confirmation checkpoint.

---

### GATE 3 — Architecture Gate

**Location:** `docs/ARCHITECTURE.md`

**What it is:**
A set of structural rules the agent must follow when writing code:

**Rule 1 — Dependency direction:**
```
domain
  ← application
      ← infrastructure
          ← interface
              ← app surfaces

Inner layers must NOT import from outer layers.
```

**Rule 2 — Parse-first boundary:**
Unknown data (HTTP request, env var, database row, webhook) must be parsed at
the boundary before it enters inner code. Inner code works with typed domain
objects, not raw strings.

**Rule 3 — Command/Query separation:**
Commands mutate state. Queries read state. They must not mix.

**Rule 4 — Observability contract:**
Every server request must emit one canonical JSON log line with:
`timestamp, level, request_id, user_id, action, duration_ms, status_code, message`

**Enforcement strength:** Instruction-based (soft) + code review (human)

No linter currently enforces the dependency rule. It is enforced by the agent
reading the architecture doc and by human code review. A future H4 maturity
level would add automated architecture checks.

**What breaks if skipped:**
- Domain code imports from infrastructure → domain is no longer testable in
  isolation.
- Raw strings flow into domain logic → repeated validation, subtle bugs.
- Mixed commands and queries → audit side effects happen in reads.

---

### GATE 4 — Trace and Score Gate

**Location:** `docs/TRACE_SPEC.md` + `scripts/bin/harness-cli trace` + `scripts/bin/harness-cli score-trace`

**What it is:**
The final checkpoint. After every task, the agent must record a structured
execution log and then verify it meets the quality tier required by the lane.

**Three quality tiers:**

| Tier | Required for | Minimum fields |
|---|---|---|
| **Minimal** | Tiny lane | `task_summary` + `outcome` |
| **Standard** | Normal lane | + intake_id, story_id, agent, actions_taken, files_read, files_changed, errors or friction |
| **Detailed** | High-risk lane | + decisions_made, errors (explicit), harness_friction (explicit), duration_seconds, token_estimate, notes |

**Recording a trace:**

```bash
scripts/bin/harness-cli trace \
  --summary "Implemented US-001 create-task with domain rule and React form" \
  --intake 1 \
  --story US-001 \
  --agent "claude-code" \
  --outcome "completed" \
  --actions "read intake docs,created product contract,implemented domain,ran vitest" \
  --read "docs/HARNESS.md,docs/FEATURE_INTAKE.md,docs/product/tasks.md" \
  --changed "src/domain/task.ts,src/interface/TaskForm.tsx" \
  --friction "No E2E starter template — had to configure Playwright from scratch"
```

**Scoring the trace (mechanical check):**

```bash
scripts/bin/harness-cli score-trace
```

Output:
```
Trace #1 (latest):
  Tier achieved: standard (2/3)
  Lane: normal -> required tier: standard (2/3)
  MEETS REQUIREMENT
```

If it fails:
```
Trace #1 (latest):
  Tier achieved: minimal (1/3)
  Lane: normal -> required tier: standard (2/3)
  BELOW REQUIREMENT

  Missing for standard:
    - actions_taken
    - files_read
    - files_changed
```

Exit code is non-zero when the trace is below requirement. **This is the only
hard mechanical enforcement in the entire system.** If CI runs `score-trace`
as a build step, it will fail the build on an insufficient trace.

**Enforcement strength:**
- The `score-trace` check is **hard** (mechanical, exit code).
- The act of recording the trace is **soft** (instruction-based).

**What breaks if skipped:**
- Future agents have no evidence of what was done.
- Friction is invisible — recurring problems are never recorded.
- The intake lane classification has no closing proof.
- `query traces` shows nothing → no operational history.

---

## Part 4 — Gate Strength Summary

```
GATE 0 — Entrypoint           soft   (convention: Claude Code reads AGENTS.md)
GATE 1 — Feature Intake       soft   (instruction) + audit trail (durable record)
GATE 2 — Lane boundary        soft   (instruction) + human review (story file visible)
GATE 3 — Architecture         soft   (instruction) + human code review
GATE 4 — Trace score          HARD   (score-trace exits non-zero if below requirement)
                                      (only if CI runs it — otherwise still soft)
```

**Honest summary:**
Gates 0–3 are all instruction-based. The harness trusts that an agent reading
clear, specific instructions will follow them. Gate 4 is the only mechanically
enforceable checkpoint, and only when `score-trace` is wired into CI.

---

## Part 5 — The Maturity Ladder as Meta-Gate

The harness tracks its own capability level using `docs/HARNESS_MATURITY.md`.
Each maturity level is a **checkpoint for the harness itself** — not for a
single task, but for the overall project.

| Level | Name | Gate capability unlocked |
|---|---|---|
| **H0** | Bare environment | No gates at all |
| **H1** | Scaffolding and policy | Intake gate + lane gate (instruction only) |
| **H2** | Durable state + observability | All gates + durable records + trace scoring |
| **H3** | Active observability | Trace quality scored, friction attributed to components |
| **H4** | Automated verification | Proof columns updated from command output, missing proof detected automatically |
| **H5** | Self-improving harness | Repeated friction auto-converts to proposed harness changes |

**This project is currently at H2 / partial H3.**

Gates at H4 and H5 do not exist yet. When H4 is reached, the architecture gate
(Gate 3) and proof gate will be mechanically enforced instead of instruction-
based.

---

## Part 6 — How to Add a Harder Gate

If you want to turn any soft gate into a hard gate, the pattern is:

1. Write a command that checks the condition.
2. Exit non-zero if the condition fails.
3. Add the command to CI.

Examples:

| Soft gate | How to harden it |
|---|---|
| Intake must be recorded before implementation | CI checks `harness-cli query intakes` for a row matching today's date |
| Story must exist before code | CI checks that a story file exists for any PR that changes `src/` |
| Architecture: no inner-to-outer imports | Add an import-graph linter to CI |
| Proof columns must be yes before merge | CI checks `harness-cli query matrix` for any `no` on in-progress stories |
| Trace must meet score-trace requirement | Add `harness-cli score-trace` as a CI step |

The harness is designed to grow toward harder gates. The instruction-based
gates are the starting point. The mechanical gates are the destination.
