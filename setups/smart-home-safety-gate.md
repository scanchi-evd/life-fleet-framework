# Setup: smart-home safety gate

Let agents **monitor** home devices freely, while every **physical action** passes a two-flag, explicit-approval gate.

## Why
Reading a sensor is harmless. Unlocking a door, opening a garage, turning off heat, or disabling an alarm is physical and sometimes a safety issue. Agents should be useful observers by default and cautious actors only with permission.

## Default: read-only monitoring
- Agents read device states, sensors, energy use, and event history.
- Agents summarize and alert: "garage door has been open since 21:40", "freezer sensor reads warmer than usual".
- Agents may **draft** a suggested action but do not execute it.

## The gate: two flags plus explicit approval
A physical command runs only when **all** of these are true:

1. **Configuration flag:** the integration is configured to allow commands at all (`COMMANDS_ENABLED=true`). Default is `false`.
2. **Per-command flag:** the specific command call includes an explicit intent flag (for example `confirm=true`) set by the calling agent after approval.
3. **Human approval:** the owner explicitly approved **that exact action** on **that exact device** at **that time**. Blanket approvals ("you can manage the lights") do not count.

```mermaid
flowchart TD
    R["Agent wants a device action"] --> C{"COMMANDS_ENABLED?"}
    C -- no --> X["Refuse; offer a draft or suggestion"]
    C -- yes --> A{"Owner approved this exact action?"}
    A -- no --> P["Ask owner with device, action, and reason"]
    A -- yes --> F{"confirm=true on this call?"}
    F -- no --> X
    F -- yes --> S{"Safety check passes?"}
    S -- no --> X
    S -- yes --> E["Execute once, then read back state"]
```

## Safety checks before executing
- **Read current state first.** If the device is already in the target state, do nothing.
- **High-risk devices** (locks, garage doors, alarms, ovens, heaters, water valves) always need fresh approval, even if lower-risk devices (a lamp) were approved earlier.
- **Presence and context:** don't unlock or open entry points when nobody is expected; don't turn off climate in extreme weather.
- **One execution.** Never retry a physical command automatically; read back state and report.
- **Log** every command: time, device, action, who approved, result.

## Selecting devices: explicit allowlist only
- **Act on an explicit list of device entities**, written and reviewed ahead of time (for example a named bedtime list). Never select devices by matching room-name keywords or a name pattern across a device class: a room keyword on switches can catch unrelated devices such as appliance or robot-vacuum setting switches that share the room name.
- **Check each device's friendly name and model before acting.** Model codes in entity names are not self-explanatory; a device that looks like an indoor light may be an outdoor fixture the owner wants left on.
- **Keep exceptions in the list itself.** If some devices must stay in their current state (for example outdoor lights left on overnight), list them explicitly as excluded rather than relying on a pattern to skip them.
- After acting, read back every device in the list and every excluded device, and report any that did not reach the intended state.

## Implementation sketch (pseudocode)
```
def run_command(device, action, confirm=False, approval_ref=None):
    if not CONFIG.commands_enabled:
        return refuse("commands disabled by configuration")
    if not confirm:
        return refuse("missing per-command confirm flag")
    if not approvals.is_explicit_for(approval_ref, device, action):
        return refuse("no explicit owner approval for this action")
    state = hub.read(device)
    if state.matches(action):
        return noop("already in target state")
    if not safety.ok(device, action, state):
        return refuse("safety check failed")
    hub.execute_once(device, action)
    return hub.read(device)  # read back and report
```

## Credentials
Use a token with the narrowest scope the hub allows. Prefer a read-only token for monitoring, and keep any command-capable token separate. Store tokens in the vault or environment variables.

## Good uses of monitoring
- Daily rundown: overnight events, doors or windows left open, devices offline.
- Energy: unusual consumption compared with the weekly baseline.
- Maintenance: filter reminders, battery levels on sensors.
- Delivery preferences: report where packages were left, and draft preference changes for approval.
