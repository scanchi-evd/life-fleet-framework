# Optional module: sandboxed trading bot (educational)

An optional module that shows how to run an automated trading **experiment** inside the Life Fleet Framework without letting it put real money, the rest of the fleet, or the owner at risk.

> Add this only after the core fleet is reliable. Most people should skip it.

## Disclaimer
This module is educational material about agent architecture and operational guardrails. It is **not financial, investment, tax, or legal advice**, and it is not a recommendation to trade any security or to use any broker. Automated trading can lose money quickly. You are solely responsible for any account, order, and outcome. Check your broker's terms, local regulations, and tax rules before doing anything. Past or simulated results do not predict future results.

## Goals
- Learn how an agent behaves under written rules, with a **small, capped amount of capital** you can afford to lose entirely.
- Measure whether the rules work, using a weekly scorecard, and prune rules that don't.
- Keep the experiment isolated from household finances and from other agents' work.

## Architecture
```mermaid
flowchart TB
    O(["Owner"])
    CoS["Chief of Staff<br/>relays fills, enforces approvals"]
    TB["Trading agent<br/>sandboxed trial account only"]
    CR["Critic<br/>reviews rule and strategy changes"]
    BR[("Broker API<br/>trial account, capped funds")]
    LOG[("Trial log + state")]
    WD["Watchdog routine<br/>read-only checks"]
    SC["Weekly rule scorecard"]

    O <--> CoS
    CoS <--> TB
    TB -- "proposed rule change" --> CoS
    CoS -- "review request" --> CR
    CR -- "verdict" --> CoS
    TB -- "orders within approved rules" --> BR
    BR -- "fills" --> TB
    TB -- "every fill, immediately" --> CoS
    TB --- LOG
    WD -. "reads only" .-> LOG
    WD -. "missing relay?" .-> CoS
    LOG --> SC
    SC --> CoS
```

## Core guardrails (summary)
1. **Small-capital trial cap.** The owner funds the trial account personally, up to a cap they set. The trading agent never deposits, withdraws, or transfers funds.
2. **Sandboxed account.** Use a separate account or clearly separated sub-balance. Never touch other accounts.
3. **Critic reviews rule and strategy changes.** Individual trades that follow already approved rules skip review.
4. **Live-verified fill relay.** Every fill is reported to CoS immediately with its order id, verified against the broker record, and CoS relays it to the owner as its own message.
5. **Read-only routines and watchdog separation.** Monitoring routines only read; they never place or cancel orders.
6. **Weekly P&L rule scorecard and pruning.** Each rule is scored by its contribution; rules that lose or add noise are proposed for removal, with the owner's OK.
7. **Kill switch.** The owner can stop the experiment at any time; the agent then places no new orders and reports open positions.

Details: [trading-guardrails.md](trading-guardrails.md). Scorecard: [weekly-rule-scorecard.md](weekly-rule-scorecard.md).

## Files for the trial
```
/workspace/{{TEAM_NAME}}-trading-trial/
  state.md      current positions, cash, rules version (as-of times)
  log.md        every decision, order, fill, and rule change
  relayed.md    order ids already relayed to the owner
  rules.md      current approved rules with version and approval date
  scorecard.md  weekly rule scorecard
```

## Trial lifecycle
1. **Propose:** CoS drafts the trial plan (cap, duration, rules, risk limits) and gets Critic review.
2. **Approve:** the owner approves the plan and funds the trial account personally.
3. **Run:** the agent trades only within approved rules; every fill is relayed.
4. **Review weekly:** scorecard and pruning proposals.
5. **End:** at the trial end date, stop, summarize results honestly (including costs and time spent), and let the owner decide what happens next. Any increase in capital is a new approval.
