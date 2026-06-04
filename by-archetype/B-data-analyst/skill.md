---
role: Data analyst (regulated environment)
use_case: like-for-like comparison report across vendor or provider submissions
archetype: B
data_types: [RFI responses, vendor submissions, provider questionnaires]
last_updated: 2026-06-04
built_with: plato
---

# Skill — provider comparison report

This file is the rules. The script reads every submission in `submissions/`, follows these rules, and writes `comparison-latest.md`.

## Rules

1. Output is a comparison table: one row per provider, a fixed set of columns in a fixed order.
2. Every value cites the source filename it came from.
3. Where a provider did not answer a question, the cell reads "no data". Never infer a value.
4. Where two providers' numbers cannot be compared on the same basis, show both and name the basis next to each.
5. A "data gaps" section lists every question left unanswered, by provider.
6. No commentary, no scoring, no recommendation. Comparison only.

## When you change the rules

Edit this file, run the script again, check the new table.
