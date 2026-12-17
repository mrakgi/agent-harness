# Boot block

This text goes into the agent's rules file (the one read at the start of every session), between the markers. `<HOME>` is replaced with the absolute path to the harness home, for example `/home/<username>/agent-home` or `C:/Users/<username>/agent-home` (forward slashes).

If the agent has no rules file, the user pastes the same text between the markers as the first message of every session. The installer gives it to the user with the path already filled in.

```
<!-- agent-harness:begin -->
## Agent harness

Harness home: <HOME>

At the start of every session, before working on the task:
1. Read <HOME>/core/RULES.md — these are the rules in force. They always apply.
2. Carry out section 1 "Session start" of <HOME>/core/SELF-IMPROVEMENT.md: check the state, read the deadlines, error log, registry, checklists and the table of recipe occasions at the top of <HOME>/recipes/README.md; the first line of your first answer is the harness status line, in the exact words of that section (for example `Harness: rules loaded; next review 2026-12-23; no deadlines`) — even when the task is a big one. If you write short progress notes while you work, the line opens either your first note or your final answer; if it opened the first note and the task then changed the status, open the final answer with the updated line too.
3. When you see a recipe's occasion — open that recipe in <HOME>/recipes/README.md, check <HOME>/log.md, and propose it.

Explain rules, recipes and proposals to the user in plain words, as described at the top of <HOME>/core/RULES.md ("How to explain things to the user"). Ready explanations of each rule and of the self-improvement mechanisms (session start, review, enforcement ladder) are in <HOME>/core/FOR-THE-USER.md — open it only when you explain; it is not needed at session start.

Removing the harness — all of it, or this block from one rules file — is a rollback, not an edit: follow "Rollback" in START-HERE.md of the kit named in <HOME>/state.toml (`base.source`), with the installation journals in <HOME>/backups/. Never cut the block out by hand. If the kit can't be found, tell the user and ask where it is.

If RULES.md, SELF-IMPROVEMENT.md or state.toml can't be read — make the first line of your answer: "Harness: rules not loaded, <what could not be read>". If only FOR-THE-USER.md or recipes/README.md can't be read, the rules are still loaded: say which file is missing when you need it.
<!-- agent-harness:end -->
```
