# queue/ — typed work contracts

Per `SYSTEM.md` §3.3. Every item is structured — no free-prose work orders (rule 3).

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

**Status handshake (rule 7):** `pending → claimed → done`. Only the claiming operator advances
an item. Stale claims time out and return to `pending`. If an item can't be expressed as these
fields, it isn't ready to be queued.

Empty at genesis. First real item lands with Phase 1 (plane-boundary test).
