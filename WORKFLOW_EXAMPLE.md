# Harness Workflow: "Make me a Todo List Website"

This document walks through every step that happens — with full explanation of
**what**, **why**, and **how** — when you ask the harness-equipped agent:

> "Make me a website todo list."

Without the harness, an agent would jump straight to writing React components,
picking a database, and generating files. The harness slows that down just
enough to make the work inspectable, safe, and inheritable by the next agent.

---

## The Full Flow at a Glance

```
You say: "make me a todo list website"
             |
  STEP 1: Agent reads the harness entrypoints
             |
  STEP 2: Feature Intake — classify the request
             |
  STEP 3: Record the intake in the durable layer (SQLite)
             |
  STEP 4: Write the Product Contract
             |
  STEP 5: Create a Story Packet for each behavior
             |
  STEP 6: Register stories in the Proof Matrix
             |
  STEP 7: Record Architecture Decisions
             |
  STEP 8: Implement (finally — code is written here)
             |
  STEP 9: Validate proof
             |
  STEP 10: Record a Trace
             |
  STEP 11: Score the Trace
             |
  STEP 12: Harness Delta (improve the harness itself)
```

---

## STEP 1 — Agent reads the harness entrypoints

### What happens

Before touching any code or asking any clarifying question, the agent reads a
fixed set of documents to understand the project rules:

```
AGENTS.md                          ← the agent "shim" — first file to read
docs/HARNESS.md                    ← the full operating model
docs/FEATURE_INTAKE.md             ← risk classification rules
docs/ARCHITECTURE.md               ← layering and boundary rules
docs/CONTEXT_RULES.md              ← what to read and when
scripts/bin/harness-cli query matrix  ← current story and proof status
```

### Why

Without this step, the agent starts cold. It does not know:

- That this project has a risk gate before implementation.
- That every task must record a trace at the end.
- That architecture has explicit layering rules.
- Whether there is already an existing todo-list story from a previous session.

Reading these files first is equivalent to a new developer reading the team
handbook before writing their first line of code.

### How

The harness CLI answers the most important "what is the current state" question:

```bash
scripts/bin/harness-cli query matrix
```

If this returns empty rows, there are no stories yet — the agent knows it is
starting from scratch. If rows exist, the agent checks them before creating
duplicates.

### Documents involved

| File                                           | Purpose                                     |
| ---------------------------------------------- | ------------------------------------------- |
| [AGENTS.md](AGENTS.md)                         | Stable entrypoint shim listing what to read |
| [docs/HARNESS.md](docs/HARNESS.md)             | Full operating model and task loop          |
| [docs/CONTEXT_RULES.md](docs/CONTEXT_RULES.md) | Per-phase and per-lane reading rules        |

---

## STEP 2 — Feature Intake: classify the request

### What happens

The agent runs the incoming request through the **feature intake gate** defined
in `docs/FEATURE_INTAKE.md`. It must answer five questions before any planning:

**Q1. What type of input is this?**

| Input type          | Applies when                                       |
| ------------------- | -------------------------------------------------- |
| New spec            | A brand-new product idea with no existing contract |
| Spec slice          | Picking one behavior from an accepted spec         |
| Change request      | Fixing or refining existing behavior               |
| New initiative      | A large area that needs multiple stories           |
| Maintenance request | Dependencies, performance, security, ops           |
| Harness improvement | Improving the harness docs or process itself       |

→ "Make me a todo list website" = **New spec** (no existing product contract).

**Q2. What does the work actually touch?**

The agent restates the request as a concrete work item:

```
Build a browser-based todo list app where a user can:
- create a task with a title
- mark a task as done
- delete a task
- see all tasks in a list
```

**Q3. Which risk flags apply?**

The agent checks the 10-flag risk checklist:

| Flag              | Applies? | Reason                          |
| ----------------- | -------- | ------------------------------- |
| Auth              | No       | No login required in basic todo |
| Authorization     | No       | Single user, no roles           |
| Data model        | YES      | Creating a task schema          |
| Audit/security    | No       | No audit logs needed            |
| External systems  | No       | No payments, email, cloud       |
| Public contracts  | YES      | API shape or storage contract   |
| Cross-platform    | No       | Browser only                    |
| Existing behavior | No       | Fresh start                     |
| Weak proof        | YES      | No tests exist yet              |
| Multi-domain      | No       | Only one domain: tasks          |

Score: **3 flags** (Data model + Public contracts + Weak proof)

**Q4. Which lane does that score map to?**

```
0–1 flags  → tiny or normal
2–3 flags  → normal with stronger validation    ← WE ARE HERE
4+ flags   → high-risk
Any hard gate (Auth, AuthZ, Data loss, Audit) → high-risk
```

→ **Lane: Normal**

**Q5. What proof is expected?**

```
Unit:        task creation validation rules (title required, status default)
Integration: task persistence to database
E2E:         create task, mark done, delete task — visible in browser
```

### Why

Without this gate, agents default to treating everything the same — they pick
a framework, start writing code, and discover risks mid-way. The intake gate
forces risk to be named _before_ the first file is created. It is also the
anchor for the trace at the end — you cannot say "this was normal-lane work"
without having classified it at the start.

### How

The agent fills in the output statement that closes intake:

```
Lane:       normal
Reason:     touches data model, public API contract, and has no existing proof.
Docs:       docs/product/tasks.md (to be created)
Story:      docs/stories/US-001-create-task.md (to be created)
Validation: unit, integration, E2E
```

### Documents involved

| File                                             | Purpose                                      |
| ------------------------------------------------ | -------------------------------------------- |
| [docs/FEATURE_INTAKE.md](docs/FEATURE_INTAKE.md) | Risk flags, lane rules, classification table |

---

## STEP 3 — Record the intake in the durable layer

### What happens

The agent writes the classification into the SQLite database so it is
permanently queryable — not just in the agent's current context:

```bash
scripts/bin/harness-cli intake \
  --type "new-spec" \
  --summary "Build a browser-based todo list with create, complete, and delete tasks" \
  --lane "normal" \
  --flags "data-model,public-contracts,weak-proof" \
  --docs "docs/product/tasks.md" \
  --story "US-001"
```

The CLI prints: `Intake #1 recorded.`

Every future trace, story, and decision will reference this intake ID.

### Why

If you close this chat window and open a new one tomorrow, the agent reading
`scripts/bin/harness-cli query intakes` will see this classification existed.
It won't re-classify from scratch and potentially choose a different lane.
This is the "durable" part of the durable layer — not in markdown, not in chat
history, in a database.

### How

The intake table in `harness.db` now has:

```
id  created_at            input_type  risk_lane  summary
--  --------------------  ----------  ---------  ----------------------------------------
1   2026-05-31 10:00:00   new-spec    normal     Build a browser-based todo list...
```

### Documents involved

| File                                                       | Purpose                                     |
| ---------------------------------------------------------- | ------------------------------------------- |
| [docs/HARNESS.md](docs/HARNESS.md)                         | Explains the durable layer and CLI commands |
| [scripts/schema/001-init.sql](scripts/schema/001-init.sql) | The actual database schema                  |

---

## STEP 4 — Write the Product Contract

### What happens

The agent creates small product documentation files in `docs/product/`. These
are _not_ the user's original request repeated back — they are derived,
structured, stable contracts that future agents can rely on.

**Created: `docs/product/tasks.md`**

```markdown
# Tasks

A task has a title, status, and timestamps.

Supported statuses: todo, done.

A task without a title is invalid and cannot be created.

A task starts in the `todo` status when created.

Deleting a task is permanent.
```

**Created: `docs/product/overview.md`**

```markdown
# Product Overview

A single-user browser-based todo list.

The user can create tasks, mark them done, and delete them.

No authentication. No accounts. No sharing.
```

### Why

If the agent only has the original prompt, it can drift. The prompt says "todo
list" but doesn't say whether tasks can be edited, whether there are categories,
whether completed tasks stay visible. The product contract answers those
questions with explicit rules. Later, when a user asks "add categories to the
todo list," the agent reads the existing contract first instead of guessing.

This is the difference between _code that matches today's prompt_ and _code
that matches a living product contract_.

### How

These files are created from scratch (no template for product docs — they are
intentionally free-form prose describing behavior, not implementation).

### Documents involved

| Folder                         | Purpose                                      |
| ------------------------------ | -------------------------------------------- |
| [docs/product/](docs/product/) | All current product contract files live here |

---

## STEP 5 — Create Story Packets

### What happens

The agent breaks the todo list into **story-sized work packets**. Each story is
one behavior the system should be able to prove it can do. Each story gets its
own file using the `docs/templates/story.md` template.

**Example: `docs/stories/US-001-create-task.md`**

```markdown
# US-001 Create a Task

## Status

planned

## Lane

normal

## Product Contract

A user can create a task with a title. The task starts in `todo` status.
A task without a title fails with a clear validation error.

## Relevant Product Docs

- docs/product/tasks.md

## Acceptance Criteria

- Creating a task with a title succeeds.
- Creating a task without a title fails with a validation error.
- A new task has status: todo.
- A created task appears in the task list.

## Design Notes

- Commands: CreateTask(title: string) -> Task
- Tables: tasks(id, title, status, created_at)
- UI surfaces: task input field + submit button + task list

## Validation

| Layer       | Expected proof                          |
| ----------- | --------------------------------------- |
| Unit        | title required, status defaults to todo |
| Integration | task persists to database               |
| E2E         | user submits form, task appears in list |
| Platform    | n/a                                     |
| Release     | n/a                                     |

## Harness Delta

None yet.

## Evidence

(empty — filled after validation runs)
```

Other stories for this todo list would be:

- `US-002-complete-task.md` — mark a task as done
- `US-003-delete-task.md` — delete a task
- `US-004-list-tasks.md` — view all tasks

### Why

Without story packets, the agent has no stable record of what "done" means for
any feature. "The todo list is done" is vague. "US-001 has unit, integration,
and E2E proof" is verifiable. Story packets also prevent scope creep — the agent
only works on what is in the selected story for this session.

### How

Story files are created from the template at `docs/templates/story.md`. The
agent fills in the specific product contract, acceptance criteria, design notes,
and validation expectations for each story.

### Documents involved

| File                                               | Purpose                    |
| -------------------------------------------------- | -------------------------- |
| [docs/templates/story.md](docs/templates/story.md) | Story template to fill in  |
| [docs/stories/](docs/stories/)                     | Where all story files live |

---

## STEP 6 — Register stories in the Proof Matrix

### What happens

The agent adds each story to the SQLite durable layer so they appear in the
queryable proof matrix:

```bash
scripts/bin/harness-cli story add \
  --id US-001 \
  --title "Create a task" \
  --lane normal \
  --contract docs/product/tasks.md

scripts/bin/harness-cli story add \
  --id US-002 \
  --title "Mark task done" \
  --lane normal \
  --contract docs/product/tasks.md

scripts/bin/harness-cli story add \
  --id US-003 \
  --title "Delete a task" \
  --lane normal \
  --contract docs/product/tasks.md
```

Now the matrix is queryable:

```bash
scripts/bin/harness-cli query matrix
```

Output:

```
id      title             status   unit  integ  e2e   plat  evidence
------  ----------------  -------  ----  -----  ----  ----  --------
US-001  Create a task     planned  no    no     no    no
US-002  Mark task done    planned  no    no     no    no
US-003  Delete a task     planned  no    no     no    no
```

The `no` columns mean no proof exists yet. The agent must not mark any `yes`
until tests actually pass.

### Why

This is the "behavior-to-proof control panel." Any agent, at any point in the
future, can run one command and see exactly which behaviors have proof and which
don't. Without this, the only way to know the state of the product is to read
all the story files, run the tests, and hope nothing is missing.

### How

The `story add` and `story update` CLI commands write to the `story` table in
`harness.db`. The proof columns (`unit`, `integration`, `e2e`, `platform`) are
boolean flags updated as tests are proven.

### Documents involved

| File                                                       | Purpose                                        |
| ---------------------------------------------------------- | ---------------------------------------------- |
| [docs/HARNESS.md](docs/HARNESS.md)                         | Explains `query matrix` and proof requirements |
| [scripts/schema/001-init.sql](scripts/schema/001-init.sql) | The story table schema                         |

---

## STEP 7 — Record Architecture Decisions

### What happens

When the agent makes a meaningful technical choice that constrains future work,
it records a decision under `docs/decisions/`.

For the todo list, decisions worth recording:

**Decision: Browser + LocalStorage (no backend)**

```
docs/decisions/0001-browser-localstorage.md

Decision: Use browser LocalStorage as the data layer for v1.
Reason: Single-user, no sharing, no backend hosting required for the first
version. No migration path needed for this scope.
Consequence: Multi-user or sync features would require a backend rewrite.
```

**Decision: React + Vite as the frontend stack**

```
docs/decisions/0002-react-vite.md

Decision: React + Vite as the browser surface.
Reason: Fast dev cycle, broad community, familiar pattern.
```

And registered in the durable layer:

```bash
scripts/bin/harness-cli decision add \
  --id 0001 \
  --title "Browser LocalStorage as data layer for v1" \
  --status accepted \
  --doc docs/decisions/0001-browser-localstorage.md

scripts/bin/harness-cli decision add \
  --id 0002 \
  --title "React + Vite as frontend stack" \
  --status accepted \
  --doc docs/decisions/0002-react-vite.md
```

### Why

If you come back in 3 months and ask "why isn't there a backend?", the answer
is in `docs/decisions/0001-browser-localstorage.md`. The decision record
prevents the next agent from re-debating the question or silently choosing
something different.

Architecture decisions are **inheritance documents** for future agents.

### How

Decision files are created from `docs/templates/decision.md`. Each decision has
an ID, title, status, context, decision statement, and consequences.

### Documents involved

| File                                                     | Purpose                         |
| -------------------------------------------------------- | ------------------------------- |
| [docs/decisions/](docs/decisions/)                       | Where all decision records live |
| [docs/templates/decision.md](docs/templates/decision.md) | Decision file template          |

---

## STEP 8 — Implement (code is written here)

### What happens

Only now — after the contract, stories, proof matrix, and decisions are in
place — does the agent write application code. And it works only on the
**selected story**, not the whole todo list at once.

Example: implementing US-001 "Create a task"

**File: `src/domain/task.ts`**

```typescript
export type TaskStatus = "todo" | "done";

export interface Task {
  id: string;
  title: string;
  status: TaskStatus;
  createdAt: string;
}

export function createTask(title: string): Task {
  if (!title.trim()) {
    throw new Error("Task title is required.");
  }
  return {
    id: crypto.randomUUID(),
    title: title.trim(),
    status: "todo",
    createdAt: new Date().toISOString()
  };
}
```

**File: `src/infrastructure/storage.ts`**

```typescript
const KEY = "harness_tasks";

export function loadTasks(): Task[] {
  return JSON.parse(localStorage.getItem(KEY) ?? "[]");
}

export function saveTasks(tasks: Task[]): void {
  localStorage.setItem(KEY, JSON.stringify(tasks));
}
```

**File: `src/interface/TaskForm.tsx`**

```tsx
export function TaskForm({ onAdd }: { onAdd: (task: Task) => void }) {
  const [title, setTitle] = useState("");
  const [error, setError] = useState("");

  function handleSubmit(e: FormEvent) {
    e.preventDefault();
    try {
      onAdd(createTask(title));
      setTitle("");
      setError("");
    } catch (err) {
      setError((err as Error).message);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={title} onChange={(e) => setTitle(e.target.value)} />
      {error && <p>{error}</p>}
      <button type="submit">Add Task</button>
    </form>
  );
}
```

Notice the **layering rule** from `docs/ARCHITECTURE.md` is followed:

- `domain/task.ts` — pure business logic, no framework imports
- `infrastructure/storage.ts` — depends on domain types
- `interface/TaskForm.tsx` — depends on domain and infrastructure

### Why

Implementation is the last step because all earlier steps produce the
**decision boundary**: the agent knows exactly what to build, what proof to
write, and what constraints to respect. Code written after this setup is
narrower, testable, and easier to review than code written immediately after
the raw prompt.

### How

The agent implements the smallest vertical slice for the selected story: the
domain rule, the storage layer, and the UI component that proves acceptance
criterion 1 ("creating a task with a title succeeds").

### Documents involved

| File                                                | Purpose                                  |
| --------------------------------------------------- | ---------------------------------------- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)        | Layering and dependency rules            |
| [docs/stories/US-001-create-task.md](docs/stories/) | Acceptance criteria to implement against |
| [docs/product/tasks.md](docs/product/)              | Product rules to respect                 |

---

## STEP 9 — Validate proof

### What happens

After implementation, the agent runs validation in each layer defined in the
story packet and checks them against the matrix:

**Unit test — `src/domain/task.test.ts`**

```typescript
test("createTask with title succeeds", () => {
  const task = createTask("Buy milk");
  expect(task.title).toBe("Buy milk");
  expect(task.status).toBe("todo");
});

test("createTask without title throws", () => {
  expect(() => createTask("")).toThrow("Task title is required.");
});
```

Run:

```bash
npx vitest run
# All tests passed.
```

**Integration test**: load tasks → add task → save → reload → task exists.

**E2E test**: Playwright or manual smoke — type in the form, click Add, task
appears in the list.

Once proof passes, the agent updates the story in the durable layer:

```bash
scripts/bin/harness-cli story update \
  --id US-001 \
  --status "implemented" \
  --unit "yes" \
  --integration "yes" \
  --e2e "yes" \
  --evidence "vitest + playwright smoke 2026-05-31"
```

Matrix now shows:

```
id      title          status       unit  integ  e2e   plat  evidence
------  -------------  -----------  ----  -----  ----  ----  --------------------
US-001  Create a task  implemented  yes   yes    yes   no    vitest + playwright...
US-002  Mark done      planned      no    no     no    no
US-003  Delete task    planned      no    no     no    no
```

### Why

The matrix entry is only marked `yes` when tests actually ran. The agent cannot
claim "unit tests pass" and mark `unit: yes` without running them. This prevents
false confidence — a common failure mode where an agent generates tests but never
runs them.

### How

Validation follows the ladder defined in `docs/HARNESS.md`:

- `validate:quick` — lint, typecheck, unit tests
- `test:integration` — persistence checks
- `test:e2e` — user-visible flows

### Documents involved

| File                                       | Purpose                                       |
| ------------------------------------------ | --------------------------------------------- |
| Story packet `US-001`                      | Acceptance criteria and validation table      |
| `scripts/bin/harness-cli story update`     | Updates proof status in the matrix            |
| [docs/TEST_MATRIX.md](docs/TEST_MATRIX.md) | Describes the behavior-to-proof control panel |

---

## STEP 10 — Record a Trace

### What happens

After the task is complete, the agent writes a structured execution log —
a **trace** — into the durable layer. This is mandatory for normal-lane work.

```bash
scripts/bin/harness-cli trace \
  --summary "Implemented US-001 create-task with domain rule, LocalStorage, and React form" \
  --intake 1 \
  --story US-001 \
  --agent "claude-code" \
  --outcome "completed" \
  --actions "read intake docs,created product contract,created story packet,implemented domain,implemented storage,implemented form,ran vitest,ran playwright" \
  --read "docs/HARNESS.md,docs/FEATURE_INTAKE.md,docs/ARCHITECTURE.md,docs/product/tasks.md,docs/stories/US-001-create-task.md" \
  --changed "docs/product/tasks.md,docs/product/overview.md,docs/stories/US-001-create-task.md,src/domain/task.ts,src/domain/task.test.ts,src/infrastructure/storage.ts,src/interface/TaskForm.tsx" \
  --friction "No existing E2E setup — had to configure Playwright from scratch; recorded as backlog item for starter E2E template"
```

The CLI prints: `Trace #1 recorded.`

### Why

The trace is the **evidence layer for the next agent**. If another agent picks
up this work tomorrow, it can run:

```bash
scripts/bin/harness-cli query traces
scripts/bin/harness-cli query friction
```

And immediately know: what was done, what files changed, what was hard, and
what was left unresolved. Without this, the next agent starts from scratch,
often re-doing reasoning that was already done.

The `harness_friction` field is particularly important — it captures concrete
obstacles that should become harness improvements.

### How

The trace fields are defined in `docs/TRACE_SPEC.md`. The required depth for a
**normal lane** task is **Standard tier**:

- `task_summary` ✓
- `intake_id` ✓
- `story_id` ✓
- `agent` ✓
- `actions_taken` ✓
- `files_read` ✓
- `files_changed` ✓
- `outcome` ✓
- `harness_friction` ✓ (or explicit `none`)

### Documents involved

| File                                     | Purpose                               |
| ---------------------------------------- | ------------------------------------- |
| [docs/TRACE_SPEC.md](docs/TRACE_SPEC.md) | Field reference and tier requirements |
| `scripts/bin/harness-cli trace`          | Writes the trace to SQLite            |

---

## STEP 11 — Score the Trace

### What happens

The agent runs `score-trace` to mechanically verify the trace meets the
requirement for the lane it was classified under:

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

If the trace had been insufficient (say, missing `files_changed`), the output
would say `BELOW REQUIREMENT` and exit with a non-zero status code — the agent
must fix the trace before the task is considered done.

### Why

This is the automated quality gate. It prevents agents from recording a vague
trace and calling the task done. The score is deterministic: either the required
fields are filled or they are not.

### How

`score-trace` reads the latest trace from the database, checks each tier's
required fields, and compares the achieved tier against the tier required by
the linked intake's risk lane.

### Documents involved

| File                                     | Purpose                                |
| ---------------------------------------- | -------------------------------------- |
| [docs/TRACE_SPEC.md](docs/TRACE_SPEC.md) | Defines what fields each tier requires |
| `scripts/bin/harness-cli score-trace`    | Runs the mechanical check              |

---

## STEP 12 — Harness Delta (improve the harness itself)

### What happens

Every task ends with a question: **did this task reveal anything the harness
should improve?**

In our todo list example, the agent hit friction: "No existing E2E setup —
had to configure Playwright from scratch."

That friction becomes a backlog item:

```bash
scripts/bin/harness-cli backlog add \
  --title "Starter E2E template for browser projects" \
  --while "implementing US-001 todo list" \
  --pain "Playwright config had to be built from scratch; no reusable harness template for browser E2E setup" \
  --suggestion "Add docs/templates/e2e-browser-starter/ with Playwright config and one example test" \
  --predicted "Future browser stories will skip Playwright setup step, saving ~30 min per project"
```

Backlog items are tracked with:

- `--predicted` = the expected benefit (set now)
- `--outcome` = the actual measured result (set when the improvement is made)

This **backlog outcome loop** lets the harness team compare predictions with
reality over time:

```bash
scripts/bin/harness-cli query backlog --open
```

### Why

The harness grows from friction. If the agent just noted "Playwright was annoying"
in a comment and moved on, that knowledge would evaporate. By recording it in
the durable layer with a predicted improvement, the friction becomes actionable
work that any future agent or human can pick up and close.

This is how the harness self-improves: every task leaves the harness slightly
better for the next task.

### Documents involved

| File                                  | Purpose                              |
| ------------------------------------- | ------------------------------------ |
| [docs/HARNESS.md](docs/HARNESS.md)    | Growth rule and backlog outcome loop |
| `scripts/bin/harness-cli backlog add` | Records friction as a backlog item   |

---

## Done Definition

The task is **done** only when all of these are true:

| Check                            | Status                                          |
| -------------------------------- | ----------------------------------------------- |
| The feature is implemented       | ✓ US-001 task creation works                    |
| Relevant docs are current        | ✓ `docs/product/tasks.md` written               |
| Story packet is updated          | ✓ `US-001` status = implemented                 |
| Proof matrix is updated          | ✓ unit/integ/e2e = yes for US-001               |
| Validation commands ran          | ✓ vitest + playwright passed                    |
| Trace recorded                   | ✓ Trace #1, standard tier                       |
| Trace scored                     | ✓ MEETS REQUIREMENT                             |
| Friction recorded                | ✓ Backlog #1: E2E starter template              |
| Final response says what changed | ✓ US-001 implemented, US-002/003 remain planned |

---

## Summary: Why This Matters

| Without harness                    | With harness                               |
| ---------------------------------- | ------------------------------------------ |
| Agent jumps to code immediately    | Agent classifies risk before any code      |
| Risk discovered mid-implementation | Risk named before implementation starts    |
| "Done" is vague                    | "Done" means proof exists in the matrix    |
| Next session starts from scratch   | Next agent reads traces, matrix, decisions |
| Failures hard to attribute         | Friction captured per task, queryable      |
| Architecture choices lost in chat  | Decisions recorded and inherited           |
| Scope creep by default             | Work bounded to selected story             |

The harness does not slow down development. It slows down the _first ten
minutes_ to save hours of confusion, rework, and re-explanation in every
session that follows.
What actually makes the agent follow those steps?
Short answer: AGENTS.md — and nothing else.

There is no code enforcement. No lock, no gate, no error if steps are skipped. The harness is entirely instruction-based. Here is the full chain:

The Chain of Obedience

Claude Code starts
|
v
Claude Code reads AGENTS.md automatically
(it is a known convention file — agents are designed to look for it)
|
v
AGENTS.md says:
"Before work, read:

- docs/HARNESS.md
- docs/FEATURE_INTAKE.md
- docs/ARCHITECTURE.md
- docs/CONTEXT_RULES.md
- scripts/bin/harness-cli query matrix"
  |
  v
  docs/HARNESS.md says:
  "For every task:

1.  Classify with FEATURE_INTAKE.md
2.  Record intake with harness-cli
3.  Locate affected product docs
4.  Check proof status
5.  Work inside the selected lane
6.  Record a trace
    ..."
    |
    v
    The agent follows those steps
    because it was instructed to by the files it just read
    That's the whole mechanism. Instructions inside files, read at startup.

So what stops the agent from skipping steps?
Technically: nothing.

If you do not have AGENTS.md in your repo, or if the agent ignores it, none of the steps happen. The agent just writes code.

What the harness relies on is:

Layer How it works
Convention Claude Code, Codex, and Cursor are all built to look for AGENTS.md / CLAUDE.md before starting work
Instruction clarity HARNESS.md describes the task loop with explicit numbered steps — the clearer the instruction, the more likely the agent follows it
Tool friction The CLI makes the "right path" easier than ignoring it — harness-cli intake is one command, so there is no reason not to run it
Human review A human can run harness-cli query matrix and harness-cli query traces and immediately see if the agent skipped steps
Trace scoring score-trace exits non-zero if the trace is insufficient — if CI runs it, a skipped trace fails the build
Why does Claude Code read AGENTS.md?
Because Anthropic built Claude Code to look for a file called AGENTS.md (or CLAUDE.md) at the root of the repo before doing any work. It is baked into Claude Code's behavior — not into the harness. The harness just exploits that convention by putting its instructions there.

Other agents do the same thing with different file names:

Claude Code → AGENTS.md or CLAUDE.md
Codex → AGENTS.md
Cursor → .cursor/rules
GitHub Copilot → .github/copilot-instructions.md
The harness installer writes to AGENTS.md because that is the widest-coverage entrypoint.

The honest limitation
If an agent is lazy, confused, or operating in a mode where it does not read AGENTS.md first — none of the steps happen. The harness has no enforcement power beyond the quality of its instructions and the convention of the agent reading them.

This is why docs/CONTEXT_RULES.md exists — it tells the agent exactly when to read each file (intake phase, planning phase, implementation phase, trace phase) so it does not have to guess. The more specific the instruction, the harder it is for the agent to drift.

One-line summary
The harness works because Claude Code reads AGENTS.md by convention, AGENTS.md points to HARNESS.md, and HARNESS.md contains a numbered task loop the agent treats as instructions.

It is social contract + convention, not code enforcement. The CLI tools, the scoring, and the queryable database make the steps easy and auditable — but skipping them is always possible. The harness bets that a well-written instruction file, read at the right moment, is enough to make an agent reliable.
