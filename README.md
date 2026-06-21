# claude-plan-enforcer

A `CLAUDE.md` template that wires a **dual-agent planning gate** into any Claude Code project. Before Claude executes any complex task, a Planner agent writes the plan and a Critic agent must independently approve it. Execution begins only when both agree.

Drop `CLAUDE.md` into your project root and the gate is always-on.

---

## The Problem

Claude's default behavior is to execute immediately. For simple changes, that's the right call. For complex tasks — schema migrations, multi-service refactors, API version changes — immediate execution causes:

- Irreversible operations without a validated rollback path
- Scope creep (fixing things "while I'm in there")
- Missed edge cases a second perspective would catch
- No record of what was planned vs. what was actually done

The planning gate costs one extra round-trip. It prevents multi-hour incident investigations.

---

## How It Works

```
User request
     │
     ▼
Plan Gate (auto-triggered for complex tasks)
     │
     ├─► Planner Agent ──────────────────────────────┐
     │   • Reads codebase                            │
     │   • Maps full scope                           │  Plan Artifact
     │   • Sequences steps                           │
     │   • Flags irreversible ops                    │
     │   • States assumptions                        │
     │                                               ▼
     └─► Critic Agent ◄──────────────────────────────┘
         • Reviews independently
         • Returns APPROVED or REJECTED with objections
              │
              ├─ REJECTED → Planner revises (max 2 cycles)
              │
              └─ APPROVED → Approval record written
                                │
                                ▼
                          Execution begins
                      (only what was approved)
```

---

## Quick Install

```bash
# Copy CLAUDE.md into your project root
curl -O https://raw.githubusercontent.com/yourusername/claude-plan-enforcer/main/CLAUDE.md

# Optional: copy agent definitions (enhances planning quality)
mkdir -p agents
curl -O https://raw.githubusercontent.com/yourusername/claude-plan-enforcer/main/agents/planner.md
curl -O https://raw.githubusercontent.com/yourusername/claude-plan-enforcer/main/agents/critic.md
```

Or clone and copy:

```bash
git clone https://github.com/yourusername/claude-plan-enforcer.git
cp claude-plan-enforcer/CLAUDE.md your-project/
cp -r claude-plan-enforcer/agents your-project/
```

---

## What Triggers the Gate

**Always triggers:**
- 3+ discrete steps
- Changes to more than 2 files
- Keywords: `refactor`, `migrate`, `restructure`, `implement`, `redesign`, `split`, `integrate`
- Schema changes (columns, tables, indexes)
- API contract changes
- Dependency additions or removals

**Never triggers:**
- Single-file edits with isolated scope
- Bug fixes on one known function
- Documentation updates
- Test additions for already-implemented code

---

## The Approval Record

When a plan is approved, the gate writes `.claude/plan-record.md` — an append-only log of every approved plan in the session. This gives you:

- A record of what was planned before execution began
- The Critic's verdict and any revision count
- An audit trail if you need to explain why something was changed

---

## Examples

See the `examples/` directory:

- **[approved-plan-example.md](examples/approved-plan-example.md)** — Rate limiting feature. Planner produces a complete plan, Critic approves on first pass with minor notes.
- **[rejected-plan-example.md](examples/rejected-plan-example.md)** — Column rename. Planner misses phased migration strategy and mobile API impact. Critic rejects with 4 specific objections. Revised plan approved on second pass.

---

## Skipping the Gate

To skip for a single task:
```
Skip the plan gate — [your reason]
```

Claude will proceed immediately and note the bypass in the response. Use sparingly.

---

## Tuning

The gate's trigger conditions are in `CLAUDE.md` under "Plan Gate: When It Fires." Edit that section to match your team's risk tolerance.

To tune Planner behavior: edit `agents/planner.md`.  
To tune Critic strictness: edit `agents/critic.md`. The Critic is deliberately adversarial — if it's blocking too many reasonable plans, check that the Planner is addressing the actual objections rather than repeating itself.

---

## Files

```
CLAUDE.md              — The planning gate (drop into any project)
agents/
  planner.md           — Planner subagent definition
  critic.md            — Critic subagent definition
.claude/
  settings.json        — Recommended permissions (read-only tools auto-allowed)
examples/
  approved-plan-example.md
  rejected-plan-example.md
```

---

## License

MIT
