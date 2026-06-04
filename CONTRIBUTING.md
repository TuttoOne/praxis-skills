# Contributing a skill file

## The checklist

1. **Anonymise.** This library is public. Strip real client names, figures, anything from a
   live engagement.
2. **Put it in the right archetype folder.** Match to the closest archetype (A–I). If
   nothing fits, propose a new one in your PR.
3. **Add the frontmatter:**
   ```yaml
   ---
   role: <your role>
   use_case: <one line: what this produces>
   archetype: <A–I>
   data_types: [<kinds of files it reads>]
   last_updated: <YYYY-MM-DD>
   built_with: plato
   ---
   ```
   Required: `role`, `use_case`, `archetype`, `data_types`, `built_with`.
4. **Keep the body in plain prose.** Rules in English; no code in the skill file.
5. **Open a PR.** One skill file per PR.

## What gets rejected

- Real client data, names, or numbers.
- Missing required frontmatter fields.
