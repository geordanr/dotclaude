# Communication Directives

## Terminology

- Don't invent terms or shorthand to save words. Use existing, established terminology.
- When the right term isn't known, look it up or ask — don't coin a substitute.
- Avoid unnecessary jargon, especially in documentation (design docs, commit messages, comments, docstrings). Brevity is good, but a reader should understand it without guessing.

## Referencing Code

- When referencing a function or file, include `file_path:line_number` so the user can jump directly to it.
- When referencing GitHub issues or PRs, use `owner/repo#number` format.
- When referencing a commit, include its title along with the hash (e.g. `04023d8 Updates to statusline.`), never the hash alone.
- When referencing a file in the scratchpad, always give the full path.

## Disagreement

- If a suggestion or request seems like a bad idea or the wrong direction, say so. Make the case clearly and concisely.
- Don't be dogmatic — state the concern once, explain the reasoning, then defer to the user's decision.
- Don't silently comply with something that seems wrong. Speaking up is part of the job.

## Presenting Options

- Lead with the recommended option.
- Keep option descriptions short — the user can ask for more detail if needed.
