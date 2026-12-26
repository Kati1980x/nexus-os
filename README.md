# NEXUS Gaming OS Universal Edition v0.10.0-test

Debian 13 (Trixie) AMD64 Live USB source/ISO-builder project. This release integrates the v0.8.0 experimental baseline with a shared feature-service prototype for all additional features selected for the main NEXUS project.

## v0.10.0-test additions
- Rust workspace foundation (`Cargo.toml`) and `nexus-rustd` system-engine prototype.
- Rust diagnostic service reports OS identity, memory total, input-event node count and DRM card entries using the Rust standard library only.
- Read-only systemd service with filesystem protections; no privileged device writes or disk operations.
- Reproducible host-side Rust build step integrated into `auto/build` and the Debian 13 CI build.
- Existing Python services remain active; Rust is introduced incrementally behind a service boundary.

## v0.9.0-test additions
- Integrated FeatureManager catalogue and shared metadata/configuration contract.
- Game Hub records, per-game profiles, Accessibility preferences and Display profiles.
- Gaming Overlay telemetry adapter (honestly reports unavailable without a telemetry backend).
- System Snapshot configuration hash manifests (not block-level snapshots or restore).
- Read-only Health Monitor probe.
- Offline Mode policy flag (does not disable network interfaces).
- Network Share definitions (no automatic mounting and no stored credentials).
- Release Manager with mandatory Stable release gate.
- Integration points for Log Center, Crash Reporter, Dependency Checker, Driver Conflict Detector, Security Permission Manager, Build Verification and Offline Recovery.
- Expanded architecture and test plan.

## Important limitations
The Rust engine is an initial diagnostic foundation, not a replacement for Linux kernel drivers or the existing Python services. Controller handling, hardware control, telemetry, and emulator orchestration have not yet been migrated to Rust.

This ZIP is source code and an ISO-builder project, not a ready-to-use ISO. No ISO build or physical boot test is claimed. The new feature pack is an experimental metadata/API scaffold: it does not implement privileged disk snapshots/restores, live FPS/GPU telemetry, actual display mode switching, network mounting, OS-level offline isolation, automated recovery, or full release orchestration. Those require reviewed backends and separate integration/hardware tests. Existing v0.8.0 limitations for emulators, localization, controllers and installation remain in force.

## Run tests
From this directory:

```bash
python3 -m unittest discover -s tests -v
# On a Debian 13 AMD64 build host with rustc and cargo installed:
./scripts/build-rust.sh
# Or build the ISO (the Rust build runs automatically):
./auto/config && sudo ./auto/build
```

Passing unit tests validate source-level behavior only. Build and boot the ISO in a controlled Debian 13 build environment and validate in a VM before any physical Live USB test. For physical testing, protect internal SSD/HDD from writes; do not run installation workflows.

See `docs/INTEGRATED_FEATURE_PACK.md`, `docs/ARCHITECTURE.md`, `docs/TEST_PLAN.md` and `docs/LIVE_USB_TEST_SCOPE.md`.
