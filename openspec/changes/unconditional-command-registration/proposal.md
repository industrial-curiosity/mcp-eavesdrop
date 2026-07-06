## Why

The `mcpEavesdrop.disableMonitoring` command — designed as an escape hatch to restore `mcp.json` — is unavailable precisely when users need it most: when the daemon fails to connect. All command registrations happen after the daemon connection check's early return in `activate()`, so any daemon failure leaves commands unregistered.

## What Changes

- Move all `vscode.commands.registerCommand` calls (including `registerMonitoringCommands`) to execute unconditionally at the top of `activate()`, before the daemon connection attempt.
- Narrow the early-return scope to only skip daemon-dependent work (registration, heartbeat, SSE, panel restore) — not command registration.
- Commands that require a running daemon (e.g., `restartDaemon`, `clearSession`) should gracefully handle the no-daemon state at invocation time rather than relying on non-registration.

## Non-goals

- Changing the daemon bootstrap or reconnection logic.
- Making the panel functional without a daemon — commands register, but daemon-dependent features still degrade gracefully.
- Adding new commands or changing command behavior.

## Capabilities

### New Capabilities

_None — this is a bug fix to existing activation flow._

### Modified Capabilities

- `extension-lifecycle`: The requirement "Extension probes for daemon and bootstraps if absent" currently implies that failed bootstrap disables `openPanel`. The new behavior is: all commands register unconditionally; only daemon-interactive features (panel state, SSE, heartbeat) are gated behind successful connection.

## Impact

- `src/extension.ts`: Restructure `activate()` to separate command registration from daemon connection.
- `src/monitoring-commands.ts`: No changes needed (already self-contained).
- `openspec/specs/extension-lifecycle/spec.md`: Update the "Daemon bootstrap timeout" scenario to clarify that commands remain registered.
