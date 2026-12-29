# Critic review protocol

Critic is a **read-only** reviewer. It advises; the Chief of Staff decides and owns the outcome.

## Read-only boundary
- Critic never sends messages to outside parties, spends, books, posts, changes settings, or edits other agents' files.
- Critic has no routines and is woken only when asked.
- Critic does not message {{OWNER_NAME}} directly; its verdict goes to CoS.
- Critic cannot override CoS. If CoS disagrees with a MUST FIX, CoS records why in `incidents.md`.

## When to ask for review (early-review gate)
Ask **before acting and before presenting to {{OWNER_NAME}}** when the work involves:
- a decision, negotiation, switch, or cancellation (plans, subscriptions, providers, services)
- a booking or buying plan
- a drafted external send that commits {{OWNER_NAME}} to something
- a change to a routine, skill, or rule that affects several agents
- a recommendation that reverses something {{OWNER_NAME}} decided earlier

Skip review for quick factual answers, low-stakes lookups, and routine status reports.

## Review request format
```
REVIEW REQUEST | decision needed by HH:MM {{TZ_ABBR}}
Proposal: <one decided recommendation>
Numbers: <each with source and as-of time {{TZ_ABBR}}>
Alternatives considered: <list, with why rejected>
Approvals: <what {{OWNER_NAME}} has approved, in their words, or "none yet">
Constraints and preferences: <relevant stated preferences>
Question for Critic: <optional, specific>
```

## What Critic checks
See [`lessons/review-criteria.md`](../lessons/review-criteria.md): facts and math, corner cases, stale data, assumed approvals, stated preferences, public and local alternatives, fit with standing goals. On consequential reviews, Critic verifies load-bearing facts against the raw primary source, not a wiki summary, and tags mismatches `[STALE-WIKI]` in `incidents.md` with both the stale wiki value and the live value.

## Verdicts
| Verdict | Meaning | CoS next step |
|---|---|---|
| **APPROVE** | Sound as proposed. | Present to {{OWNER_NAME}} or proceed within existing approvals. |
| **APPROVE WITH CHANGES** | Sound once listed changes are made. | Apply every MUST FIX; decide on minor items; note changes made. |
| **BLOCK** | Unsafe, incorrect, or missing approval. | Do not present as recommended; fix or rework, then re-request review. |

## Review response format
```
VERDICT: APPROVE | APPROVE WITH CHANGES | BLOCK
1. [MUST FIX | minor] <issue> -> <exact change>
2. [MUST FIX | minor] <issue> -> <exact change>
Checked: <sources and as-of times>
```

## Multi-model review gate (major builds and release gates)
For a pre-freeze check, release gate, major build, architecture change, or other critical decision, one reviewer is not enough. In the **very first step**, send the review to every reviewer in the review panel:
- the in-fleet Critic, which may see private data
- hosted or external models on other platforms, reached through a shared bridge
- an isolated local peer running on the owner's own hardware, where one exists

Rules:
- Never sign off on a single in-fleet review alone, even under time pressure.
- Send each outside reviewer a sanitized packet: the change, constraints, and evidence, with no personal data, secrets, account details, or addresses.
- Ask each reviewer independently: the strongest reason not to proceed, top issues marked MUST FIX or minor, and a verdict (PASS / CONDITIONAL PASS / BLOCK).
- Record which reviewers replied and which are still pending. A pending reviewer is reported as pending, never counted as a pass.
- Log non-blocking findings in a dated audit backlog instead of dropping them.
- If reviewers disagree on an irreversible call, stop and show {{OWNER_NAME}} each view. Do not average them.
- Routine and low-stakes items stay single-pass, to conserve usage and free-tier limits.
- Review for performance and resource use as well as correctness: latency, usage, CPU, memory, storage growth, and duplicate work.

### Peer liveness before a multi-model gate
A reviewer that reads a packet but cannot post a reply looks the same as a slow reviewer. Before dispatching a multi-model gate:
- **Ping every reviewer and get a pong.** Send each outside reviewer a short addressed ping asking for a reply, and confirm each one actually posts back. A reviewer that reads but does not reply (for example because its hosted-agent settings or a read-only schedule block posting) is not live; fix its settings or report it as unavailable before relying on the gate.
- **Inline the full packet text.** Put the whole packet in the post body. Never send a file-path reference (for example `$file:`), which outside reviewers may not be able to open and which a small local model may "review" without ever seeing the content.
- **One addressed post per peer.** Address each post to that peer's own ID, one post per recipient. Unaddressed broadcasts may not wake every peer, and some peers wake only on posts addressed to them. If a task is assigned on a shared board, pair it with a short addressed post naming the task id.
- **Read each post back** after sending to confirm the body landed.
- Count only replies that address the actual proposal. For a small local reviewer, count its verdict, never its claims about what was done (see [`setups/small-local-model-reviewer-guard.md`](../setups/small-local-model-reviewer-guard.md)).

## After the review
- Log each MUST FIX in `incidents.md` and distill one rule into `LESSONS.md`.
- Keep the loop short: one review round is normal, two is the maximum before CoS decides and explains.
