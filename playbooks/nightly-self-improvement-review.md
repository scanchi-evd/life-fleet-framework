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

## 4. Surface only what needs the owner
The nightly brief lists only items that need {{OWNER_NAME}}'s decision or action, each as one line with the exact ask. Internal fixes are not listed unless {{OWNER_NAME}} asked to see them.

Tag each flagged human rule (a rule or preference set by {{OWNER_NAME}} that was drifted from or still needs a decision) as `(flagged Nx, since YYYY-MM-DD)`, where N is the number of times it has been flagged and the date is its first flag. Sort flagged human rules by highest repeat count first, then oldest `since` date, so recurring drift outranks a one-off and the brief does not become a graveyard. If a flagged rule reaches 3 or more flags, or has gone 14 or more days since its first flag without being resolved, surface it for an explicit retire or keep decision from {{OWNER_NAME}}.

## Output record
Append to `wiki/log.md`: `## [YYYY-MM-DD] fix | nightly review` with counts (items gathered, MUST FIX, fixed, waiting on owner).
