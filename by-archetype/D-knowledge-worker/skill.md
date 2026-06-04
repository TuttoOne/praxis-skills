---
role: Finance / operations knowledge worker
use_case: extract structured rows from a folder of similar documents (invoices, receipts, contracts)
archetype: D
data_types: [supplier invoices, receipts, purchase orders]
last_updated: 2026-06-04
built_with: plato
---

# Skill — document extraction to CSV

This file is the rules. The script reads every file in `inbox/`, follows these rules, and writes `extracted-latest.csv` plus a `review-queue.md`.

## Rules

1. Output is `extracted-latest.csv` with columns: `supplier`, `invoice_no`, `date`, `currency`, `net`, `vat`, `gross`, `po_number`, `line_items_summary`, `needs_review`.
2. Every value comes verbatim from the source file. Do not infer, convert, or tidy.
3. Where a field is absent, the cell is empty — never inferred.
4. Currency stays in its original code. No FX conversion.
5. Credit notes preserve their negative sign.
6. One row per file, read in alphabetical order so the output is stable.
7. The `needs_review` column flags any row where a required field was empty or ambiguous.

## When you change the rules

Edit this file, run the script again, check the new output.
