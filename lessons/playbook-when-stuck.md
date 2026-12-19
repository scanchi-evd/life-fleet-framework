# When stuck: tool failed, site blocked, or task stalled

The clock starts when you first hit the problem. Hard limit: escalate to CoS by minute 15 (minute 30 for overnight browser fills). Never just stop.

## 1. Stop and don't make it worse (minute 0)
- Don't retry an irreversible step (submit, pay, send, book) until you know whether it already went through.
- Note the exact error text, URL or host, tool name, and time in {{TZ_ABBR}}.

## 2. Check shared memory (minutes 0-2)
- Read `LESSONS.md`.
- Search the lessons folder and wiki for the site, tool, or error words.

## 3. Check what was already tried (minutes 2-5)
- Search earlier turns for the site or tool name.
- Look at the task folder's file times to see the last real progress.

## 4. Try each sanctioned alternative once (minutes 5-12)
- Empty tool argument: rebuild the full request and retry once.
- Connector error: if the connector needs a login or grant, stop and report it.
- A public page that fails to fetch: try a different public source for the same fact (search results, an archived copy, another page).
- A page widget that will not accept input after 2 tries: hand off with a precise brief, or escalate.
- Sign-in, one-time code, captcha, or card entry: that is a step for {{OWNER_NAME}}, not a workaround.
- Never scrape credentials, token files, or session cookies, and never rename or encode a command to get past a block.

## 5. Escalate to CoS (by minute 15)
```
BLOCKED: <task>
Step: <step>
Error: <exact text>
Tried: <a, b>
Last good state: <what / where>
Risk: <deadline or duplicate risk>
Need: <one decision or action>
```
Routine runs cannot message other agents: put the BLOCKED line in the routine's own report to CoS.

## 6. Log it (same turn)
- Append an `incidents.md` entry; add or update one rule in `LESSONS.md`.

## 7. CoS's part
- Decide within 30 min: unblock, reassign, or tell {{OWNER_NAME}} one line with the exact ask.
- Never let {{OWNER_NAME}} be the first to notice a stall.
