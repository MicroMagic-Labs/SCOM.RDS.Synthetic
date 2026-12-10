# Changelog

## 1.2.0.0 — development candidate

- Moved the four editable watcher/destination groups and their population discoveries into the required unsealed Configuration MP (1.0.0.0).
- Updated central discovery and health workflows to resolve the new group class IDs via the SDK; no manifest reference to the unsealed pack.
- Resolve all four groups before treating empty watcher membership as an intentional opt-out. Missing configuration is not silently treated as empty.
- Kept existing engine rule, monitor, endpoint and view IDs and probe behaviour unchanged.
- Added operational instructions, migration guidance, troubleshooting and release validation requirements.

This is a structural migration from 1.1.0.2, not a validated in-place sealed upgrade. No sealed binary has been published.

## 1.1.0.2 — previous development source

Single-pack layout containing the engine and group definitions. Retained in Git history.

## 2026-12-10 — Pre-release identity reset

Renamed core and unsealed configuration identities and filenames. Existing workflow IDs and versions retained. Fresh installation required; sealed build and SCOM validation pending.
