# Step 4: updated routine prompt

The morning rundown lists decisions waiting on the owner. To keep future comparisons honest, CoS added one line to the routine prompt and read back the next run.

**Diff:**
```diff
 3. Decisions needed: list items waiting on {{OWNER_NAME}}, each with one recommendation. Do not re-ask anything listed as resolved.
+   For any booking or buying comparison, show all-in totals (base price + mandatory fees + taxes)
+   and the cancellation or return terms for each option, with source and as-of time.
```

**Updated step 3:**
```
3. Decisions needed: list items waiting on {{OWNER_NAME}}, each with one recommendation. Do not re-ask anything listed as resolved.
   For any booking or buying comparison, show all-in totals (base price + mandatory fees + taxes)
   and the cancellation or return terms for each option, with source and as-of time.
```

**Verification:** after saving, CoS read back the routine's next run and confirmed it was the following morning at 08:30 ET.

The loop is now closed: the next comparison reads the rule in `LESSONS.md` and the routine enforces the same check.
