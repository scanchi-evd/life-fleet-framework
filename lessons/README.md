# {{TEAM_NAME}} shared lessons memory

Shared by every {{TEAM_NAME}} agent. All agents share the same machine, so this folder is one memory.

## Files
- `LESSONS.md`: short, deduplicated rules. One line per rule plus the incident date. **Read this first.**
- `incidents.md`: dated, append-only log: what happened, root cause, fix, lesson, owner, status. An entry here does NOT govern future turns until it is promoted to `LESSONS.md` as a rule with a `scope`.
- `handoffs.md`: open and recently closed handoffs, each with a result-by time.
- `playbook-when-stuck.md`: checklist for a failed tool, a blocked site, or a stall.
- `review-criteria.md`: what Critic checks on a consequential recommendation.
- `value-ledger.md`: setup cost versus verified value, each figure with a source and an as-of time.

## The loop in one paragraph
Before consequential work, read `LESSONS.md`. When stuck, follow `playbook-when-stuck.md`. After a mistake, correction, stall, failed tool, or reviewer MUST FIX, append to `incidents.md` and add or update one rule in `LESSONS.md` in the same turn. The weekly review prunes rules that do not apply anymore, marks replaced rules `[SUPERSEDED by L-XXX]` instead of overwriting them, and checks for conflicting active rules that share a `scope`.

## Writing rules
- Append only to `incidents.md`. Never rewrite another agent's entry; add a follow-up line instead.
- Keep `LESSONS.md` short. One line per rule, imperative voice.
- Times in {{TIMEZONE}} ({{TZ_ABBR}}).
- Never write secrets: no passwords, tokens, PINs, government IDs, or full account or phone numbers.
- Owner = the agent that fixes it. If the fix needs a routine or skill change, the owner is CoS.
- Templates ship with zero entries. Add only real incidents from your own fleet.
