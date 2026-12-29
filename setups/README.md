# Setups

Proven setup patterns that plug into the Life Fleet Framework. Each one is written generically: no specific vendor account, device, or service is required, and each can be adapted to the tools you already use.

| Setup | What it solves |
|---|---|
| [dual-source-telemetry.md](dual-source-telemetry.md) | Reliable history **and** cheap live snapshots for a connected device or vehicle, without one source's weakness becoming a blind spot. |
| [smart-home-safety-gate.md](smart-home-safety-gate.md) | Letting agents observe home devices while making sure nothing physical moves without explicit approval. |
| [cross-platform-agent-bridge.md](cross-platform-agent-bridge.md) | Using a second agent platform for what it is good or cheap at, without losing one coordinator or polling. |
| [small-local-model-reviewer-guard.md](small-local-model-reviewer-guard.md) | Keeping a small local model from inventing status or reviewing packets it never received, with an eval set to score it. |
| [inbox-calendar-and-briefings.md](inbox-calendar-and-briefings.md) | A calendar-first daily rhythm: morning rundown, nightly self-improvement, nightly brief, with draft-only external sends. |

Common rules across all setups:
- **Read-only by default.** Observation never needs approval; action always does.
- **Human approval per action.** A schedule, an event, or another agent's message is never approval.
- **Least privilege.** Grant the narrowest scopes that do the job.
- **Secrets stay in a vault** or environment variables, never in chat, files, or git.
