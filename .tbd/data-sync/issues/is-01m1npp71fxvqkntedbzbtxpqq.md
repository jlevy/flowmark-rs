---
type: is
id: is-01m1npp71fxvqkntedbzbtxpqq
title: Run full Rust source, security, semver, and artifact validation
kind: task
status: in_progress
priority: 1
version: 3
labels:
  - release
dependencies:
  - type: blocks
    target: is-01m1npp7awqk8zn0t0xvds366j
parent_id: is-01m1nn49g1bds1ekgvg22r297p
created_at: 2026-09-04T07:56:16.814Z
updated_at: 2026-09-04T10:57:03.640Z
---
Run locked formatting, clippy, all-feature/no-default/doc tests, rustdoc, build/release, admin mapping tests, dependency audit/deny, cargo-semver-checks against crates.io, package listing/dry-run, archive and wheel entrypoint smoke tests, platform CI, and performance/binary-size checks.

## Notes

Local final gates pass: rustfmt; strict all-target/all-feature Clippy; full all-feature suite including 527-case shared conformance, corpus idempotence, 10,000 generated fixed-point checks, and tryscript; no-default-feature suite; strict rustdoc; Rust 1.85 MSRV; cargo-deny advisories/bans/licenses/sources; 30 workflow script tests; mapping 395 mapped + 47 excluded + 0 missing; generated README and skill mirrors; Cargo publish dry-run; and isolated package build/CLI smoke. Final crate contains 154 files, 1.2 MiB unpacked / 299.7 KiB compressed, SHA-256 4db44472449c0e779aaa257993b8380b3efba9f1b6d7b0bbdf2aa79958331765. Hosted Linux/macOS/Windows, coverage, and cargo-semver-checks remain pending on the release-prep PR.
