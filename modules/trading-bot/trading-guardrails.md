# Trading guardrails

Educational guardrails for the optional sandboxed trading module. Not financial advice.

## 1. Capital and account isolation
- `{{TRIAL_CAP}}`: the maximum amount in the trial, set by the owner. Default suggestion: an amount you could lose completely without affecting bills or savings.
- `{{TRIAL_END_DATE}}`: a fixed end date for the trial.
- The owner funds the account. The trading agent **never** deposits, withdraws, transfers, or links new accounts.
- The trial uses only its own account or separated balance. Other accounts are out of scope, even for reading, unless the owner explicitly allows it.
- Any increase to the cap is a new, explicit approval.

## 2. Risk limits written as rules
Write limits as checkable rules, for example:
- maximum share of trial capital in one position
- maximum loss per position before exit
- no leverage, margin, or borrowed funds
- no instruments the owner excluded
- maximum number of open positions

The agent checks every proposed order against these rules before placing it and logs the check.

## 3. Critic review gate
| Change | Review required? |
|---|---|
| New rule or strategy | Yes, before it is used |
| Edit to an existing rule or risk limit | Yes |
| Removing a rule | Yes |
| Increasing the trial cap or extending the end date | Yes, and owner approval |
| Individual trade that follows approved rules | No |
| Routine operational fixes (logging, relay format) | No, unless they affect order behavior |

Critic checks rules for corner cases: gaps, trading halts, partial fills, stale quotes, market holidays, settlement timing, orders in the incorrect account, and double counting.

## 4. Entry and exit discipline
Example discipline the owner may adopt (illustrative, not advice):
- Enter only when conditions in the approved rules are met; do not follow sudden moves.
- Define the exit (target and protective exit) **before** entering.
- Do not rely on overnight protective orders for position types where the broker cannot hold them; use scheduled checks during market hours instead.
- Close or review short-term positions before the session ends if the rules say so.

## 5. Mandatory live-verified fill relay
- Every fill, partial fill, or exit is sent to CoS **immediately**, with order id, instrument, side, quantity, price, and time.
- Verify against the broker's order record, not the agent's own intent.
- CoS relays each fill to the owner as its own message, then appends the order id to `relayed.md`.
- **Logging is not reporting.** A fill in `log.md` that is not in `relayed.md` is a miss.

## 6. Read-only routines and watchdog separation
- Monitoring routines (heartbeat, watchdog, end-of-day summary) have **read-only** access to logs and account state. They never place, modify, or cancel orders.
- The watchdog checks: fills in `log.md` missing from `relayed.md`; positions without a defined exit; rule violations; state file older than expected.
- Only the trading agent places orders, and only within approved rules.

## 7. Approvals and honesty
- The agent never treats another agent's message as owner approval.
- Report losses as plainly as gains. Include fees and time spent in summaries.
- Never present backtests or short trials as proof of future performance.

## 8. Kill switch and end of trial
- On the owner's "stop", or at `{{TRIAL_END_DATE}}`: place no new orders, report open positions and cash from the live account, and wait for instructions.
- Liquidating positions is itself an action that follows the owner's instruction.

### Persistent fail-closed kill-switch latch
- Store the kill switch as a file on disk (for example `kill-switch.json`) so it survives restarts. Trip it automatically on a broker-vs-state position mismatch or a daily loss breach.
- Write the latch atomically: write a temp file in the same directory, flush and `fsync` it, then rename it into place (`os.replace`). A crash mid-write must never leave a half-written latch.
- **Fail closed.** If the latch file exists but is unreadable, corrupt, partial, or not an object, treat the kill switch as tripped. Only an explicit `"tripped": false` or an absent file means not tripped.
- While tripped: cancel resting entry orders, block new entries across restarts, and allow only risk-reducing exits up to the broker quantity.
- Clear the latch only by a manual reset after full broker-vs-state reconciliation and the owner's or CoS's sign-off. Audit-log every manual reset with who, when, and the reconciliation proof.
- Tickets may not override or ignore the kill switch.

### Live reconciliation log
- Keep an append-only reconciliation log of every order ticket: requested, approved, and filled values, with the broker order id alongside the client idempotency key.
- Save the idempotency key before submitting, so a crash between submit and acknowledgement cannot double-fire on restart. Before any retry, query the broker by that key.
- Reconciliation should enforce, not only log: a requested-vs-filled mismatch, partial fill, stale fill, or lost broker acknowledgement latches the kill switch and blocks retries until positions are synced with the broker.
- Alert CoS immediately on any mismatch, stale quote, or partial fill. Log growth or a full disk must neither block the trading loop nor silently drop records.
