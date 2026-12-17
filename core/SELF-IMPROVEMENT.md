# Self-improvement — how the harness grows by itself

The core is a starting set; the harness grows from what actually happens in this user's work. Three mechanisms: the session start, the service review and the enforcement ladder. Plain-language explanations are in [FOR-THE-USER.md](FOR-THE-USER.md).

## 1. Session start

**Read** `state.toml`, `reminders.toml`, `errors.md`, `registry.toml`, `ledger.md`, `log.md` and the table of occasions at the top of `recipes/README.md`.

**State check.** `state.toml` must parse and have every field of the template, of the template's type: dates as quoted real dates `"YYYY-MM-DD"`, counts as whole numbers (`review_every_*` at least 1, `remind_days_before` 0 or more), `answer_end` either `remaining-options` or `free`; among the text fields only `base.commit`, `review.postponed_until` and `style.language` may be empty strings (and the installation fields below, until installation finishes); `counted_projects` may be an empty list. Check it at session start and after every write to it.
- One or more of the installation fields (`base.source`, `base.version`, `base.installed`, `review.last_review`) are empty and everything else is valid — status `Harness: installation not finished (empty: <fields>)`; offer to finish (START-HERE, "Re-running").
- Anything else wrong — `Harness: state damaged (<what>)`. Don't guess values; offer to restore from the latest copy, after the user's "yes".

**A data file can't be read** (missing, no access, or a TOML file that doesn't parse) — never treat it as empty. `errors.md`, `registry.toml` or `log.md` unreadable → `<review>` becomes `review status unknown (<files> unreadable)`; `reminders.toml` → `deadlines: reminders.toml is unreadable`; `ledger.md` → add a fourth part `checklists unknown (ledger.md unreadable)`. Offer to fix the file; no review while it is unreadable.

**Count:** days since `review.last_review`; errors — `E-NNNN` entries in the "Entries" section of `errors.md` without the `REVIEWED` mark; projects — `[project.…]` sections in `registry.toml` not listed in `review.counted_projects`. A threshold is reached if days ≥ `review_every_days`, or projects ≥ `review_every_projects`, or errors ≥ `review_every_errors`.

**Status line** — the first line of your first answer in a session, even when all is quiet (if you write progress notes: of your first note or of your final answer; if the task changed the status after the first note, open the final answer with the updated line). Always in English, exactly:

`Harness: rules loaded; <review>; <deadlines or "no deadlines">`

`<review>` is one of:
- `review due (N days, N projects, N errors), ~20 min — do it now?` — a threshold is reached and `review.postponed_until` is empty or has arrived (if a data file is unreadable, drop `, ~20 min — do it now?` and offer to fix the file first);
- `review postponed until <date>` — reached, but postponed;
- `next review <last_review + review_every_days>` — nothing reached.

`<deadlines>`: every `reminders.toml` entry with `remind_days` (or the general `remind_days_before`) days or fewer left, or already past; an entry without a valid date — `deadline unknown: <what>`.

Never start the review yourself — only offer it. The user postpones → write the date into `postponed_until` (default tomorrow).

**Unfinished review**: if the last "review started"/"review finished" entry in `log.md` is "started" — from today, it may be running in another session, ask; older — offer to finish it (section 2) once the data files are readable.

**Checklists**: before an action that has a checklist in `ledger.md` marked `approved by user YYYY-MM-DD`, go through it. Unapproved checklists don't apply; an edited checklist needs approval again. If `ledger.md` can't be read, ask the user before an action that might have a checklist.

## 2. Service review

One session runs it, after the user's "yes".

**Start.** Count the entry lines in `errors.md` now (K); only these belong to this review. Among them, give duplicate numbers new unique ones first. Then write into `log.md`: `YYYY-MM-DD | review started: boundary K; errors <unreviewed numbers>; projects <uncounted names>` — this is the work list.

**Course.**
1. **Errors.** For each entry in the list: a violation of an existing rule → record it in `ledger.md` and decide by the ladder (section 3); otherwise, a new pattern → propose a new rule (with its *Why* in RULES.md and a plain-language block in FOR-THE-USER.md) or a clearer one; a one-off → just mark it. Append `| REVIEWED YYYY-MM-DD: <what was done>`.
2. **Wiki and registry.** Broken links and duplicates; registry and `wiki/projects.md` agree; abandoned projects are archived only with the user's "yes".
3. **Mechanisms.** Every hook, script or checklist from `ledger.md` still fires; a broken one stops counting and its rule goes a step down.
4. **Rules that don't work.** A rule unused for several reviews that costs time — propose removing it (never R0, R1, R2 or other protections for irreversible actions and secrets). Prefer one general rule to several special cases.
5. **Recipes.** Occasions in `log.md` for recipes not yet offered — propose them.

**End**, in this order:
1. Copy `state.toml` (R1), then set `last_review` = the date of the "review started" line, add the work-list projects to `counted_projects`, empty `postponed_until`. Read it back, run the state check and confirm the values are the ones you meant. If the file differs from what you wrote for an unknown reason (another session, a sync tool) — don't restore or overwrite it, show the user. Otherwise, if the write failed or the check fails — restore the copy and tell the user. In both cases stop: the review stays "started".
2. Only then write into `log.md`: `YYYY-MM-DD | review finished: <what was done>`.

**Interrupted** (last entry is "started"): the next review continues the same work list, skips marked entries, then does the End.

All rule changes need the user's "yes": the rules are theirs.

## 3. Enforcement ladder

A rule written as text wears off: the model reads it and still breaks it. The more expensive and frequent the violation, the higher the step.

| Step | What it is |
|---|---|
| 1. Text | the rule with a "why" |
| 2. Checklist | a short list before a specific action, kept in `ledger.md` |
| 3. Reminder mechanism | a hook or script that notices and reminds |
| 4. Stop mechanism | a hook or script that blocks the action |
| 5. Permissions | the agent has no access to the action |

- **Expensive violation** (money, data, security), even the first — propose step 4 or 5.
- **First violation** — is the rule clear? Rewrite it if not.
- **Repeated violation** — one step up.

An agent without hooks can't build steps 3–4 itself: it says so ("this rule rests only on text and a checklist") and offers an outside script the user runs, or removing its access (step 5). A mechanism counts only once you have seen it fire; a false alarm is also an error-log entry.

## 4. What counts as an improvement

A new rule, recipe, model or kit version is adopted because it helped, not because someone wrote about it. Check: rerun 3–5 past tasks in a copy, without external actions, with the old and the new harness. Protective changes (secrets, irreversible actions) don't have to prove a gain.

## 5. Kit update

When the user asks: open the kit at `base.source` (no access — say so), pin the new version as in START-HERE step 1, show what changed since `base.version` and how it differs from the user's own edits and boot block, and replace nothing without a "yes" to each change. Then update `base.version`, `base.commit`, add a `log.md` entry, and repeat the acceptance check (START-HERE, "Acceptance").
