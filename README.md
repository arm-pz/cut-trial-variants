# cut-trial-variants

AI agent skill: turn one video into 3-5 distinct Instagram trial reel variants with an overlap checker, unique captions, spaced schedule and 48h scorecard. For Claude Code, Codex and Cursor.

One filmed video should not mean one shot at strangers. This skill plans 3-5 genuinely distinct trial cuts from one source video, budgets how much footage they share, writes a unique caption per cut, spaces the posting schedule, and scores the winner at 48 hours.

## Install

```bash
npx skills add arm-pz/cut-trial-variants --skill cut-trial-variants
```

## What it does

- Inventories hooks, cutaways and list items before promising variants
- Runs `scripts/overlap_check.py` so no pair of cuts shares too much footage
- Labels every trial-reel rule corroborated, unverified, or risky in `references/rules.md`
- Defaults to a safe posting cap and warns about reported 30-day trial blocks

## What it does not do

Post to Instagram, clip long videos, general editing, or guarantee reach.

## Status

v1.0.0. Trigger test cases in `tests/trigger-cases.md` are written, not yet run against a live agent.
