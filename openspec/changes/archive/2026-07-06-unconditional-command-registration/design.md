## Context

The `activate()` function in `src/extension.ts` currently follows a linear flow:

1. Create output channel, detect IDE
2. Connect to daemon → **early return on failure**
3. Register instance, log diagnostics, start monitors
4. Register all commands (including `enableMonitoring` / `disableMonitoring`)
5. Restore panel state

The early return at step 2 means no commands are registered when the daemon is unavailable. This makes the "escape hatch" (`disableMonitoring`) unreachable in precisely the failure scenario it's designed for.

## Goals / Non-Goals

**Goals:**
- All VS Code commands register unconditionally on activation, regardless of daemon state.
- Commands that need the daemon degrade gracefully at invocation time (show an error message) rather than being absent from the Command Palette.
- Minimize diff size — restructure, don't rewrite.

**Non-Goals:**
- Making the panel fully functional without a daemon.
- Changing daemon bootstrap, reconnection, or heartbeat logic.
- Altering command behavior when the daemon IS available.

## Decisions

### 1. Hoist command registration above the daemon connection check

**Choice**: Move all `registerCommand` calls and `registerMonitoringCommands(context, ...)` to execute before `connectToDaemon`.

**Rationale**: Commands are purely declarative registrations — they don't need the daemon at activation time. The actual daemon interaction happens inside the command handlers, which can check connection state themselves.

**Alternative considered**: Register only the "escape hatch" commands (`disableMonitoring`) early and leave the rest gated. Rejected because it's fragile — any new command added later would need to decide which category it falls into, and there's no real benefit to keeping any command unregistered.

### 2. Guard daemon-dependent commands at invocation time

**Choice**: Commands that require the daemon (`restartDaemon`, `clearSession`, `openPanel`) already interact with the daemon via async calls that surface errors. No additional guard logic is needed for them — they'll naturally fail with a user-facing error if the daemon is unreachable.

**Rationale**: `restartDaemon` already handles the "daemon down" case (it triggers bootstrap). `clearSession` and `openPanel` will show connection errors via the panel. The existing error surfaces are sufficient.

### 3. Keep the early return for non-command daemon setup

**Choice**: Retain the early return for daemon registration, heartbeat, SSE subscription, and panel restore — just move it after command registration.

**Rationale**: These operations genuinely require a daemon. The error message already tells the user to reload. Commands being available means they can also try `restartDaemon` as a recovery path.

## Risks / Trade-offs

- **[Risk] User invokes daemon-dependent command when daemon is down** → Existing error handling in those commands already surfaces meaningful messages. No new failure mode introduced.
- **[Risk] Activation order change causes subtle timing bug** → Low risk: command registration is synchronous and has no dependency on daemon state. Will verify with manual test.
- **[Trade-off]** Commands appear in the palette even when the extension is in a degraded state. This is intentional — a discoverable command that shows a helpful error is better than a missing command.
