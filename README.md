# harness-lite

A slim Claude Code skill for designing and maintaining multi-agent harnesses (agents plus the skills they use). It keeps the three habits that actually prevent a harness from rotting and drops the rest.

## What it does

Wraps three patterns into one skill:

1. **Audit before you add** — check existing agents/skills for duplicates and overlap before creating new ones, and diff what runs against what is documented to catch drift.
2. **Test the trigger, not just the body** — verify every skill description with should-trigger and should-NOT-trigger (near-miss) query sets so skills actually fire.
3. **Log every change in `CLAUDE.md`** — keep `CLAUDE.md` to a pointer plus a change-log table, nothing that goes stale.

It is model-agnostic (no hardcoded model on generated agents), requires no experimental flags, and uses whatever fan-out orchestration the environment already provides.

## Install

Drop the skill into your skills directory:

```bash
git clone https://github.com/FersaceHernandez/harness-lite.git ~/.claude/skills/harness-lite
```

Claude Code reads `SKILL.md`; `references/trigger-and-audit.md` loads on demand.

## Files

```
harness-lite/
├── SKILL.md                       # the skill: three patterns + build checklist
└── references/
    └── trigger-and-audit.md       # dedup table, drift checklist, near-miss worksheet
```

## Credit

The three patterns are distilled from [revfactory/harness](https://github.com/revfactory/harness), an agent-team factory plugin. This is a slimmed, English, model-agnostic, flag-free rewrite of the parts worth keeping.

## License

MIT
