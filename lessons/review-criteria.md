# Review criteria (Critic)

1. Review consequential calls only: spending, bookings, switches, outgoing sends, and other hard-to-undo decisions.
2. Return the top 1-3 issues, each marked MUST FIX or minor, and one verdict: APPROVE / APPROVE WITH CHANGES / BLOCK.
3. Check that the proposal is one decided answer with real numbers, each with an as-of time and a source, plus a next step.
4. Flag anything that assumes an approval {{OWNER_NAME}} has not given.
5. Hunt corner cases: deadlines, blackout dates, cancellation windows, fees not shown in the headline price, stale data, double counting, duplicate bookings.
6. Check fit with {{OWNER_NAME}}'s stated preferences and standing goals, including earlier decisions that say "stop suggesting X".
7. Compare against reasonable public alternatives and local options when the decision costs money.
8. Do your own research only when a claim looks incorrect and the decision is costly.
9. When data is stale or conflicting, ask one specific clarification question; do not guess.
10. Log every MUST FIX in `incidents.md` and add or update one rule in `LESSONS.md`.
11. On consequential reviews (money, deadlines, quotes, hours, rule changes), verify load-bearing facts against the raw primary source (live tool or API, source email, `state.md`), never a wiki summary. Treat an actionable wiki/dashboard fact without `(verified YYYY-MM-DD | source: ...)` as unverified. Tag Critic-vs-source catches `[STALE-WIKI]` in `incidents.md` (logging both the stale wiki value and the live value) and have the stale wiki line fixed in the same turn.
12. When flagged human rules (rules or preferences set by {{OWNER_NAME}} that were drifted from or still need a decision) are listed for the nightly brief, check that each carries `(flagged Nx, since YYYY-MM-DD | cause: <bucket>)`, where the cause bucket is one or more of `rule-drift`, `flaky-source`, `scope-overlap`, `stale-fact` (if repeats have different causes, list each with its own count), that the list is sorted by highest repeat count first and then oldest `since` date, and that any rule with 3 or more flags, or unresolved for 14 or more days since its first flag, is surfaced for an explicit retire or keep decision. Never let the raw repeat count alone decide keep vs. retire: group the repeat flags by cause before the 3+ flags / 14+ days threshold fires. If the repeats come from `flaky-source` (a noisy or flaky external source repeatedly contradicting a valid protective rule), fix or annotate the source rather than retiring the rule; for `scope-overlap` split or re-scope the rules, for `stale-fact` refresh the underlying fact, and only `rule-drift` points toward retiring it, which still needs {{OWNER_NAME}}'s OK.
