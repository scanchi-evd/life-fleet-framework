---
title: "{{TEAM_NAME}} wiki schema (read this first, then index.md)"
updated: YYYY-MM-DD
owner: CoS
sources: Karpathy "LLM Wiki" pattern; lessons/README.md
---
# {{TEAM_NAME}} wiki: schema for all agents

Pattern (Karpathy, "LLM Wiki"): three layers.

1. **Raw sources** (immutable, linked in place, never moved): the lessons folder, documents, exports, and connector data (email, calendar, drive, app exports). Raw sources may gain new dated files but never have history rewritten.
2. **Wiki** = `pages/*.md`. Agent-maintained synthesis: one page per lane plus cross-cutting pages. This is what you read to answer questions.
3. **Schema** = this file.

Two special files: `index.md` (catalog, one line per page, read FIRST on every query) and `log.md` (append-only, `## [YYYY-MM-DD] op | title`, where op is one of ingest, query, lint, reorg, fix).

Read map (guidance only, no permission tooling): specialists read only `index.md` + their lane page + lessons whose `scope` matches the task; Chief of Staff and Critic read across lanes.

## Layout
```
{{TEAM_NAME}}-wiki/
  AGENTS.md  index.md  dashboard.md  log.md
  pages/
    home.md  travel.md  fitness.md  reading.md   (lane pages; owner = that lane)
    team-ops.md  dashboard.md                     (cross-cutting; owner = CoS)
```

## Frozen paths
List here any paths that skills, routine prompts, or agent profiles refer to by name. Do not move, rename, or delete them. New wiki pages link to them in place.

```
/workspace/{{TEAM_NAME}}-lessons/{README,LESSONS,incidents,handoffs,playbook-when-stuck,review-criteria,value-ledger}.md
```

## Page conventions
- Filename `pages/<slug>.md`, lowercase. Link pages with `[[slug]]`; link raw files by full path.
- Frontmatter: `title`, `updated` (YYYY-MM-DD), `owner`, `sources`, `status` (current | stale-check).
- Order: (1) **Current state**, each fact dated "as of YYYY-MM-DD"; (2) **Open items**; (3) **Links**; (4) **History**, dated bullets, newest first.
- Every fact carries a date. Unknown = write `unknown`. Never invent, never guess.
- Never write passwords, codes, PINs, full account, card, policy, or order numbers (last 4 at most), or full phone numbers. Point to where the value lives.
- Supersede, don't erase: when a fact changes, update Current state and add a History line with the date and reason.
- Actionable wiki/dashboard facts carry `(verified YYYY-MM-DD | source: ...)`; a fact without it is treated as `unverified`.
- One writer per page: the owner lane. Others append a `Proposed:` line under History or tell CoS. CoS owns cross-cutting pages and merges.
- Keep pages under about 120 lines. Prefer editing to adding.

## Ingest (new source or event: an agent report, email scan, booking, decision)
1. Read `index.md`, then the one or two pages touched.
2. Update the owner page (Current state + History), and `dashboard.md` if a date or open item changed.
3. Append `## [date] ingest | title` to `log.md` (two lines max: what changed, which pages).
4. If it was a mistake or correction, also use the lessons loop. Do not duplicate lesson content in the wiki; link it.

Routine runs cannot message agents: do the ingest yourself or wake your parent (CoS).

## Query
1. Read `index.md`; open only the pages it names.
2. Answer from Current state; check the as-of date; re-pull live data (prices, calendar, availability) before stating numbers; read the calendar before proposing any time.
3. If the answer is a reusable synthesis, file it back as a page edit and log `query`.

## Lint (weekly, inside the weekly review, about 10 minutes)
Check for: contradictions between pages or against raw sources; stale as-of dates (older than 14 days on live numbers); orphan pages not in `index.md`; dead deadlines (past dates still listed as open); missing owners; secret patterns (passwords, tokens, runs of digits); conflicting active `LESSONS.md` rules in the same `scope`; actionable facts lacking a verified tag. Log `## [date] lint | ...` with findings, then fix or assign. Prune `LESSONS.md` in the same pass.

## Usage rules
- No agent reads raw dumps (large csv, json, or exports) unless the wiki points there.
- Do not wake an agent just to update a page; fold wiki edits into work already being done.
