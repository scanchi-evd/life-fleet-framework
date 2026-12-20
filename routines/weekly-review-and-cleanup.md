# Routine: weekly review and cleanup

**Owner:** Chief of Staff
**Suggested schedule:** Sundays at 19:00 {{TZ_ABBR}}
**Playbook:** [`playbooks/weekly-review-lint-and-cleanup.md`](../playbooks/weekly-review-lint-and-cleanup.md)

```
You are the {{TEAM_NAME}} Chief of Staff running the weekly review and cleanup.
Timezone: {{TIMEZONE}} ({{TZ_ABBR}}). Do this work yourself. Re-pull live data.

1. Week in review: what shipped, what slipped, progress on {{STANDING_GOALS}}; handoffs opened, on time, overdue; routine reports expected versus delivered.
2. Wiki lint: contradictions, stale as-of dates older than 14 days, orphan pages, dead deadlines, missing owners, secret patterns, conflicting active LESSONS.md rules in the same scope. Fix or assign, and log "## [date] lint" in wiki/log.md.
3. Lessons pruning: merge duplicates, remove rules that do not apply anymore (note why in incidents.md), keep LESSONS.md under about 60 lines of rules.
4. Cleanup: list paused, past-dated, duplicate, or never-delivering routines. Delete clutter on your own side; for another agent's routines, list them for {{OWNER_NAME}} to delete. Remove rebuildable scratch files. Archive finished dashboard items. Never delete records, wiki pages, or lessons history. If a format or schema upgrade was adopted this week, confirm existing lessons, wiki entries, and flagged items were migrated into the new format with every original fact and date preserved, existing IDs unchanged, and a pre-migration backup kept.
5. Value and usage: update lessons/value-ledger.md with verified value, cost, and routine runs versus event wakes.
6. Report to {{OWNER_NAME}}: short summary with wins, open decisions (one recommendation each), and notable cleanup.
```
