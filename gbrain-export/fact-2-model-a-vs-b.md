---
slug: gbrain-export/fact-2-model-a-vs-b
type: note
fact_id: "2"
kind: commitment
captured: 2026-08-27
provenance: conversation 2026-08-27, gbrain-db-local WSL2 session
---

# gbrain company deployment: Model A vs B — decision: Model A

**Model A** = separate sources (shared/customers/internal git repos) + OAuth client per teammate with `--source` (write, one only) + `--federated-read` (read list). Isolation SQL-enforced. Needs Postgres/Supabase + `gbrain serve --http --bind 0.0.0.0` + TLS.

**Model B** = one source `default` with `partners/<slug>/` folders, ONE fat agent serves everyone via Telegram, no per-user OAuth. Read isolation NONE within source. Writes can be server-enforced via `--bound-slug-prefixes`.

**Decision: Model A.** Setup walkthrough started (8 steps: DB backend, sources, migrate, HTTP expose, OAuth clients, teammate wiring, verification, crons). Source: `docs/tutorials/company-brain.md`.

---

## Timeline

- 2026-08-27 — decided Model A (conversation, gbrain-db-local WSL2)
