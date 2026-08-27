---
slug: gbrain-export/fact-3-default-source-structural
type: note
fact_id: "3"
kind: fact
captured: 2026-08-27
provenance: conversation 2026-08-27, gbrain-db-local WSL2 session
---

# gbrain "default" source is structural

Cannot be removed: hard guard `src/commands/sources.ts:603` (backs pre-v0.17 brain). ~35 code sites assume it exists — source resolution tier-6 fallback, OAuth DCR inserts `source_id='default'`, tag sidecars, `sources.default` config key.

Correct pattern: keep it at 0 pages, repoint with `gbrain sources default <id>`, audit strays via `gbrain pages --source default` (should stay 0 forever; anything appearing = routing miss to fix).

---

## Timeline

- 2026-08-27 — verified in source code (conversation, gbrain-db-local WSL2)
