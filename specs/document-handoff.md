# Document Handoff Protocol

**Status:** v1, adapted from David's Document Handoff Protocol brainstorm (30 Jun 2026).
**Scope:** Track-B business deliverables only (`SYSTEM.md` §2.3) — the sub-schema for how one
document moves through the pipeline. Referenced from `SYSTEM.md`, not merged into it.

## Why this exists as its own spec

`SYSTEM.md`'s queue schema is deliberately generic: `pending → claimed → done` (rule 7). A
Track-B document actually moves through five finer states before it's genuinely done. Rather
than bloat the generic queue schema, this spec defines the finer pipeline as a `doc_state`
detail carried *inside* a Track-B queue item while it's `claimed` — the queue-level status
handshake (rule 7) still governs who owns the item and when it's picked up.

```
queue status:  pending ──────────── claimed ──────────────────────────── done
doc_state:                REQUESTED → DRAFTED → FINE-TUNED → APPROVED → DELIVERED
```

## The five states

| State | Actor | What happens |
|---|---|---|
| **REQUESTED** | Triage / PM / David | Queue item created, target IconCore path resolved. |
| **DRAFTED** | Bree / local Claude Code | Produces v1 at the local path. |
| **FINE-TUNED** | Cowork | Edits the *same* file in place — no copy, no new path. |
| **APPROVED** | David (any device) | Reviews the synced copy — a read, safe from any device. |
| **DELIVERED** | David / Bree | Send / share — human-gated (rule 10). |

Each transition is a commit (`commit: drafted`, `commit: ready`, `commit: finetuned`,
`commit: approved`, `commit: delivered + provenance`) in Icon-Spine. **Git carries the signal;
IconCore carries the payload** — "ready for the next step" is a commit, never "a file appeared
in a folder."

## Rule 1 — one production host

Everything that produces or edits a document runs on the Mac Mini, against the same IconCore
mirror. Laptop and phone are thin clients — review and approve, don't produce. No device
boundary between DRAFTED and FINE-TUNED means no race.

## Rule 2 — git signals, IconCore delivers

Commits are atomic; Drive sync is not. The DRAFTED → FINE-TUNED → APPROVED handshake must run
on Icon-Spine commits, never on watching a Drive folder for a file to appear.

## The failure this prevents

**Old break:** Bree wrote to Drive on the Mini → Cowork read it on the laptop, mid-sync → stale
read / conflicted copy. Two writers, one sync boundary, no coordination. Rule 1 removes the
device boundary between the two writers; rule 2 makes the handoff a git event instead of a
filesystem race.

## Not yet applicable

This spec describes Bree/Cowork coordination on the Mac Mini. Nothing in Icon-Spine's Phase 0–2
exercises it yet — it becomes relevant once Cowork is actually producing Track-B deliverables
(`SYSTEM.md` Phase 1 onward). Keep it here as the reference for when that wiring starts, not as
something to build against today.
