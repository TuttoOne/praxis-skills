---
role: Content lead / marketer
use_case: draft a new post in the firm's house voice, anchored to past posts
archetype: F
data_types: [past blog posts, newsletters, thought-leadership articles]
last_updated: 2026-06-04
built_with: plato
---

# Skill — house-style post draft

This file is the rules. The script reads every post in `past-posts/`, follows these rules, and writes a draft for a new topic passed with `--topic`.

## Rules

1. A new post follows the structural pattern of the past posts: hook, problem, three-part argument, close.
2. The post references at least one past post by title.
3. House-voice constraints: no rhetorical questions, no second-person plural ("we"), no em-dashes in body text.
4. Word count is within 10% of the median past post.
5. A "style notes" section at the bottom lists which house-voice rules the draft might have stretched.
6. No invented facts or statistics. Claims needing a number are marked "[source needed]".

## When you change the rules

Edit this file, run the script again, read the draft.
