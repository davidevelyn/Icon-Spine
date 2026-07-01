# memory/ — contextual memory

Deep contextual storage, per `SYSTEM.md` §3.2. Distinct from `/state` (operational, current
truth) — this is *decoding* context: who people are, what terms mean, what's been learned.

- **`people/{name}.md`** — one file per relationship. Role, contact preference, reporting line,
  notes. Mutable current truth, same discipline as a state file.
- **`projects/{name}.md`** — lightweight decoding context per project: codename, key people,
  one-line status. Not the same as `/state/projects/` (operational truth) — these can
  cross-reference each other but serve different jobs.
- **`context/`** — company-wide reference: tools, teams, processes.
- **`glossary.md`** — the full decoder ring; everything not promoted to `CLAUDE.md`'s hot cache.
- **`self-enhancement.md`** — append-only log of lessons learned about working with David.
  Never edited or trimmed, same discipline as the ledger.

**Create-if-missing (rule 13):** before acting for or about a person, project, or term, check
here first. Not there? Create it from a template and populate what's known from the current
interaction. No single memory-maintenance owner — whoever meets the contact first does the
creating.

Empty at genesis. Nothing here is invented ahead of real use.
