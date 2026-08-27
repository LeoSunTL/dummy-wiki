---
slug: gbrain-export/fact-4-local-test-env
type: note
fact_id: "4"
kind: fact
captured: 2026-08-27
provenance: conversation 2026-08-27, gbrain-db-local WSL2 session
---

# Leo's local gbrain test env

gbrain 0.46.32.0 via bun on WSL2. PGLite at `~/.gbrain/brain.pglite`. `zhipu:embedding-3` @ 2048 dims. Schema `gbrain-base-v2`.

Sources: `default` (empty, no path) + `dummy-wiki` (clone of github.com/LeoSunTL/dummy-wiki at `~/.gbrain/clones/dummy-wiki`, only 13B README.md, 0 pages — needs real test content). Testing on dummy-wiki deliberately, not default.

Caveat: PGLite single-writer — CLI write commands blocked while `gbrain serve` (MCP) holds lock.

---

## Timeline

- 2026-08-27 — snapshot taken (conversation, gbrain-db-local WSL2)
