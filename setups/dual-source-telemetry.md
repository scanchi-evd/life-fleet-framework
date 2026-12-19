# Setup: dual-source telemetry

Pair a **continuous self-hosted logger** with an **official read-only API** so you get complete history and cheap, safe live snapshots.

## The problem
Agents that reason about routines (did the workout happen, was an errand done, when did someone arrive home) need a history of where a device or vehicle went and when. Two kinds of data source exist, and each has a weakness:

| Source | Strength | Weakness |
|---|---|---|
| Continuous self-hosted logger (a streaming data collector with its own database) | Records every trip, stop, route, and session with exact start and end times | Often relies on unofficial or streaming connections that can break; needs maintenance and backups |
| Official read-only API | Supported, stable, scoped permissions, no device wake needed for cached state | Returns point-in-time snapshots; polling it on a timer misses short trips and exact times, and costs API usage |

## The pattern
```mermaid
flowchart LR
    D["Connected device or vehicle"] -- "stream" --> L["Self-hosted logger + database"]
    L --> BK["Nightly verified backups"]
    D -- "cached state" --> API["Official read-only API"]
    L -- "history: drives, stops, sessions" --> CoS["Chief of Staff"]
    API -- "on-demand snapshot" --> CoS
    BK -. "restore check" .-> L
```

- **Logger = history.** Use it for reconstructing what happened: trips, stops, durations, sessions.
- **Official API = live check and backup.** Use it on demand for a current snapshot (status, battery or charge level, location if permitted), and as a fallback if the logger breaks.
- **No extra polling routine for the API.** On-demand calls keep usage and cost near zero. If you want API history, derive it from the logger instead.
- **Never wake the device** just to read state when cached data is enough.

## Setup checklist
1. **Run the logger** in containers on the shared machine, with persistent storage.
2. **Back it up nightly** and verify each backup (file size, checksum, and a test restore into a scratch database now and then). Keep a fixed number, for example the last 14.
3. **Register an official API app** with read-only scopes only. Leave command scopes off.
4. **Store credentials** (client ID and secret) in the vault or environment variables. Store OAuth tokens encrypted at rest. Never print them.
5. **Host any required public key** for the API on a domain you control, if the provider requires domain verification.
6. **Write a thin read-only wrapper** that refreshes tokens and fetches a snapshot, with no command endpoints wired in.
7. **Document the split** on the wiki team-ops page: which source answers which question.

## Using it in check-ins
- Compare **planned** activities (calendar, stated schedule) with **observed** history from the logger: workouts, classes, errands, appointments, commutes.
- Phrase observations as inferences with evidence ("arrived at the gym area at 18:04, left 19:10"), not certainties.
- Keep location history private: summarize, don't paste raw tracks into chats or shared files.

## Health checks
- Logger containers running; last record timestamp recent.
- Backup from last night exists and passes verification.
- API token refresh works; scopes are still read-only.
- Brief streaming or publish timeouts in the logger are noted but not treated as failures unless records are missing.

## When to retire one source
Retire the logger only if you accept losing continuous history, or the official API gains an equivalent history export. Retire the API only if you do not need anymore live on-demand checks. Until then, keeping both is cheap and removes a single point of failure.
