---
name: harness-lite
description: "Slim agent-harness factory and maintenance kit for Claude Code. Use when (1) building or scaffolding a multi-agent setup, agent team, or orchestration for a project, (2) adding a new agent or skill to an existing automation and you want to avoid duplicating one that already exists, (3) auditing or syncing an existing harness or loop fleet for drift between what runs and what is documented, or (4) writing or fixing a skill description so it triggers reliably. Triggers on: 'build a harness', 'set up an agent team', 'add an agent', 'add a skill', 'audit my agents', 'why isn't this skill triggering', 'check for duplicate agents', 'harness drift'. Wraps three patterns lifted from the harness factory project: dedup/drift audit before adding, should-trigger/should-NOT-trigger description testing, and a CLAUDE.md change-log convention."
---

# Harness Lite

A slim kit for designing and maintaining multi-agent harnesses (agents plus the skills they use) without the bloat. Model-agnostic, no experimental flags, wired to whatever orchestration the host environment already provides.

## Core idea

A harness has two halves that stay separate:
- **Agents** (`.claude/agents/{name}.md`) define *who* does the work: role, principles, input/output contract.
- **Skills** (`.claude/skills/{name}/SKILL.md`) define *how* the work is done: procedure, references, scripts.

A harness is a living system, not a one-shot artifact. Every change is logged so the thing can evolve without silently regressing. This kit codifies the three maintenance habits that matter most.

## Execution notes (read first)

- **Model-agnostic.** Do not hardcode a model on generated agents. Let each agent inherit the session model unless the user asks for a specific tier. High-reasoning work can request a stronger model per call; cheap mechanical stages can request a cheaper one. Never blanket-assign the most expensive model to every agent.
- **Use the orchestration the environment already has.** If a `Workflow` tool or equivalent fan-out primitive exists, prefer it for parallel/pipeline work. Do not require any experimental team flag. Plain background `Agent` dispatch is a fine fallback.
- **No commands.** This kit generates agents and skills only. It never writes `.claude/commands/`.

## Pattern 1: Audit before you add

The most common failure in a growing harness is the same role accumulating under three different names. Before creating any new agent or skill, run the audit.

**When adding an agent or skill:**
1. Read `.claude/agents/` and `.claude/skills/` and list what already exists (name + one-line purpose each).
2. Classify the proposed addition against that list:
   - **Duplicate**: an existing agent/skill already covers this. Reuse it. Stop.
   - **Overlap**: partial coverage. Widen the existing one or split a shared piece out, rather than cloning.
   - **New**: genuinely uncovered. Proceed to create it.
3. Only create files for the **New** case.

**Drift audit (for an existing harness or loop fleet):**
1. List the agent/skill files on disk.
2. List what the orchestrator (or `CLAUDE.md`) *claims* exists.
3. Diff the two. Report every mismatch: orphaned files no longer referenced, references pointing at missing files, agents that run but were never documented.
4. Report the drift to the user before changing anything. Fix one item at a time, logging each (Pattern 3).

See `references/trigger-and-audit.md` for the audit checklist and dedup decision table.

## Pattern 2: Test the trigger, not just the body

A skill's `description` is its only trigger mechanism. A perfect body never runs if the description does not fire. Write descriptions to be assertive about what they cover and the concrete situations that should invoke them, and verify with two query sets.

For any skill description you write or fix:
1. **Should-trigger set (8 to 10 queries):** varied phrasings that must invoke the skill (formal and casual, explicit and implicit, plus follow-up phrasings like "run that again", "update it", "redo just the X part").
2. **Should-NOT-trigger set (8 to 10 queries):** *near-miss* queries that share keywords but belong to a different tool. A near-miss is the test that matters. "Write a fibonacci function" is worthless as a negative case for a PDF skill. "Pull the chart out of this xlsx as a PNG" is a real near-miss (spreadsheet skill vs image-export skill).
3. Read each query and ask honestly whether the description fires. If a should-trigger query misses, widen the description. If a should-NOT query fires, add a boundary clause distinguishing it from the neighbor tool.
4. Check the new description against existing skills for trigger collisions.

See `references/trigger-and-audit.md` for description-writing rules and a near-miss worksheet.

## Pattern 3: Log every change in CLAUDE.md

`CLAUDE.md` loads every session, so it is where a harness announces itself. Keep it to a **pointer plus a change log**, nothing more. The agent list, skill list, and directory layout live in the files themselves and would only go stale here.

Register this block when a harness is created, and append a row on every change:

```markdown
## Harness: {domain}

**Goal:** {one line}

**Trigger:** For {domain} work, use the `{orchestrator-skill}` skill. Simple questions can be answered directly.

**Change log:**
| Date | Change | Target | Reason |
|------|--------|--------|--------|
| 2026-06-23 | Initial build | all | - |
```

Do **not** put agent rosters, skill catalogs, or full directory trees in `CLAUDE.md`. They duplicate the source of truth and rot.

Propose a change-log entry (and an evolution) not only when asked, but when:
- the same feedback shows up twice,
- an agent fails the same way repeatedly,
- the user keeps bypassing the orchestrator to do a step by hand.

## Build checklist

- [ ] Audited existing agents/skills before creating new ones (Pattern 1)
- [ ] Each agent defined as a file in `.claude/agents/`, even for built-in types
- [ ] No model hardcoded across the board; tiers chosen per task only when justified
- [ ] Orchestration uses an existing fan-out primitive, no experimental flag required
- [ ] Every skill description tested with should-trigger and should-NOT-trigger sets (Pattern 2)
- [ ] `CLAUDE.md` carries a harness pointer plus a change-log row for this change (Pattern 3)
- [ ] Nothing written to `.claude/commands/`
