## MODIFIED Requirements

### Requirement: Extension probes for daemon and bootstraps if absent
On activation, the extension SHALL attempt to connect to `~/.mcpEavesdrop/ipc.sock`. If the connection fails, it SHALL acquire a bootstrap lock and spawn the daemon. If lock acquisition fails (another instance is bootstrapping), it SHALL retry the connection after 200ms.

#### Scenario: Daemon already running
- **WHEN** the extension activates and `~/.mcpEavesdrop/ipc.sock` is connectable
- **THEN** the extension SHALL skip spawning and proceed directly to registration

#### Scenario: Daemon not running, lock acquired
- **WHEN** the extension activates, the socket is not connectable, and the lock file is created successfully
- **THEN** the extension SHALL spawn the daemon subprocess (detached, unreffed)
- **THEN** the extension SHALL poll the socket until connectable (up to 5 seconds)
- **THEN** the extension SHALL delete the lock file

#### Scenario: Daemon not running, lock contention
- **WHEN** the extension activates, the socket is not connectable, and the lock file already exists
- **THEN** the extension SHALL wait 200ms and retry connecting to the socket
- **THEN** this retry SHALL loop until the socket is connectable

#### Scenario: Daemon bootstrap timeout
- **WHEN** the socket is not connectable after 5 seconds
- **THEN** the extension SHALL log an error and show a VS Code error message
- **THEN** all registered commands SHALL remain available in the Command Palette
- **THEN** daemon-dependent features (panel state, SSE subscription, heartbeat) SHALL be skipped

### Requirement: Extension registers all commands unconditionally on activation
The extension SHALL register all `contributes.commands` entries during `activate()` before attempting any daemon connection or other async work. Command availability SHALL NOT depend on daemon connectivity.

#### Scenario: Daemon connection fails
- **WHEN** the extension activates and daemon connection fails
- **THEN** all commands (`openPanel`, `clearSession`, `restartDaemon`, `showMcpConfig`, `enableMonitoring`, `disableMonitoring`) SHALL be registered and available in the Command Palette

#### Scenario: Daemon connection succeeds
- **WHEN** the extension activates and daemon connection succeeds
- **THEN** all commands SHALL be registered and available in the Command Palette
- **THEN** daemon-dependent features SHALL initialize normally after command registration
