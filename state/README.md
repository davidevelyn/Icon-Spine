# state/ — operational memory, current truth

Per `SYSTEM.md` §3.1. One file per domain: `<domain>.md` or `.json`. Current truth only —
small, typed, the *only* mutable record in the operational-memory pair (the other half is
`/ledger`, append-only).

Read at the **start** of every run. Updated transactionally, never appended to — that's the
ledger's job.

Empty at genesis. First state file lands with Phase 2 (morning-session as Routine #1).
