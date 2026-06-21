# CLAUDE.md — Dual-Agent Plan Enforcer

This project uses a **dual-agent planning gate**. Before executing any multi-step task, a Planner agent writes an implementation plan and a Critic agent must independently approve it. Execution begins only after both agree.

---

## Plan Gate: When It Fires

The plan gate is **mandatory** for any task that meets one or more of these conditions:

- 3 or more discrete steps required
- Touches more than 2 files
- Involves any of these keywords: `refactor`, `migrate`, `restructure`, `implement`, `redesign`, `extract`, `split`, `add system`, `replace`, `integrate`
- Schema changes (database columns, tables, indexes)
- API contract changes (new endpoints, modified request/response shapes, removed endpoints)
- Configuration changes affecting multiple environments
- Dependency additions or removals

The gate is **not required** for:
- Single-file edits with a clear, isolated change
- Bug fixes scoped to one known function
- Documentation updates
- Renaming a variable or fixing a typo
- Adding a test for an already-implemented function

When uncertain, **trigger the gate**.

---

## Phase 1: Planner

When the plan gate fires, invoke the Planner agent (defined in `agents/planner.md`).

Pass the Planner:
1. The full task description as stated by the user
2. A list of relevant files identified from initial exploration
3. Current codebase context (framework, language, key patterns in scope)

Wait for the Planner to return a **Plan Artifact** with this structure:

```
PLAN ARTIFACT
=============
Task: [title]
Risk Level: LOW | MEDIUM | HIGH
Complexity: SIMPLE | MODERATE | COMPLEX
Estimated Steps: [n]

Scope
  Files to be created: [list or none]
  Files to be modified: [list]
  Files to be deleted: [list or none]
  External systems affected: [list or none]

Steps
  1. [Action] — [files] — Reversible: YES/NO
  2. [Action] — [files] — Reversible: YES/NO
  ...

Irreversible Operations
  [List any step that cannot be easily undone, with data loss risk]

Open Questions
  [Anything that needs user confirmation before execution can begin]

Assumptions
  [What the Planner assumed that isn't stated explicitly in the task]
```

---

## Phase 2: Critic

After the Planner returns the Plan Artifact, invoke the Critic agent (defined in `agents/critic.md`).

Pass the Critic:
1. The original user task description (verbatim — not your interpretation)
2. The complete Plan Artifact from the Planner (verbatim)

The Critic evaluates independently. Do **not** summarize, paraphrase, or editorialize.

The Critic returns one of:
- `APPROVED` — with optional notes
- `REJECTED` — with specific, numbered objections that must be addressed

**If REJECTED:**
1. Return the Critic's objections to the Planner
2. Planner revises the plan to address each objection
3. Critic reviews the revised plan
4. If rejected a second time: STOP. Present both the plan and objections to the user and ask how to proceed. Do not attempt a third revision autonomously.

---

## Phase 3: Approval Record

When the Critic returns `APPROVED`, write the approval record before executing:

**File: `.claude/plan-record.md`**

```markdown
## Plan Approved

Timestamp: [ISO 8601]
Task: [title from plan artifact]
Risk Level: [from plan artifact]
Critic verdict: APPROVED [with notes if any]
Revisions: [0 | 1]

### Approved Steps
[Copy the exact step list from the approved plan artifact]

### Scope
[Copy scope section]
```

This record is **append-only**. Do not modify a previous entry. Each approved plan adds a new `## Plan Approved` section.

---

## Phase 4: Execution

Execute only what is in the approved plan. Follow the steps in order.

**Mid-execution rules:**
- If a step reveals something the plan didn't anticipate (a file that doesn't exist, an API that behaves differently, a dependency not listed), **STOP**
- Report what you found, explain the deviation, and ask whether to: (a) update the plan and re-run through the gate, or (b) proceed with a stated deviation
- Do not add scope during execution, even if something adjacent seems helpful
- Do not skip steps

---

## Why This Exists

Claude's default behavior is to execute immediately. For simple tasks, that's correct. For complex tasks — migrations, refactors, multi-file features — immediate execution causes:

- Irreversible operations without a clear rollback path
- Scope creep (fixing things "while I'm in there")
- No shared understanding of what was planned vs. what was done
- Missed edge cases that a second perspective would catch

The dual-agent gate costs one extra round-trip. It prevents multi-hour incident investigations.

---

## Disabling the Gate

To skip the gate for a single task (use sparingly):
> "Skip the plan gate — [reason]"

Claude will proceed immediately but will note in the response that the gate was bypassed and why.

To disable permanently: remove or modify this CLAUDE.md. The gate only runs when this file is present.
