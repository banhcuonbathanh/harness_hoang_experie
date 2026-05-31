# harness-experimental — Project Summary

## What is it?

`harness-experimental` is a **repository-level operating harness** for AI coding agents (Claude Code, Codex, Cursor, etc.). Its core thesis:

> Coding agents do not only need better prompts. They need better repositories.

The harness solves the problem that agents enter most repos with only a chat prompt and a shallow file snapshot — no product intent, no risk context, no validation expectations — which leads to premature code edits and repeated architectural mistakes.

**Key mental model:**
- The **app** is what users touch.
- The **harness** is what agents touch.

---

## The Problem it Solves

| Failure mode | Root cause |
|---|---|
| Agent edits code before understanding product intent | No structured intake step |
| Important constraints live only in chat history | No durable decision record |
| Validation expectations discovered too late | No test matrix |
| Architecture tradeoffs repeated instead of inherited | No decision log |
| Large requests not broken into reviewable chunks | No story system |

---

## Core Concepts

### Feature Intake
Every request passes through a **risk classification gate** before any code changes.

| Lane | When to use | Requirements |
|---|---|---|
| **Tiny** | Low-risk docs, narrow edits, initial project setup | Patch directly, keep docs current |
| **Normal** | Story-sized behavior, bounded blast radius | Create story file, link product docs, add validation expectations |
| **High-Risk** | Touches security, data, contracts, multiple roles | Full story folder with execplan, design, validation docs |

Risk is scored by **10 flags** (Auth, Authorization, Data model, Audit/security, External systems, Public contracts, Cross-platform, Existing behavior, Weak proof, Multi-domain). 4+ flags = High-Risk. Auth / Auth-Z / Data-loss / Audit are always hard gates.

### Task Flow
```
human intent or product spec
  -> feature intake (classify risk lane)
  -> story packet (describe work, product contract, validation)
  -> agent work loop
  -> product delta (code, tests, docs)
  -> validation proof
  -> harness delta (decisions, backlog, trace)
  -> next intent
```

Every task has **two outputs**: a product delta (code/tests) and a harness delta (docs/decisions that make the next task easier).

### Story Packets
Work is decomposed into story-sized files stored in `docs/stories/`. Normal stories use `docs/templates/story.md`. High-risk stories use a folder with four files: `overview.md`, `design.md`, `execplan.md`, `validation.md`.

### Durable Layer (SQLite + Rust CLI)
Policy docs describe *how* to work. The durable layer stores *what happened*.

The **Harness CLI** (`scripts/bin/harness-cli`) is a prebuilt Rust binary that manages a local SQLite database (`harness.db`). It stores:

| Record type | Purpose |
|---|---|
| **Intake** | Feature classification records |
| **Story** | Story status and test matrix entries |
| **Decision** | Durable architecture/product decisions |
| **Trace** | Per-task agent execution log |
| **Backlog** | Harness improvement proposals with predicted vs. actual outcomes |

### Trace Quality Tiers
Each task must record a trace. The required depth depends on the risk lane:

| Tier | Required for |
|---|---|
| Minimal | Tiny lane |
| Standard | Normal lane |
| Detailed | High-risk lane |

`score-trace` verifies whether the last trace meets the lane requirement.

---

## Repository Structure

```
harness-experimental/
  AGENTS.md                  # Agent entrypoint shim — read this first
  README.md                  # Project overview and install instructions
  Cargo.toml                 # Rust workspace root
  crates/
    harness-cli/             # Rust CLI source (4 modules: domain, application, infrastructure, interface)
  docs/
    HARNESS.md               # Full operating model and task loop
    FEATURE_INTAKE.md        # Risk lanes, flags, classification rules
    ARCHITECTURE.md          # Layering rules and boundary constraints
    CONTEXT_RULES.md         # When to load additional context
    TRACE_SPEC.md            # Trace field requirements per tier
    TEST_MATRIX.md           # Behavior-to-proof control panel
    GLOSSARY.md              # Term definitions
    HARNESS_BACKLOG.md       # Harness improvement proposals
    HARNESS_COMPONENTS.md    # Component taxonomy
    HARNESS_MATURITY.md      # Maturity levels H0–H5
    product/                 # Current product contract (empty until spec provided)
    stories/                 # Story packets and backlog
    decisions/               # Architecture and product decision records
    templates/               # Reusable story, spec-intake, decision, validation templates
    demo/                    # Minimal end-to-end example
  scripts/
    install-harness.sh       # Installer script (also downloads harness-cli binary)
    schema/001-init.sql      # SQLite schema
    bin/harness-cli          # Installed binary (not committed, downloaded by installer)
  .github/
    workflows/harness-cli-release.yml  # CI/CD for prebuilt Rust binary releases
```

---

## Harness CLI Commands

```bash
# Initialize the SQLite database
scripts/bin/harness-cli init

# Record a feature intake classification
scripts/bin/harness-cli intake --type <type> --summary <text> --lane <lane>

# Manage stories
scripts/bin/harness-cli story add    --id <id> --title <text> --lane <lane>
scripts/bin/harness-cli story update --id <id> --status <status>

# Record a decision
scripts/bin/harness-cli decision add --id <id> --title <text>

# Record an agent trace
scripts/bin/harness-cli trace --summary <text> --outcome <outcome>

# Score the latest trace against its lane requirement
scripts/bin/harness-cli score-trace

# Query the durable layer
scripts/bin/harness-cli query matrix     # Test matrix (story proof status)
scripts/bin/harness-cli query backlog    # Harness improvement proposals
scripts/bin/harness-cli query decisions  # Decision records
scripts/bin/harness-cli query intakes    # Recent intake records
scripts/bin/harness-cli query traces     # Recent agent traces
scripts/bin/harness-cli query friction   # Traces that had harness friction
scripts/bin/harness-cli query stats      # Summary counts

# Seed database from existing markdown
scripts/bin/harness-cli import brownfield
```

---

## Architecture Rules (from `docs/ARCHITECTURE.md`)

The harness enforces a strict dependency rule for any future application code:

```
domain
  <- application
      <- infrastructure
          <- interface
              <- app surfaces
```

Inner layers must not depend on outer layers. Unknown data must be parsed at boundaries (HTTP, env vars, DB rows, webhooks) before entering domain code — converted to typed domain objects like `UserId`, `AccountId`, `Role`.

---

## Harness Maturity Levels

| Level | Description |
|---|---|
| H0 | Bare environment — no harness structure |
| H1 | Basic agent entrypoint (AGENTS.md) |
| H2 | Product contract + feature intake |
| H3 | Story system + test matrix |
| H4 | Durable layer (SQLite + CLI) |
| H5 | Self-improving harness (friction detection and automated backlog) |

Current state: **Harness v0** — the full reusable harness structure exists, but no application code and no project-specific product spec yet.

---

## How to Install Into a Project

```bash
# Fresh install
curl -fsSL "https://raw.githubusercontent.com/hoangnb24/harness-experimental/main/scripts/install-harness.sh?$(date +%s)" | bash -s -- --yes

# Merge into existing project (only adds missing files)
curl -fsSL "..." | bash -s -- --merge --yes

# Preview changes without writing
curl -fsSL "..." | bash -s -- --dry-run --yes
```

The installer downloads the prebuilt `harness-cli` binary for the current platform (macOS arm64/x64, Linux x64/arm64), verifies its SHA-256 checksum, and places it at `scripts/bin/harness-cli`.

---

## Growth Rule

The harness grows from friction. When an agent is confused, repeats reasoning, or finds a missing rule, it either fixes the harness directly or records the friction:

```bash
scripts/bin/harness-cli backlog add --title "<short name>" --pain "<what was hard>"
```

Backlog items include a **predicted impact** (set when created) and **actual outcome** (set when closed), enabling teams to compare expectations with results over time.
