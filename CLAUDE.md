# CLAUDE.md — Icon-Spine

The git control plane. State, queue, ledger, specs, skills — the shared substrate that Bree,
cloud Routines, and Cowork all read and write. See `SYSTEM.md` for the full design; this file
is the hot cache every run reads first.

> Kept under ~100 lines by design (per `SYSTEM.md` §3.2) — the ~30 most-used people, terms, and
> active projects, not the whole picture. Deep context lives in `memory/`.

## The one line

A git control plane (this repo) carries instructions and state; a Drive data plane (IconCore)
holds source and deliverables; three operators (Bree, Routines, Cowork) act on them under one
set of strict rules.

## Operating constitution — the 15 rules

See `SYSTEM.md` §4 for the full text. Summary, always in force:

1. Read before write. 2. Append, don't overwrite. 3. Typed queue only. 4. One artifact per
boundary. 5. Control plane = git, data plane = Drive. 6. Branch discipline (`claude/*`, no
auto-merge). 7. Status handshake (`pending → claimed → done`). 8. No silent scope — new work
gets a new queue item. 9. Staff are read-only. 10. Human gates on anything irreversible or
external. 11. Promotion path ends at David's review. 12. Provenance always. 13. Memory created
on first contact. 14. Routine budget is scarce — every scheduled fire is named. 15. Skills
migrate in from icon-work-os; they aren't rebuilt from scratch.

## Isolation

Work domain only — same rule as icon-work-os. Never mix Work and Personal. No IconCore data
duplicated here; read it live through Cowork/Bree, never copied into git.

## Hot cache — people, terms, active projects

*Empty at genesis.* Populated from real use per rule 13 (create-if-missing) — not invented
ahead of need. As entries accumulate here past ~30, the oldest/least-used demote to
`memory/people/`, `memory/projects/`, or `memory/glossary.md`.

## Current state

Phase 0 scaffold, staged from icon-work-os on 2026-07-01. Nothing live yet. See `SYSTEM.md` §5
for the build sequence and which phase is active.
