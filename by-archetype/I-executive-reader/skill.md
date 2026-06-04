---
role: Executive / operator / managing partner
use_case: one-page executive brief consolidating retainers, P&L, board pack, pipeline
archetype: I
data_types: [retainer letters, P&L commentary, board pack extracts, partner notes, pipeline snapshots]
last_updated: 2026-06-04
built_with: plato
---

# Skill — one-page executive brief

This file is the rules. The script reads every file in `inputs/`, follows these rules, and writes `exec-brief-latest.md` — one page, every Monday, same shape.

## Rules

1. Output is a one-page exec brief in four sections: where revenue is, what's at risk, what needs a decision, what doesn't.
2. Every claim cites a source filename.
3. Numbers are stated as written — no projections, no extrapolation.
4. "What needs a decision" lists each item with: the decision, the deadline, who owns it.
5. Risks are stated factually, not editorialised.
6. The brief never exceeds one page. Overflow is truncated with a "→ see source" pointer.

## When you change the rules

Edit this file, run the script again, read the brief.
