# Extensions

Practical ideas to plug into the Life Fleet Framework once the core loop is reliable. Each extension should follow the same rules: read-only by default, explicit approval per action, secrets in a vault, and lean on routines.

## 1. Local home-automation hub
Connect a local hub such as **Home Assistant** so agents can read device states, sensors, and energy use.
- Start with a read-only token and dashboards.
- Put physical commands behind the [smart-home safety gate](setups/smart-home-safety-gate.md).
- Add hub events (door left open, leak sensor) as event wakes instead of polling.

## 2. NFC physical triggers
Place NFC tags around the home (laundry room, pantry, gym bag) that trigger a phone shortcut.
- Example: tap the pantry tag to add an item to a shared shopping list the Home lane reads.
- Example: tap the gym bag tag to log a workout, which the Fitness lane compares with the plan.
- Keep tags as inputs only; a tap should never trigger a physical device command directly.

## 3. Voice briefings
Turn the morning rundown or nightly brief into a short spoken summary.
- Keep it under two minutes; lead with decisions needed.
- Generate audio from the same text brief so there is one source of truth.

## 4. Custom read-only MCP connectors
Wrap a service you use (a notes app, a device API, a local database) in a small MCP server.
- Expose only read tools at first.
- Keep credentials in environment variables; never log them.
- Document each tool's scope on the wiki team-ops page.

## 5. Multi-household shared memory
Share selected wiki pages between households (for example extended family trip planning).
- Separate private and shared folders; never sync secrets or personal records.
- One owner per shared page, with a clear rule for conflicts.

## 6. Usage and cost observability dashboard
Track routine runs, event wakes, and connector calls per agent per week.
- Flag polling routines that usually find nothing.
- Compare usage with verified value in `lessons/value-ledger.md`.

## 7. Subscription and bill-audit playbook
A monthly Home-lane review of recurring payments.
- List each subscription and bill with amount, renewal date, and actual usage.
- Compare with reasonable alternatives, including taxes and fees (all-in totals).
- Respect earlier "keep this" decisions; don't re-suggest cuts the owner declined.
- Every cancellation or switch needs the owner's OK; draft provider emails for review instead of calling.

## 8. Document intake and filing
When a document arrives (receipt, manual, warranty), file it to the right folder, link it from the owning wiki page, and add any deadline to the dashboard.

## 9. Travel readiness checks
Before a trip: weather, documents, packing list from preferences, and calendar conflicts, delivered a few days ahead.

## 10. Reading and learning digest
A weekly Reading-lane digest: progress, notes, and one suggested next read based on stated interests.

## 11. Incident replay drills
Once a month, pick a past incident and check whether the current rules and routine prompts would prevent it. If not, fix the gap.
