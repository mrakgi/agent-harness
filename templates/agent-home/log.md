# Event log

What happened, by date: harness installation, new projects, decisions, reviews, accepted and rejected recipes. Newest at the bottom.

Format: `YYYY-MM-DD | event`

Only lines below "## Entries" are entries. When searching this log (recipes, reviews, installations), search only there.

Service lines that the harness searches for — keep these words in English, whatever language you talk in (`<…>` are placeholders):

- `<date> | harness installed: source <address>, version <N>, commit <hash>, journal <path>, home <path>, entry <rules file path or "manual">`
- `<date> | harness rolled back: journal <path>[, continues <path>, …], kept: <path> from journal <path> — <why>, … (or "nothing")`
- `<date> | review started: boundary <K>; errors <numbers>; projects <names>`
- `<date> | review finished: <what was done>`
- `<date> | recipe: <English name from the recipes table> — accepted / rejected, occasion: <what>`

## Entries

