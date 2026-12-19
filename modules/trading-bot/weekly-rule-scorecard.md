# Weekly rule scorecard and pruning

Score each trading rule by what it contributed, then prune rules that lose money or add noise. Educational only; not financial advice.

## Why
A rule set grows over time as incidents add rules. Without scoring, nobody knows which rules help. A weekly scorecard makes rules earn their place.

## Process (weekly)
1. Export the week's orders and fills from the broker record and reconcile with `log.md`.
2. Attribute each closed trade to the rule(s) that triggered its entry and exit.
3. Fill in the scorecard.
4. Propose pruning or changes for rules that fail the criteria.
5. Send proposed rule changes through Critic review, then to the owner for approval.
6. Record the new rules version in `rules.md`.

## Scorecard template
Use your trial's own units. Keep figures with an as-of time.

| Rule id | Rule (short) | Times triggered | Closed trades | Wins | Losses | Net result after fees | Avg result per trade | Rule violations | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| R1 | | | | | | | | | keep / watch / prune |
| R2 | | | | | | | | | keep / watch / prune |

**Week summary**
- Trial value start / end (as of ):
- Net result for the week after fees:
- Largest single loss:
- Fills not relayed on time:
- Rules version at start / end:

## Suggested pruning criteria (set your own before the trial starts)
- **Prune candidate:** negative net result after a minimum number of closed trades, or repeated violations.
- **Watch:** too few trades to judge, or mixed results.
- **Keep:** positive net result with no violations and behavior matching the rule's intent.

## Guardrails on scoring
- Judge rules over enough trades; don't prune on one bad trade unless it exposed a safety flaw.
- Separate rule quality from market conditions; note unusual weeks.
- A pruned rule is archived with its scorecard history, not deleted.
- No rule change takes effect without Critic review and the owner's OK.
