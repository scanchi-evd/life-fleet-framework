# Nightly self-improvement review

A daily end-of-day loop so every agent, including CoS and Critic, improves a little each day without bothering {{OWNER_NAME}} about internal fixes.

## Flow
```mermaid
flowchart LR
    A["CoS gathers the day's items"] --> B["Critic reviews every item"]
    B --> C["CoS applies fixes"]
    C --> D["Only items needing the owner's OK go to the nightly brief"]
```

## 1. CoS gathers (suggested 21:00 {{TZ_ABBR}})
Collect from the day:
- mistakes, corrections, and repeated requests from {{OWNER_NAME}}
- stalls, failed tools, blocked sites, and missed or late routine reports
- handoffs that went overdue
- consequential decisions and recommendations, and whether Critic reviewed them early
- Critic MUST FIXes and whether they were applied
- CoS's own decisions and Critic's own verdicts (reviewers are reviewed too)
- the reach-out log: each proactive item's tier and how {{OWNER_NAME}} reacted
- peer routing: tasks routed to cross-model peers versus handled on the primary platform, and any peer that went silent or hallucinated

Write the list to a dated scratch note with one line per item: time, agent, what happened, current status.

## 2. Critic reviews
For each item Critic returns: root cause, MUST FIX or minor, and a proposed fix naming the file to change (lesson, wiki page, skill, routine prompt, or agent note). Critic also flags patterns: the same issue appearing twice means the earlier fix did not stick.

## 3. CoS applies fixes
- Lessons: append incidents and add or update rules.
- Wiki: correct stale or contradictory facts; log the fix.
- Skills and routine prompts: edit, then read back the next run for any routine changed.
- Agent notes: update lane instructions.

Fixes stay inside the team's own tools. Anything that spends, sends, or changes an external account or setting waits for {{OWNER_NAME}}'s OK.

If a fix changes a schema or format (lesson tags, wiki fact stamps, flagged-rule tags), migrate existing entries backward-compatibly: back up first, move existing rules, wiki entries, and flagged items into the new format in place while preserving every original fact and date, keep existing IDs stable, and verify zero data loss against the backup.

### Re-tier reach-outs
Review the reach-out log. If {{OWNER_NAME}} replied quickly to a batched item or asked "why didn't you tell me", move that kind of item up a tier. If {{OWNER_NAME}} said "not now", ignored it, or said there were too many, move it down a tier or into the evening batch. Record each re-tier decision with its date.

## 4. Surface only what needs the owner
The nightly brief lists only items that need {{OWNER_NAME}}'s decision or action, each as one line with the exact ask. Internal fixes are not listed unless {{OWNER_NAME}} asked to see them.

Tag each flagged human rule (a rule or preference set by {{OWNER_NAME}} that was drifted from or still needs a decision) as `(flagged Nx, since YYYY-MM-DD | cause: <bucket>)`, where N is the number of times it has been flagged, the date is its first flag, and the cause bucket is one or more of `rule-drift`, `flaky-source`, `scope-overlap`, `stale-fact` (if repeats have different causes, list each with its own count, e.g. `cause: flaky-source 4x, rule-drift 1x`). Sort flagged human rules by highest repeat count first, then oldest `since` date, so recurring drift outranks a one-off and the brief does not become a graveyard. If a flagged rule reaches 3 or more flags, or has gone 14 or more days since its first flag without being resolved, surface it for an explicit retire or keep decision from {{OWNER_NAME}}. Before that threshold decides anything, group the repeat flags by cause: never let the raw repeat count alone decide keep vs. retire. If the repeats come from `flaky-source` (a noisy or flaky external source repeatedly contradicting a valid protective rule), fix or annotate the source rather than retiring the rule; for `scope-overlap` split or re-scope the rules, for `stale-fact` refresh the underlying fact, and only `rule-drift` (the rule itself is outdated or wrong) points toward retiring it, which still needs {{OWNER_NAME}}'s OK.

## Output record
Append to `wiki/log.md`: `## [YYYY-MM-DD] fix | nightly review` with counts (items gathered, MUST FIX, fixed, waiting on owner).
