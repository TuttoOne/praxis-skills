---
role: Due-diligence investigator
use_case: integrity due-diligence report on a subject from a folder of source documents
archetype: A
data_types: [Companies House filings, court judgments, press articles, Land Registry records, sanctions screens, field notes]
last_updated: 2026-06-04
built_with: plato
---

# Skill — integrity due-diligence report

This file is the rules. The script reads every file in `documents/`, follows these rules, and writes `report-latest.md` plus a timestamped copy.

## Rules

1. The report has eight sections, in this order: subject profile, corporate structure, litigation history, sanctions & PEP, property & assets, media footprint, associates & addresses, evidence gaps.
2. Every claim cites the source filename it came from.
3. Sources are classified as primary (Companies House, court, Land Registry) or reported (press, social). The classification is stated next to the citation.
4. Two parties sharing an address are not described as associates unless a source documents the relationship.
5. The report does not infer criminal conduct. It states facts and cites them.
6. The Evidence Gaps section is never empty. If nothing is missing, that itself is recorded as a finding.

## When you change the rules

Edit this file, run the script again, check the new report.
