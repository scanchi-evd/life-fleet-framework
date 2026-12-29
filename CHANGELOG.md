# Changelog

All notable changes to the Life Fleet Framework. Dates are the commit dates.

## 2026-12-29
- Added strength-based model routing ([playbooks/strength-based-routing.md](playbooks/strength-based-routing.md)): a peer lane table by strength, peers as the default for general research, writing, and critique, a second-model cross-check on big outputs, and a monthly strength refresh from leaderboards, community forums, and real-time social and news sources.
- Added peer liveness before a multi-model gate ([playbooks/critic-review-protocol.md](playbooks/critic-review-protocol.md#peer-liveness-before-a-multi-model-gate)): ping every reviewer and confirm a posted pong, inline the full packet text instead of file-path references, one addressed post per peer, and read each post back. Also noted in the cross-platform bridge setup.
- Added the small local model reviewer guard ([setups/small-local-model-reviewer-guard.md](setups/small-local-model-reviewer-guard.md)): a strict reviewer-only prompt, low temperature, truncation notes, a missing-packet "unknown" reply, a done-claim guard, addressed-only replies, and a before/after eval set.
- Added the weekly intel, deals, and points scan ([playbooks/weekly-intel-and-deals-scan.md](playbooks/weekly-intel-and-deals-scan.md)): read-only real-time and community sources, items ranked by value, verified codes and deadlines, and one digest instead of many routines.
- Added the mandatory value check before any purchase or spend recommendation, in the same playbook and in the framework approval rules.
- Added tiered reach-out labels (Red ASAP, Orange after current work, Yellow end-of-day batch, White FYI, Green done) and a feedback loop that re-tiers item types from the owner's reactions, in the framework communication rules and the nightly review.
- Added the smart-home rule to act on an explicit device allowlist, never select devices by room-name keywords, and check each device's friendly name and model first ([setups/smart-home-safety-gate.md](setups/smart-home-safety-gate.md)).
- Updated the starter lessons, README principles and repository map, and the wiki team-ops template.

## 2026-12-27
- Added the multi-model review gate, batched-approval expiry, the resource-intelligent freeze scorecard, and the fail-closed kill-switch pattern.

## 2026-12-20
- Added the cause-grouped repeat-flag guardrail; credited a community follow-up.

## 2026-12-19
- Initial release, followed by scoped and superseded rules, role-scoped reads, raw-source Critic checks, stale-wiki mismatch logging, flagged-rule age and repeat-count ranking, backward-data migration guidance, native shared-channel primitives, multi-peer cadence, and community credits.
