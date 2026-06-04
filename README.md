# Skill library — shared, forkable skill files

A skill file is the most valuable thing `/plato` produces: the rules a senior person
follows, pulled out of their head and onto disk. On its own it sits on one laptop. This
library is where those files become shared infrastructure — a colleague in the same role
forks a tested baseline instead of starting from a blank page.

## How to use it

1. Find the example closest to your role. They're organised by archetype (the same A–I map
   `/plato` uses, in `tutor/scenarios.md`):

   | Folder | For | Output |
   |---|---|---|
   | `by-archetype/A-investigator/` | due diligence, compliance, case files | cited report |
   | `by-archetype/B-data-analyst/` | comparison reports, RFI reviews | comparison table |
   | `by-archetype/D-knowledge-worker/` | folders of similar documents | structured CSV |
   | `by-archetype/F-creative-house-style/` | content in a house voice | drafted post |
   | `by-archetype/H-outreach-proposal/` | per-customer proposals | one doc per customer |
   | `by-archetype/I-executive-reader/` | board packs, P&L, retainers | one-page brief |

2. Copy that `skill.md` into your own working folder.
3. Adapt the rules to your world. The frontmatter at the top is metadata — keep it current.
4. Push it back so the next person starts from your version, not the generic one. See
   `CONTRIBUTING.md`.

## The metadata header

Every library skill file opens with a small YAML block so the
[Praxis MCP server](https://github.com/TuttoOne/praxis) can index and serve it to a
connected colleague's AI.

```yaml
---
role: BD Analyst
use_case: prospect research memos
archetype: H
data_types: [LinkedIn exports, company filings]
last_updated: 2026-06-04
built_with: plato
---
```

## The idea

The rules live as plain markdown in git. Anyone can fork an expert's skill file, adapt it,
and the difference between their version and the original is a `git diff`. The library is
the connective tissue that turns a collection of private notebooks into a shared way of
working.

## `_index.json`

Auto-generated. Do not hand-edit.
