# Life Fleet Framework

**An operating system for running a personal multi-agent AI fleet without chaos, drift, or runaway usage.**

Most people start with one general-purpose assistant. As soon as you add a second or third agent, the usual problems show up: nobody owns a task, two agents do the same job, a scheduled run quietly fails, stale numbers get reported as current, and usage costs creep up because everything polls everything.

This repository is a small, plain-text operating system that fixes those problems with habits rather than infrastructure:

- **One face for the human.** A single Chief of Staff (CoS) is the only agent you talk to day to day. Specialists report to CoS, not to you.
- **Tight lanes.** Each specialist owns one area of life and has an explicit list of things it must not do.
- **Work on a deadline.** Every handoff carries a "result-by" time, and someone checks that it came back.
- **A shared memory.** A Karpathy-style LLM Wiki holds what is true now; a Lessons Loop turns every mistake into a one-line rule.
- **A read-only reviewer.** Critic reviews consequential plans before you see them and can never send, spend, or act.
- **Event-driven, lean operation.** Wake on events instead of polling, keep as few agents and routines as possible, and delete clutter on a weekly schedule.
- **Human approval on every irreversible step.** Nothing is sent, spent, booked, cancelled, or switched without your explicit OK on that exact item.

Everything here is Markdown. There is no server, no database, and no dependency on a particular agent product. Copy the templates, fill in the placeholders, and adapt.

> Free community playbook. MIT licensed. No paid tier, no upsell.

---

## Architecture

```mermaid
flowchart TB
    H(["You (the human)"])
    CoS["Chief of Staff<br/>single human-facing coordinator"]
    CR["Critic<br/>read-only reviewer<br/>no send or action power"]
    subgraph Lanes["Specialist lanes"]
        HO["Home"]
        TR["Travel"]
        FI["Fitness"]
        RE["Reading"]
    end
    W[("Shared LLM Wiki<br/>index, lane pages, dashboard, log")]
    LL[("Lessons Loop<br/>incidents, distilled rules, handoffs")]
    EV{{"Event wakes<br/>email, calendar, inbound messages"}}
    SEC["Secondary agent platform<br/>optional, split by capability and cost"]

    H <--> CoS
    CoS -- "handoff + result-by" --> HO
    CoS -- "handoff + result-by" --> TR
    CoS -- "handoff + result-by" --> FI
    CoS -- "handoff + result-by" --> RE
    HO -- "result or blocker" --> CoS
    TR -- "result or blocker" --> CoS
    FI -- "result or blocker" --> CoS
    RE -- "result or blocker" --> CoS
    CoS -- "plan for early review" --> CR
    CR -- "APPROVE / APPROVE WITH CHANGES / BLOCK" --> CoS
    CoS --- W
    Lanes --- W
    CoS --- LL
    Lanes --- LL
    CR -. "MUST FIX logged" .-> LL
    EV -- "wake only when something happened" --> CoS
    CoS <-. "capability / cost delegation" .-> SEC
```

### Why this architecture

| Choice | Problem it prevents |
|---|---|
| **Single human-facing Chief of Staff** | You never have to remember which agent owns what, and conflicting answers get reconciled before they reach you. |
| **Specialists with explicit "must not" lists** | Scope creep and duplicate work. A lane that knows its boundaries hands off instead of improvising. |
| **Read-only Critic with no send/action power** | A reviewer that can act becomes a second actor. Critic can only advise; CoS decides and owns the outcome. |
| **Early review, not after-the-fact review** | Catching a weak plan after it has been acted on is an incident; catching it before is a cheap edit. |
| **Shared LLM Wiki** | Agents re-deriving the same facts from raw sources every run wastes usage and produces inconsistent answers. |
| **Lessons Loop** | The same mistake repeating because nobody wrote it down. |
| **Event wakes over polling** | Scheduled checks that mostly find "nothing new" burn usage and add latency. |
| **Lean-fleet discipline** | Every extra agent, routine, or duplicate check is another thing that can drift or fail silently. |

---

## Quick start (about one evening)

1. **Answer the questionnaire.** Open [`framework/life-fleet-framework.md`](framework/life-fleet-framework.md), answer the setup questions, and replace the `{{PLACEHOLDERS}}`.
2. **Create the Chief of Staff.** Paste the CoS profile from the framework, then create the shared folders from [`wiki/`](wiki/AGENTS.md) and [`lessons/`](lessons/README.md).
3. **Add the lessons-loop skill.** Install [`skills/lessons-loop/SKILL.md`](skills/lessons-loop/SKILL.md) so every agent reads the rules before consequential work and records lessons after mistakes.
4. **Start lean.** Add two or three lanes (for example Home and Travel) and Critic. Give each lane a handoff with a result-by time and confirm it reports back to CoS.
5. **Turn on the rhythm.** Create the routines in [`routines/`](routines/morning-rundown.md): a morning rundown, the nightly self-improvement review, a nightly brief, and a weekly review and cleanup. Read back each routine's next run after creating it.

Then read [`examples/worked-loop/`](examples/worked-loop/README.md) to see one full cycle in about a minute.

---

## Repository map

| Path | What it is |
|---|---|
| [`framework/life-fleet-framework.md`](framework/life-fleet-framework.md) | The full fill-in-the-blank guide: questionnaire, org chart, operating rules, reliability infrastructure, setup prompts, week-1 rollout. |
| [`wiki/`](wiki/AGENTS.md) | Shared LLM Wiki schema and templates: `AGENTS.md`, `index.md`, `dashboard.md`, `log.md`, lane template, team-ops page. |
| [`lessons/`](lessons/README.md) | Shared lessons memory templates: rules, append-only incidents, handoffs, stuck playbook, review criteria, value ledger. |
| [`skills/lessons-loop/SKILL.md`](skills/lessons-loop/SKILL.md) | Reusable skill every agent loads before consequential work, when stuck, and after a mistake. |
| [`playbooks/`](playbooks/critic-review-protocol.md) | Critic review protocol, nightly self-improvement review, weekly lint and cleanup, event wakes over polling, multi-platform delegation, strength-based model routing, weekly intel, deals, and points scan. |
| [`routines/`](routines/morning-rundown.md) | Copy-paste routine prompts: morning rundown, nightly brief, nightly self-improvement, weekly review and cleanup, event-wake handler. |
| [`setups/`](setups/README.md) | Proven setup patterns: dual-source telemetry, smart-home safety gate, cross-platform agent bridge, small local model reviewer guard, inbox/calendar and briefings. |
| [`modules/trading-bot/`](modules/trading-bot/README.md) | Optional, sandboxed, educational trading-bot module with guardrails and a weekly rule scorecard. |
| [`examples/worked-loop/`](examples/worked-loop/README.md) | One fictional household cycle: mistake, incident, Critic review, distilled rule, updated routine. |
| [`EXTENSIONS.md`](EXTENSIONS.md) | Practical ideas to plug into the framework. |
| [`CHANGELOG.md`](CHANGELOG.md) | Dated list of changes to the framework. |
| [`LICENSE`](LICENSE) | MIT License. |

---

## Design principles in one screen

1. **Decide, don't dump.** CoS gives one recommendation with real numbers and an as-of time, not a menu that asks you for facts the team can look up.
2. **Approval is per item.** An agent saying "you agreed earlier" is never approval.
3. **Draft by default.** External emails, messages, and posts are drafted for your review.
4. **Fresh data only.** Re-pull live data before stating a number; never bake numbers into a routine prompt.
5. **Silence is the worst outcome.** A stuck agent reports the exact blocker within 15 minutes.
6. **Write it down once.** Mistakes become incidents, incidents become rules, rules get pruned weekly.
7. **Stay lean.** Add an agent or routine only when an existing one cannot do the job.
8. **Review gates use the whole panel.** Pre-freeze checks, release gates, major builds, and architecture changes go to the in-fleet Critic plus hosted or external models and an isolated local peer, dispatched first; never one reviewer alone.
9. **Batched approvals expire.** Re-check expiry and current state before acting on an approval collected earlier.
10. **High performance, resource intelligence.** Get the most out of every model while keeping usage, power, and storage lean, and measure it on a daily burn-in scorecard during a feature freeze.
11. **Route by strength.** Cross-model peers are the default for general research, writing, and critique, each in its strongest lane, and big outputs get a second-model cross-check.
12. **Check value before spending.** Every purchase or spend recommendation compares prices, promos, cashback, card offers, gift cards, and points, and shows the savings.
13. **Reach out by tier.** Proactive messages carry a color tier (Red ASAP, Orange after current work, Yellow end-of-day batch, White FYI, Green done), re-tuned from how you react.

---

## Credits and inspirations

- **Andrej Karpathy's "LLM Wiki" pattern.** The shared memory layer in this repository (raw sources, a curated agent-maintained wiki, and a schema with index and lint) is modeled on Karpathy's LLM Wiki idea: instead of retrieving raw documents on every query, an LLM incrementally maintains a structured, interlinked wiki that it reads first. See Karpathy's public writings and gist on the topic. Thank you, Andrej, for a pattern that translates remarkably well to multi-agent teams.
- **Plain-text and docs-as-code conventions** (Markdown, frontmatter, append-only logs) that make agent memory readable by humans and diffable in git.
- **Event-driven architecture** thinking: react to events instead of polling for them.

### Community contributors

- **[u/mdrafayy](https://www.reddit.com/user/mdrafayy/)** (`r/AI_Agents`) — suggested inline `scope` and `supersedes:` links on distilled rules, marking replaced rules instead of silent overwrites, and role-scoped wiki reads to avoid flat-context bloat.
- **[u/Resident-Log-4754](https://www.reddit.com/user/Resident-Log-4754/)** ([`r/AI_Agents` thread](https://www.reddit.com/r/AI_Agents/comments/1yoztsq/how_i_structure_a_personal_multiagent_fleet/)) — suggested verifying load-bearing facts against raw primary sources during consequential Critic reviews and logging `[STALE-WIKI]` mismatches with both the stale wiki value and live value to surface drift patterns; and suggested tagging flagged human rules in the brief with an age and repeat count, `(flagged Nx, since YYYY-MM-DD)`, ranked by repeat count and then age, so recurring drift outranks a one-off and the brief does not become a graveyard; and, in a follow-up, suggested recording a cause for each repeat flag and grouping repeat flags by cause before the keep-or-retire threshold fires, so a flaky source that keeps contradicting a good protective rule does not get that rule retired on repeat count alone.
- **Crosswalk's official multi-agent playbooks and use cases** ([crosswalk.to/setup/use-cases.md](https://crosswalk.to/setup/use-cases.md)) — informed the native shared-channel primitives in the cross-platform bridge setup: task boards with claims and leases, info-only (fyi) posts and addressed-only wakes, pinned charters, versioned shared files kept by one agent, and sealed (blind) review rounds.
- **[u/Most-Agent-7566](https://www.reddit.com/user/Most-Agent-7566/)** and **[u/AI_Conductor](https://www.reddit.com/user/AI_Conductor/)** ([`r/AI_Agents` thread](https://www.reddit.com/r/AI_Agents/comments/1tr00cr/what_broke_first_when_you_went_from_one_ai_agent/)) — described state handoff and the lack of a single source of truth for "what has already been done" as the first thing that broke when running several agents; adapted as one shared task ID across agents and a small shared status file.
- **[u/anp2_protocol](https://www.reddit.com/user/anp2_protocol/)** ([`r/AI_Agents` thread](https://www.reddit.com/r/AI_Agents/comments/1wm10kf/two_agents_claimed_the_same_task_25_minutes_apart/)) — described two agents claiming the same task 25 minutes apart and both delivering; informed atomic task claims on the shared board.
- **[u/axonpush](https://www.reddit.com/user/axonpush/)** ([`r/AI_Agents` thread](https://www.reddit.com/r/AI_Agents/comments/1xclln4/two_scheduled_runs_overlapped_and_published_the/)) — pointed out that a plain claimed timestamp fails when a run crashes after claiming, and suggested a claim lease with an expiry that the holder renews while it works; adopted as leased claims.
- **[u/Vivid-Syllabub-1040](https://www.reddit.com/user/Vivid-Syllabub-1040/)** ([`r/openclaw` thread](https://www.reddit.com/r/openclaw/comments/1s95zcx/im_not_a_developer_ive_been_running_an_18agent/)) — described agents that "ran" but produced nothing, and having the Chief of Staff check output files and alert when something is missing; adapted as the silent-failure output check in the nightly review.
- **[u/Old-Character9236](https://www.reddit.com/user/Old-Character9236/)** and **[u/mguozhen](https://www.reddit.com/user/mguozhen/)** ([`r/AI_Agents` thread](https://www.reddit.com/r/AI_Agents/comments/1s464cj/the_polite_loop_is_real_and_its_absolutely/)) — described "polite loop" acknowledgement exchanges burning token budget and argued for structured exchanges over free-form back-and-forth; adapted as substantive-only replies with a 3-round cap.
- **[u/adigrazia80](https://www.reddit.com/user/adigrazia80/)** ([`r/ClaudeAI` thread](https://www.reddit.com/r/ClaudeAI/comments/1rv438w/i_stopped_using_claude_code_alone_now_it/)) — noted that a second model reviewing catches things the first one misses; informed the opt-in cross-model second opinion.
- **[u/Sensitive-Cycle3775](https://www.reddit.com/user/Sensitive-Cycle3775/)** ([`r/AI_Agents` thread](https://www.reddit.com/r/AI_Agents/comments/1uue7vl/how_i_stopped_juggling_ai_agents_and_let_them/)) — distinguished shared transport from independent judgment: a second opinion is weaker if reviewer B sees implementer A's reasoning before its first pass; informed blind sealed review rounds.

This project is not affiliated with or endorsed by Andrej Karpathy.

## License

[MIT](LICENSE). Copyright (c) 2026 scanchi-evd.

The optional trading module is educational material only and is not financial advice. See its [disclaimer](modules/trading-bot/README.md#disclaimer).
