# Open questions

Spec gaps found while scaffolding, `As of 2026-10-22`. Swarm rule (spec §13): **ambiguity is filed as an issue to the spec owner, never guessed.** Each row is a GitHub issue labelled `spec:decision` or `spec:ambiguity` on milestone **M0**. Resolved → fix the spec in the same PR, delete the row.

## Decisions (spec §14 "Open choices")

All §14 decisions are resolved in the spec: D1 (SQLite-only store, §7), D3 (decidable proof fragment, §10) and D4 (`fill` deferred, §11/§13/§14).

## Grammar and lexing (spec §2)

| ID | Gap | Why it blocks WP A |
|---|---|---|

## Packages

K2 resolved in [spec §13](v0.1.md#13-swarm-work-packages-and-milestones) ([#19](https://github.com/developerz-ai/tessera/issues/19)): WP J owns registry-free git resolution, hashing, content-addressed storage, lockfile and audit; discovery is an optional git short-name-to-URL index, not required for dependency resolution.
