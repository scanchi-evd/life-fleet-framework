# Worked loop: one fictional cycle in 60 seconds

This folder walks through one realistic, **entirely fictional** household cycle. Names, providers, and numbers are invented.

**The story:** the Travel lane compares two weekend lodging options and recommends the cheaper headline price. Critic catches that the cheaper option adds a mandatory cleaning fee and has a strict cancellation window that collides with an unconfirmed event. The lesson becomes a rule, and the morning rundown prompt is updated so the mistake cannot quietly repeat.

| Step | File | What happens |
|---|---|---|
| 1 | [01-incident.md](01-incident.md) | The mistake is caught and logged in `incidents.md`. |
| 2 | [02-critic-review.md](02-critic-review.md) | Critic reviews the recommendation and returns APPROVE WITH CHANGES with a MUST FIX. |
| 3 | [03-distilled-lesson.md](03-distilled-lesson.md) | The MUST FIX becomes a one-line rule in `LESSONS.md`. |
| 4 | [04-updated-routine.md](04-updated-routine.md) | The morning rundown prompt gains a check so future comparisons use all-in prices and cancellation terms. |

```mermaid
flowchart LR
    M["Mistake in a Travel comparison"] --> I["Incident logged"]
    I --> C["Critic: APPROVE WITH CHANGES (MUST FIX)"]
    C --> L["Rule distilled into LESSONS.md"]
    L --> R["Routine prompt updated"]
    R -. "next run reads LESSONS.md first" .-> M
```

**What to notice**
- The loop closes in the same day, and the human was not the one who had to notice.
- The rule is one imperative line, easy to read before the next task.
- The fix lands where the work happens: the routine prompt and the lessons file.
