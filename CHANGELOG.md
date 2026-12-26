# Changelog

## 0.9.0-test
- Added integrated NEXUS feature service and catalogue for all newly proposed features.
- Added Game Hub metadata, per-game profiles, accessibility preferences, offline policy and display/network-share profile metadata.
- Added read-only health report, overlay telemetry availability reporting, configuration snapshot hash manifests, artifact SHA-256 verification and release gate.
- Added integration points/catalog entries for Log Center, Crash Reporter, dependency checks, driver conflict detection, permission management and offline recovery.
- Added integrated architecture and explicit prototype safety boundaries.
- Added automated tests for the new feature APIs.
- No ISO bootability or physical hardware validation is claimed.

## 0.8.0
- Added post-setup Console Emulator Configuration, PS2 multi-emulator catalog, upstream release metadata checks and Game Localization Manager staging.
- Added Live USB test scope and automated tests.

## 0.10.0-test - Rust System Engine foundation
- Added Rust workspace and std-only read-only diagnostics daemon.
- Added hardened oneshot systemd unit and build integration.
- Kept existing Python/C/C++ integration boundaries and all v0.9.0 features.
- No claim of completed Rust migration or ISO/physical boot validation.
