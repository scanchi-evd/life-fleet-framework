# Event wakes over polling

Polling means running a scheduled check on a timer to see whether something happened. Most polls find nothing, yet each one costs a run. An **event wake** starts work only when something actually happens.

## Prefer event wakes when
- the trigger is an arriving email, calendar change, form submission, inbound message from another agent or platform, or a webhook
- the event is rare or unpredictable
- latency matters (you want to know within minutes, not at the next scheduled slot)

## Keep a schedule when
- the work is genuinely time-based: a morning rundown, an end-of-day brief, a weekly review
- no event source exists for the trigger

## Patterns
| Need | Polling version | Event version |
|---|---|---|
| React to a reply from a provider | Check the inbox every hour | An email-triggered routine that fires when mail from that sender arrives |
| Handle a message from a secondary agent platform | Check the shared channel every 15 minutes | Route the platform's notification email to an inbound address that wakes CoS |
| Prepare for a meeting | Check the calendar every 30 minutes | A calendar-triggered routine before matching events |
| Catch a missed report | Many checks per day | One watchdog shortly after the expected time |

## Design rules
1. **Filter narrowly.** Trigger on sender, subject, or label so unrelated events don't wake the fleet.
2. **Make handlers idempotent.** The same event delivered twice must not cause a duplicate action.
3. **Do the work, then report.** The handler reads the event, acts within approvals, updates the wiki or lessons if needed, and reports to CoS only if something needs attention.
4. **Stay quiet on no-ops.** If the event turns out to be irrelevant, end silently.
5. **Keep one safety net.** A low-frequency watchdog (for example once a day) catches events that were missed, instead of frequent polling.
6. **Respect approvals.** An event never counts as approval for a send, spend, booking, or change.

## Measuring
Track routine runs and event wakes per week in `value-ledger.md`. If a scheduled check finds "nothing new" most of the time, it is a candidate to convert.

See [`routines/event-wake-handler.md`](../routines/event-wake-handler.md) for a copy-paste handler.
