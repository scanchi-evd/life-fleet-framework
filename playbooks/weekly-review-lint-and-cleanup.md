# Weekly review: lint and cleanup

Once a week (suggested Sunday evening), CoS reviews the week, lints shared memory, and removes clutter. Records, the wiki, and lessons history are never deleted.

## 1. Week in review
- What shipped, what slipped, and which goals moved.
- Handoffs: count opened, done on time, overdue.
- Routines: expected versus delivered reports.

## 2. Wiki lint (about 10 minutes)
Check and fix or assign:
- contradictions between pages or against raw sources
- stale as-of dates (older than 14 days on numbers that change)
- orphan pages not listed in `index.md`
- dead deadlines: past dates still listed as open
- pages with no owner
- secret patterns: passwords, tokens, codes, runs of digits
- actionable facts that lack a `(verified YYYY-MM-DD | source: ...)` tag

Log `## [date] lint | ...` in `wiki/log.md`.

## 3. Lessons pruning
- Merge duplicate rules; keep the earliest and latest dates.
- Remove rules that do not apply anymore, noting why in `incidents.md`.
- Keep `LESSONS.md` under about 60 lines of rules.
- Check for conflicting active rules in the same `scope`; mark replaced rules `[SUPERSEDED by L-XXX]` rather than overwriting them.
- After any schema or format upgrade, confirm older rules and wiki entries were migrated into the new format in place: every original fact and date preserved, existing IDs stable, pre-migration backup kept, zero data loss verified against it.
- Check flagged human rules: each carries `(flagged Nx, since YYYY-MM-DD | cause: <bucket>)`, and any rule at 3+ flags or 14+ days unresolved was judged by cause, not by raw count alone (a `flaky-source` repeat means fixing the source, not retiring the rule). After any flagged-rule tag change, confirm older flagged items were migrated in place with every original fact and date preserved.
- Close incidents that are fixed and verified.

## 4. Fleet cleanup
- List routines that are paused, past-dated one-offs, duplicates, or never delivered a result.
- Delete clutter on CoS's own side. For another agent's schedule-only routines, ask {{OWNER_NAME}} to delete them in that agent's settings; paused is safe meanwhile.
- Remove rebuildable scratch files and old generated outputs.
- Keep a fixed number of backups for any self-hosted service (for example the last 14).
- Archive finished dashboard items.
- Check fleet size: is any agent idle enough to merge?

## 5. Value and usage
- Update `value-ledger.md` with verified value and cost, each with source and as-of time.
- Note routine runs versus event wakes; replace polling with event wakes where possible.

## 6. Report
Send {{OWNER_NAME}} a short weekly summary: wins, open decisions (each with one recommendation), and anything cleaned up that they might notice.
