# Changelog

All notable changes to this project are documented in this file.

## [0.1.3] - 2026-07-06

### Fixed

- Commands (`disableMonitoring`, `enableMonitoring`, etc.) now register unconditionally on activation, before daemon connection. Previously, a daemon failure caused an early return that left all commands unregistered — making the "Disable MCP Monitoring" escape hatch unreachable precisely when needed.

## [0.1.2] - 2026-06-10

### Changed

- Updated MCP attribution and panel filtering to use IDE + conversation ID instead of IDE + workspace slug.
- Updated local logging layout to drop workspace slug path segments.

### Fixed

- Removed workspace slug wrapper metadata injection and cleanup edge cases in unwrap/restore paths.
- Improved wrapper and monitoring command complexity with targeted refactors for maintainability.

## [0.1.1] - 2026-06-07

### Added

- Added extension icon assets for packaged distribution.

### Changed

- Updated README content for the 0.1.1 release.
- Bumped project version to 0.1.1.

## [0.1.0] - 2026-06-06

### Added

- Initial project release.
