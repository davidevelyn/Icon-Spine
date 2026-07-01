# ledger/ — append-only event history

Per `SYSTEM.md` §3.1. One file per domain: `<domain>.ndjson`. Events, not summaries. Written at
the **end** of every run. Never edited, never deleted (rule 2).

The ledger is the *cold* tier of memory — the full history, compacted on demand into a *warm*
rolling summary, archived not deleted. The *hot* tier is the matching file in `/state`.

Empty at genesis. First entries land with Phase 2 (morning-session as Routine #1).
