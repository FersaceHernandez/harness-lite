# Trigger and Audit Reference

Loaded on demand. Covers the dedup decision table (Pattern 1) and the description-writing rules plus near-miss worksheet (Pattern 2).

## Contents
- [Dedup decision table](#dedup-decision-table)
- [Drift audit checklist](#drift-audit-checklist)
- [Description-writing rules](#description-writing-rules)
- [Near-miss worksheet](#near-miss-worksheet)

## Dedup decision table

Run this before creating any new agent or skill.

| Finding | Signal | Action |
|---------|--------|--------|
| Duplicate | An existing agent/skill does the same job, maybe under a different name | Reuse it. Do not create. |
| Overlap | Existing coverage is partial, or two proposed pieces share a sub-task | Widen the existing one, or extract the shared piece into one reusable unit |
| Variant | Same job, different domain/framework only | Keep one agent/skill, push the variant detail into a `references/{variant}.md` |
| New | Nothing on disk covers this | Create it |

Rule of thumb: a name you have to disambiguate ("the *other* researcher agent") is a smell. Merge or rename until each role reads as obviously distinct.

## Drift audit checklist

For an existing harness or a fleet of scheduled loops:

1. Enumerate files: `.claude/agents/*.md`, `.claude/skills/*/SKILL.md`.
2. Enumerate claims: what the orchestrator skill and `CLAUDE.md` say exists.
3. Diff and categorize each mismatch:
   - **Orphan file**: on disk, referenced by nothing. Candidate for deletion or re-wiring.
   - **Dangling reference**: pointed at by orchestrator/`CLAUDE.md`, file missing. Fix the pointer or restore the file.
   - **Undocumented runner**: an agent/skill that executes but never made it into the change log. Backfill a log row.
   - **Stale doc**: `CLAUDE.md` lists rosters/trees that no longer match. Strip them down to the pointer-plus-log form.
4. Report the full diff to the user before editing.
5. Fix one item per change, logging each in the `CLAUDE.md` change-log table.

## Description-writing rules

The `description` is the only thing read at trigger time. Body sections like "When to use this skill" are useless because they load only after the trigger already fired.

- State **what the skill does** and the **concrete situations** that should invoke it, in the description itself.
- Be assertive about coverage. A timid description ("a skill for PDFs") under-fires. Name the operations and the trigger phrases.
- Include **follow-up phrasings**: "run it again", "update the X", "redo just the Y", "based on the last result". Initial-build keywords alone will not catch maintenance requests.
- Add a **boundary clause** wherever a neighbor tool is close, so the near-misses route elsewhere.

Good vs weak:
- Weak: `"A skill that processes PDF documents."`
- Good: `"Read PDFs, extract text and tables, merge, split, rotate, watermark, encrypt, OCR. Use whenever a .pdf is mentioned or a PDF output is requested. Not for converting a page screenshot to an image (use the image skill)."`

## Near-miss worksheet

Fill both columns before shipping a description. Eight to ten each.

```
Skill under test: ________________

SHOULD trigger (must invoke this skill):
1. ...
2. ...
(formal, casual, explicit, implicit, and follow-up phrasings)

SHOULD NOT trigger (shares keywords, belongs to a neighbor tool):
1. ...   -> routes to: ________
2. ...   -> routes to: ________
(only boundary-ambiguous cases; obviously-unrelated queries prove nothing)
```

For each SHOULD that misses: widen the description.
For each SHOULD NOT that fires: add a boundary clause naming the neighbor tool.
Then re-check against every other skill for collisions.
