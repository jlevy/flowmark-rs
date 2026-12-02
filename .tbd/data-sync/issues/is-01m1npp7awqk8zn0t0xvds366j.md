---
type: is
id: is-01m1npp7awqk8zn0t0xvds366j
title: Prepare flowmark-rs 0.4.0 release metadata and PR
kind: task
status: in_progress
priority: 1
version: 4
labels:
  - release
dependencies:
  - type: blocks
    target: is-01m1npp7me3qha28h7a6pmdaff
parent_id: is-01m1nn49g1bds1ekgvg22r297p
created_at: 2026-09-04T07:56:17.115Z
updated_at: 2026-09-04T10:58:28.451Z
---
Advance the exact Python submodule pin to the final flowmark 0.8.0 release commit, bump Cargo and parity metadata to 0.4.0/0.8.0, update lockfile, changelog, version history, sync checklist and release notes, commit, push, open the release-prep PR, and land only after all required checks pass.

## Notes

Committed validated candidate as 7b0430d and opened https://github.com/jlevy/flowmark-rs/pull/97. Exact Python gitlink is final merged commit 7dfd0421d483a42dee29edef999f866b04294720. Local source, mapping, security, MSRV, package, cross-corpus, fixed-point, and performance gates pass. Waiting for the complete hosted matrix before merge.
