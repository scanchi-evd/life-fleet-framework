---
name: lessons-loop
description: >-
  Use before any consequential or deadline task (spending, bookings, buying plans,
  forms, routines, drafted sends), whenever a tool fails, a site blocks, or a
  task stalls, and after any mistake, correction, repeated request, or reviewer
  MUST FIX. Reads and updates the team's shared lessons memory.
---
# Lessons loop

Shared memory folder: `/workspace/{{TEAM_NAME}}-lessons/` (`LESSONS.md`, `incidents.md`, `playbook-when-stuck.md`, `handoffs.md`).

## Before acting
1. Read `LESSONS.md` in full (it is short).
2. Search the lessons folder for the site, tool, or topic, and apply any matching rule.
3. If you are handing work off, give it a result-by time (default 60 min, 30 for overnight browser fills) and add one line to `handoffs.md`: time, owner, task, result-by.

## When stuck
Follow `playbook-when-stuck.md`: stop irreversible retries, check lessons and prior turns, try each sanctioned alternative once, and escalate to the coordinator with the exact blocker within 15 minutes using the BLOCKED format. Never go silent. Never use credential scraping, encoded commands, or internal APIs to get past a block.

## After a mistake, correction, stall, failed tool, or MUST FIX
1. Append to `incidents.md`: date and time, title, what happened, root cause, fix, lesson, owner, status.
2. Add one imperative one-line rule with the date to the right `LESSONS.md` section, or add the date to an existing rule if one already covers it.
3. Do both in the same turn, before your final reply.

## Writing rules
- Append only to `incidents.md`; never edit another author's entry.
- Never record secrets, passwords, tokens, PINs, government IDs, or full account or phone numbers.
- Times in {{TIMEZONE}} ({{TZ_ABBR}}).
- Before sending any message, check that every year and date is complete and has no stray tokens.
- Put an as-of time on every number and re-pull live data before stating it.
