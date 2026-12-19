# Step 1: incident logged

Travel was asked to compare two lodging options for a fictional weekend trip (Friday to Sunday, two nights) and recommend one. Travel recommended **Option A** because its nightly rate was lower.

While preparing the recommendation for review, CoS opened both listing pages and saw that Option A adds a mandatory cleaning fee and requires cancellation 14 days before arrival for any refund. The trip dates were 9 days away, and one traveler's attendance was still unconfirmed.

CoS logged the incident:

```
## 2026-03-12 16:40 ET | Travel compared lodging on headline nightly rate | reported by CoS
- What happened: Travel recommended Option A as cheaper. Option A: $140/night headline.
  Option B: $165/night headline. With fees, Option A totaled $412 for two nights;
  Option B totaled $366 all-in (as of 2026-03-12 16:35 ET, listing pages).
- Root cause: compared headline nightly rates; fees and cancellation terms not checked.
  Cancellation risk ignored because one traveler's attendance was unconfirmed.
- Fix: redo the comparison on all-in totals and cancellation terms before review.
- Lesson: compare all-in totals including mandatory fees, and state cancellation terms,
  especially when plans are unconfirmed.
- Owner: Travel  Status: fixed (comparison redone)
```

All figures are fictional and shown only to illustrate the format.
