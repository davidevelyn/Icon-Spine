# Icon-Spine — System Blueprint

**Status:** v1 (adapted from David's System Blueprint v2, 30 Jun 2026) · **Owner:** David Evelyn
**Purpose of this document:** the single authoritative description of the system — what it is,
the rules for operating inside it, and the ordered steps to build it. This file lives at the
root of Icon-Spine. When the design changes, this file changes. The conversation is not the
design; *this* is.

> Adapted from the original brainstorm, 2026-07-01: the control-plane repo is named
> **Icon-Spine**, not IconCore — IconCore stays the Google Drive truth store, as it's already
> used across icon-work-os. See `ideas/iconspine.md` in icon-work-os for the full decision log.

---

## 0. The one line

> A **git control plane** (Icon-Spine) carries instructions and state; a **Drive data plane**
> (IconCore) holds source and deliverables; **three operators** (Bree, Routines, Cowork) act on
> them under one set of strict rules. Memory lives in the substrate, not in any session.

If a decision ever contradicts that line, the line wins until this document is changed.

---

## 1. Load-bearing assumptions — override these first

These are the decisions everything else rests on. If any is wrong, fix it *here* before
building. This block exists so disagreement becomes a one-line edit, not another design
conversation.

| # | Assumption | Override if… |
|---|------------|--------------|
| A1 | Git (Icon-Spine) is the control plane (state, queue, ledger, specs, skills). | You have a reason git can't be the shared writable store for all operators. |
| A2 | Google Drive (mirrored under `~/` on the Mac Mini, i.e. IconCore) is the data plane (source wikis + finished deliverables). | The mirror path moves outside home, or you stop using Drive as the substrate. |
| A3 | Cloud Routines **never** write Drive directly — Drive writes go through Cowork on the Mac. | The Drive connector gains reliable create/modify/organise (today it is read-only, ~5 MB cap). |
| A4 | Bree stays the always-on operator; staff agents run on a **separate** gateway. | Bree's protective skills stop killing spawned agents. |
| A5 | The heartbeat (morning-session) is the first loop we harden, before anything else. | A different loop is higher-leverage to prove the path. |
| A6 | Relationship and memory files (`memory/people/`, etc.) carry no access boundary beyond normal repo clone access. | Staff get repo access before this is resolved — then scoped access (sparse-checkout or a restricted folder) is needed first. |
| A7 | icon-work-os's proven skills (email-drafter, call-scheduler, diary-manager, recruiter, gates) migrate into Icon-Spine's `/skills` over time, on the existing migration loop — not rebuilt from scratch. | A clean break turns out cheaper than migrating the working set. |

---

## 2. Architecture

### 2.1 Two planes
- **Control plane = Icon-Spine (git repo).** The brain's scratchpad and message bus. Writable
  by *every* operator, including cloud. Holds: `CLAUDE.md`, `memory/`, `/state`, `/queue`,
  `/ledger`, `/specs`, `/skills`, and this file. Commit history is the second-order audit trail.
- **Data plane = IconCore (Google Drive, local mirror).** The body's filesystem. Holds the
  life-domain wikis, live project files, and finished deliverables. Written **only by local
  operators** (Bree, Cowork). Read by cloud via connector when needed.

The planes meet at exactly one place: operators on the Mac keep a **local clone of Icon-Spine**
that they `pull` before acting and `push` after. That clone is the bridge.

### 2.2 Operators (thin runtimes, interchangeable)
| Operator | Home | Role | Writes to |
|----------|------|------|-----------|
| **Bree** (OpenClaw) | Mac Mini | Always-on operator + source-data owner. WhatsApp line, local machine, relationships, live files. The front desk. | IconCore (source) + Icon-Spine (state/events) |
| **Routines** (Claude Code) | Anthropic cloud | Autonomous engine + dispatcher. Decides work, writes typed instructions, produces **system assets**. Triggers: schedule / API / GitHub. **Scarce: 5–25 scheduled fires/day total per account, plan-dependent — see rule 14.** | Icon-Spine only |
| **Cowork** | Mac Mini | Producer of **business deliverables**. Pulls `/queue`, runs Icon skills, writes finished work to IconCore. | IconCore (output) + Icon-Spine (status) |
| **Claude** (strategic seat) | chat | Design, architecture, docs like this one. Not in the runtime loop. | — |
| **Staff agents** | Mac Mini, separate gateway | Scoped function agents (Ashleigh → Alexandre → Tim). Read-only on IconCore. | Icon-Spine (scoped) |

### 2.3 Two tracks — route every job by destination
- **Track A — System assets** (specs, skills, task-work methodology): Routine produces and
  commits end-to-end in Icon-Spine. **Never touches IconCore.**
- **Track B — Business deliverables** (quotes, dispatch, plans, staff instructions): Routine →
  Icon-Spine `/queue` → Cowork → IconCore.

Routing a Track-A job through Cowork is over-engineering. Routing a Track-B job's Drive write
through a cloud Routine is impossible by A3. Always check the destination first.

---

## 3. Memory model — the thing that ends the redefinition tax

Memory is **data architecture**, not prompt design. Every operator obeys this or the
cross-session amnesia returns. Two kinds of memory, two different shapes — don't conflate them:
**operational** (what's true right now for a project or job) and **contextual** (who people
are, what terms mean, what's been learned about working with David).

### 3.1 Operational memory — state and ledger

- **State file** (`/state/<domain>.md` or `.json`) — current truth only. Small, typed, the
  *only* mutable record. Read at the **start** of every run.
- **Event ledger** (`/ledger/<domain>.ndjson`) — append-only. Events, not summaries. Written at
  the **end** of every run. Never edited, never deleted.
- **Three tiers, so nothing re-reads everything:**
  - *Hot* — the current state file (verbatim).
  - *Warm* — a rolling summary regenerated from recent events (decisions, open items).
  - *Cold* — the full ledger, compacted on demand, archived not deleted.
- **Write rule:** durable + reusable → state or ledger. Volatile, local to one task, or
  low-confidence → session only. Writing junk to permanent memory is how a system hoards
  mistakes for weeks.

### 3.2 Contextual memory — `CLAUDE.md` + `memory/`

This is Claude Code's native pattern — use it as-is rather than reinventing a bespoke schema.

- **`CLAUDE.md`** (repo root) — hot cache. Holds the operating constitution (§4) plus the ~30
  most-used people, terms, and active projects. Kept under ~100 lines so every run can afford
  to read it in full, every time.
- **`memory/people/{name}.md`** — one file per relationship. Role, contact preference,
  reporting line, notes. **Mutable current truth**, same discipline as a state file.
- **`memory/projects/{name}.md`** — lightweight *decoding* context per project: codename, key
  people, one-line status. Not the same file as `/state/projects/` — that's operational truth.
  These two can cross-reference each other but serve different jobs.
- **`memory/context/`** — company-wide reference: tools, teams, processes.
- **`memory/glossary.md`** — the full decoder ring; everything not promoted to the `CLAUDE.md`
  hot cache.
- **`memory/self-enhancement.md`** — a running log of lessons learned about working with David
  specifically. **Append-only**, like the ledger — the point is a visible history of
  corrections over time, not a single current snapshot.

**Create-if-missing is a rule, not a hope (rule 13).** Before acting for or about a person,
project, or term, check the relevant file first. Not there? Create it from a template and
populate what's known from the current interaction. Whichever operator meets the contact first
does the creating — there is no single memory-maintenance owner.

### 3.3 Queue item schema (typed, never free prose)
```
id:        q-2026-0630-001
status:    pending | claimed | done | failed
track:     A | B
owner:     routines | cowork | bree | staff:<name>
target:    <Icon-Spine path for A, IconCore path for B>
created:   2026-06-30T08:00:00Z
claimed:   <ts or null>
done:      <ts or null>
spec:      <one line of intent + link to /specs file if any>
```
A queue item is a contract. If it can't be expressed as fields, it isn't ready to be queued.

---

## 4. Operating constitution — strict rules

These are testable. A run either obeys them or it is a bug.

1. **Read before write.** Every run reads the relevant state file first. Never act on stale context.
2. **Append, don't overwrite.** Events go to the ledger append-only. State files are the only mutable truth, updated transactionally.
3. **Typed queue only.** Instructions are structured (§3.3). No free-prose work orders.
4. **One artifact per boundary.** An agent is defined around a stable output + its inputs, never a topic.
5. **Control plane = Icon-Spine, data plane = IconCore.** Cloud writes only to Icon-Spine. IconCore is written only by local operators.
6. **Branch discipline.** Routines push only to `claude/*` branches. Nothing auto-merges to `main` without review.
7. **Status handshake.** `pending → claimed → done`. Only the claiming operator advances an item. Stale claims time out and return to `pending`.
8. **No silent scope.** An agent that finds work outside its slice **writes a new queue item** — it does not expand its own run.
9. **Staff are read-only.** Staff agents never write IconCore source, never touch anything outside their function Project, and run on a gateway separate from Bree.
10. **Human gates.** Anything irreversible or external-facing — sending email, publishing, deleting, changing permissions, payments — stops for David. No exceptions inside an autonomous run.
11. **Promotion path.** snapshot → deepwork → David review → promotion request → Bree action. David reviews result, risk, action — not plumbing.
12. **Provenance always.** Every deliverable records which agent, which queue item, which commit produced it.
13. **Memory is created on first contact.** Any operator meeting a new person, project, or term checks `memory/` first; if no file exists, it creates one from template before proceeding (§3.2). No designated memory-maintenance owner — whoever's there does it.
14. **Routine budget is scarce and named.** Scheduled Routine fires are capped per account (5–25/day, plan-dependent) — not per routine. Every scheduled fire must be a deliberate, named allocation. Prefer consolidating checks into fewer routines over one routine per small task. Use one-off manual runs for testing — they don't draw from the daily cap.
15. **Skills migrate in, they aren't rebuilt.** A skill proven in icon-work-os ports into Icon-Spine via the existing loop (clean contract → verify cross-operator → freeze the old) — it isn't redesigned from scratch on arrival unless the migration itself surfaces a real problem.

---

## 5. Build sequence — ordered, each phase has a Definition of Done

Do not start a phase until the previous one's DoD is true. The DoD is the only thing that says
a phase is finished.

### Phase 0 — Repo genesis
Create Icon-Spine. Scaffold: `SYSTEM.md` (this file), `CLAUDE.md` (operating constitution §4 +
hot-cache memory per §3.2), `memory/` (people, projects, context, glossary, self-enhancement),
`/state`, `/queue`, `/ledger`, `/specs`, `/skills`.
**DoD:** repo exists; Mac Mini has a local clone that pulls and pushes; this blueprint is
committed.

### Phase 1 — Wire the plane boundary
Confirm the IconCore mirror sits under `~/` on the Mac and Cowork can read/write it. Confirm a
cloud Routine can write Icon-Spine and read IconCore.
**DoD:** a Routine writes one test queue item to Icon-Spine → Cowork pulls it on the Mac → a
dummy `.docx` lands in the IconCore output folder → status flips to `done`. End to end, no
manual step.

### Phase 2 — First real loop: morning-session as Routine #1
The heartbeat. Scheduled Routine reads the ledger, produces the morning instruction set,
Cowork executes Track-B items, ledger updated.
**DoD:** runs five consecutive days with zero manual repair.

### Phase 3 — Migrate icon-work-os's first proven skill
Pick one live icon-work-os skill (email-drafter or call-scheduler are the most proven). Port it
into Icon-Spine's `/skills` as queue-driven, on the existing migration loop.
**DoD:** the skill runs from Icon-Spine's queue, produces the same result it did in
icon-work-os, provenance recorded, icon-work-os's copy frozen (not deleted — kept for history).

### Phase 4 — Promote one Track-B business skill end-to-end
From the migration backlog (see icon-work-os's `ideas/iconspine.md`, decision 5): pick
`daily-dispatch` or `quote-boq`. Make it queue-driven Track B.
**DoD:** the job is requested via a queue item, Cowork produces it to IconCore, provenance
recorded.

### Phase 5 — Methodology track lands in Icon-Spine (Track A)
The task-work spec build with Jason. First spec written against a real Icon estimate.
**DoD:** one task-work spec committed, versioned, reviewed via PR.

### Phase 6 — Staff pilot
Ashleigh first. Separate gateway, read-only IconCore, one function Project.
**DoD:** Ashleigh's agent produces one real output through the queue without touching anything
outside its scope.

### Phase 7 — Hardening
Stale-claim timeouts, ledger compaction, backup verification, recovery drill.
**DoD:** kill a run mid-flight; the system recovers to a clean state from the ledger with no
corruption.

---

## 6. Where it gets fucked — named failure modes and recovery

The point is not to avoid these. It is to make each one *contained and recoverable*.

| Failure | Why it's contained |
|---------|--------------------|
| Half-written queue item picked up | Atomic write + status handshake (rule 7) — nothing is read until `pending` is set. |
| Two operators grab the same item | Single-claimer rule + claim timeout (rule 7). |
| Cloud tries to write IconCore | Forbidden by design (A3); the work routes through the queue to Cowork instead. |
| Ledger bloat | Periodic compaction to warm summary; cold ledger archived, never deleted (§3). |
| Mac Mini asleep / offline | Cloud Routine still fires and queues; Cowork catches up on next wake. |
| Bree kills a spawned staff agent | Staff run on a separate gateway (rule 9). |
| Agent drifts / expands scope | Rule 8 + provenance audit (rule 12) catches it. |
| Any single bad run | State is externalised and events are append-only — replay or inspect the ledger. One artifact breaks, not the system. |
| Routine hits the daily cap, scheduled fire silently skipped | Named budget allocation (rule 14) keeps fires deliberate; a missing day shows up as a gap in the ledger, not a silent failure nobody notices. |
| icon-work-os and Icon-Spine drift into two skill libraries | Rule 15 — migrate, don't re-invent; icon-work-os's copy freezes the moment Icon-Spine's version goes live. |

---

## 7. Canonical glossary — so terms stop drifting

- **Icon-Spine** — the git control-plane repo. State, queue, ledger, specs, skills.
- **IconCore** — the Google Drive mirror, the data plane. Source wikis + finished deliverables. Unchanged from its existing meaning in icon-work-os.
- **Control plane** — Icon-Spine.
- **Data plane** — IconCore.
- **Operator** — a thin runtime that acts on the substrate (Bree, Routines, Cowork, staff). Interchangeable.
- **Substrate** — the two planes together. The system's memory.
- **Queue item** — a typed work contract (§3.3).
- **State file** — current truth, mutable, read first.
- **Ledger** — append-only event history, written last.
- **Track A / Track B** — system assets vs IconCore-bound deliverables (§2.3).
- **Gateway** — an OpenClaw runtime instance hosting an operator.
- **`CLAUDE.md`** — repo-root hot cache: operating constitution + top ~30 people/terms/projects (§3.2).
- **`memory/`** — deep contextual storage: people, projects, context, glossary, self-enhancement (§3.2).
- **Relationship file** — `memory/people/{name}.md`. Mutable current truth about one person.
- **Self-enhancement log** — `memory/self-enhancement.md`. Append-only lessons learned about working with David.
- **Routine budget** — the daily cap on scheduled Routine fires per account (rule 14).
- **icon-work-os** — the existing skill-proving repo. Feeds Icon-Spine's `/skills` via migration (rule 15), not retired until that migration is substantially complete.

---

## 8. Change log
- **v1 (2026-07-01):** adapted from David's System Blueprint v2 (30 Jun 2026) during a working
  session on the brainstorm docs. Renames the control-plane repo from "IconCore" to
  **Icon-Spine**, resolving a name collision with the existing Drive truth store. Adds A7 and
  rule 15 (icon-work-os migration path). Splits the original Phase 3 into a new Phase 3
  (migrate icon-work-os's first proven skill) and Phase 4 (promote a Track-B business skill),
  renumbering the rest. Otherwise unchanged from the original — see icon-work-os's
  `ideas/iconspine.md` for the full decision trail.
