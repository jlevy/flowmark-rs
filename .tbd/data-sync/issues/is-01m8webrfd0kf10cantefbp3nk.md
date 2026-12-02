---
type: is
id: is-01m8webrfd0kf10cantefbp3nk
title: Preserve CommonMark container boundaries for multi-paragraph quotes and protected HTML
kind: bug
status: closed
priority: 1
version: 3
delegate: codex@spud10
labels: []
dependencies: []
hold: null
hold_until: null
review: null
created_at: 2026-12-02T22:35:19.399Z
updated_at: 2026-12-02T22:45:28.891Z
started_at: 2026-12-02T22:35:48.133Z
closed_at: 2026-12-02T22:45:28.890Z
close_reason: "Implemented in Flowmark Rust PR #104 with cross-platform tests and verified CI."
resolution: null
duplicate_of: null
---
A leading quote in a list repeats its bullet on each later paragraph. The protected-block bridge also removes authored separator lines around inline Markdown in quoted HTML and space-indented list gaps. Restore structural parity with the Python reference and cover both ordinary CommonMark cases.
