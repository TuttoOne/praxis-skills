---
role: Business development / sales
use_case: generate one tailored proposal per customer from a folder plus a shared knowledge base
archetype: H
data_types: [customer briefs, account notes, shared knowledge base]
last_updated: 2026-06-04
built_with: plato
---

# Skill — per-customer proposal generation

This file is the rules. The script reads every file in `customers/` and the shared `knowledge-base.txt`, follows these rules, and writes one `proposal-<customer>.md` per customer.

## Rules

1. One proposal per customer file, in a fixed five-section format: situation, what we understand, what we propose, what it costs, next step.
2. Every customer-specific claim cites the customer filename. Every market claim cites the knowledge base.
3. No invented numbers. Only figures present in the source files appear in the proposal.
4. The subject line follows a fixed pattern and never asks a question.
5. The "next step" section names a specific action with a date, not a request to chat.

## When you change the rules

Edit this file, run the script again, read one proposal.
