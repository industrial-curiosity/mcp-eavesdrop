## 1. Restructure activate() command registration

- [x] 1.1 Move `registerMonitoringCommands(context, { ide: ideConfig.ide })` call to immediately after `ideConfig = detectIde()` and `extensionContext = context` assignments (before `connectToDaemon`)
- [x] 1.2 Move the four inline `registerCommand` calls (`openPanel`, `clearSession`, `restartDaemon`, `showMcpConfig`) to the same early block, before `connectToDaemon`
- [x] 1.3 Change the early return on daemon failure to skip only daemon-dependent setup (registration, heartbeat, SSE, panel restore) while preserving the error message

## 2. Testing

- [x] 2.1 Manually verify that "MCP Eavesdrop: Disable MCP Monitoring" appears in Command Palette when daemon is not running (kill daemon, reload window, check palette)
- [x] 2.2 Manually verify that "MCP Eavesdrop: Enable MCP Monitoring" appears in Command Palette when daemon is not running
- [x] 2.3 Verify that all commands still work normally when daemon IS running (regression check)
- [x] 2.4 Verify that `restartDaemon` command can recover from the degraded state (daemon down → run restart → daemon comes back)

## 3. Documentation

- [x] 3.1 Update `openspec/specs/extension-lifecycle/spec.md` to apply the modified "Daemon bootstrap timeout" scenario (commands remain registered)
- [x] 3.2 Update README.md and docs/spec.md to reflect any user-facing or architectural changes introduced by this change
