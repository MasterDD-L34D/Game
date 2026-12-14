---
title: Drift Audit 2026-12-14
date: 2026-12-14
doc_status: active
doc_owner: governance-illuminator
workstream: ops-qa
last_verified: 2026-12-14
source_of_truth: false
language: it
---

# Drift Audit 2026-12-14

## TL;DR

| Metrica | Valore |
|---|---|
| **P0 (critico)** | 1 |
| **P1 (importante)** | 2 |
| **P2 (minore)** | 1 |
| **Auto-fix applicati** | 40 handoff archiviati |
| **BLOCKED** | 4 check (GitHub MCP non disponibile) |
| **PR** | BLOCKED — GitHub MCP tools assenti in questa sessione |

**Stop condition attivata**: `mcp__github__get_me` non trovato in ToolSearch. Check 1 (BACKLOG PR drift), 4 (CI status), 6 (open PR rot), 7 (stale branches) = BLOCKED. Report commesso su branch; PR creation impossibile.

---

## ⛔ BLOCKED (GitHub MCP non disponibile)

| Check | Motivo |
|---|---|
| BACKLOG PR drift (check 1) | mcp__github__list_pull_requests assente |
| CI status su main (check 4) | mcp__github__actions_list assente |
| Open PR rot (check 6) | mcp__github__list_pull_requests assente |
| Stale branches (check 7) | mcp__github__list_branches assente |

---

## P0 — Critico

| ID | Tipo | File | Dettaglio |
|---|---|---|---|
| F-01 | SPRINT_STALE | `CLAUDE.md` | Ultimo sprint: 2026-07-04 → **163 giorni fa** (soglia 14gg). Sezione "🎮 Sprint context" non aggiornata dal luglio 2026. |

**Azione richiesta**: master-dd aggiorna il pointer sprint context in CLAUDE.md con l'handoff attuale.

---

## P1 — Importante

### ADR Proposed stale

| ID | Tipo | File | Data proposta | Giorni aperti |
|---|---|---|---|---|
| F-02 | STALE_ADR | `docs/adr/ADR-2026-07-10-sistema-action-symmetry.md` | 2026-07-10 | 157 |
| F-03 | STALE_ADR | `docs/adr/ADR-2026-07-14-worldgen-data-model.md` | 2026-07-14 | 153 |

Entrambi `status: proposed`, decider `master-dd`. Soglia: 14gg. **Non auto-fixabili**: richiedono decisione owner.

### Handoff stale → AUTO-FIXED ✅

40 file `docs/planning/*handoff*.md` con mtime >45 giorni (tutti giugno–luglio 2026, 160+ giorni) archiviati automaticamente. Vedi changelog sotto.

---

## P2 — Minore

| ID | Tipo | Dettaglio |
|---|---|---|
| F-04 | GOV_WARN | Governance: 718 warning `stale_document` (pre-fix: 733). ~1093/1113 entry con `last_verified` >90gg. Non auto-fixato (bulk-bump senza revisione contenuto = semanticamente scorretto; richiederebbe campagna dedicata). |

---

## Auto-fix changelog

### Handoff archiviation (1 commit)

**40 file** spostati `docs/planning/*handoff*.md` → `docs/archive/historical-snapshots/planning-handoffs/`:

| File | Origine |
|---|---|
| 2026-06-01-goal-coordinator-session-handoff.md | docs/planning/ |
| 2026-06-01-master-goal-handoff.md | docs/planning/ |
| 2026-06-02-full-loop-build-handoff.md | docs/planning/ |
| 2026-06-02-full-loop-fase2-handoff.md | docs/planning/ |
| 2026-06-02-goal-master-session-handoff.md | docs/planning/ |
| 2026-06-02-h2-economy-handoff.md | docs/planning/ |
| 2026-06-04-option-c-handoff.md | docs/planning/ |
| 2026-06-04-session-handoff-optionc-flip.md | docs/planning/ |
| 2026-06-09-lenovo-handoff-item2-item3.md | docs/planning/ |
| 2026-06-09-maintenance-hygiene-handoff.md | docs/planning/ |
| 2026-06-09-reconstruction-residuals-closure-handoff.md | docs/planning/ |
| 2026-06-10-mega-session-closure-handoff.md | docs/planning/ |
| 2026-06-14-issue-2746-coop-ws-closure-handoff.md | docs/planning/ |
| 2026-06-16-session-handoff.md | docs/planning/ |
| 2026-06-17-session-handoff-continuation.md | docs/planning/ |
| 2026-06-17-session-handoff.md | docs/planning/ |
| 2026-06-18-session-handoff.md | docs/planning/ |
| 2026-06-20-pe-ratio-contestedness-switch-handoff.md | docs/planning/ |
| 2026-06-20-session-handoff.md | docs/planning/ |
| 2026-06-22-session-handoff.md | docs/planning/ |
| 2026-06-23-derived-canon-salvage-session-handoff.md | docs/planning/ |
| 2026-06-24-form-pulse-trait-v2-coverage-handoff.md | docs/planning/ |
| 2026-06-29-derived-canon-reproducibility-arc-handoff.md | docs/planning/ |
| 2026-06-29-session-handoff.md | docs/planning/ |
| 2026-06-30-session-handoff-aa01-codex-aisim.md | docs/planning/ |
| 2026-06-30-session-handoff-closeout-residuals.md | docs/planning/ |
| 2026-06-30-session-handoff-lethal-flip-grilling.md | docs/planning/ |
| 2026-06-30-session-handoff-tier2-infra-closeout.md | docs/planning/ |
| 2026-07-01-session-handoff-fc1-tier2-o8-closeout.md | docs/planning/ |
| 2026-07-01-session-handoff-grilling-value-picks-drained.md | docs/planning/ |
| 2026-07-01-session-handoff-spec-f-auth-isolation.md | docs/planning/ |
| 2026-07-01-session-handoff-spec-f-fc1-resync.md | docs/planning/ |
| 2026-07-01-session-handoff-spec-f-import.md | docs/planning/ |
| 2026-07-01-session-handoff-tkt-p6-tier1-spec-f-b4.md | docs/planning/ |
| 2026-07-01-session-handoff-w5-d8-w6-close.md | docs/planning/ |
| 2026-07-01-session-handoff-w5-inc123.md | docs/planning/ |
| 2026-07-01-session-handoff.md | docs/planning/ |
| 2026-07-02-session-handoff-w5-graded-close.md | docs/planning/ |
| 2026-07-03-fase2c-grid-wiring-handoff.md | docs/planning/ |
| 2026-07-04-tkt-p6-ap3-closure-handoff.md | docs/planning/ |

**Collaterali**:
- Registry: 39 vecchie entry `docs/planning/` rimosse + 40 nuove entry `historical_ref` aggiunte
- Cross-ref: 13 doc in `docs/` aggiornati (links docs/planning/ → archive)
- Governance post-fix: `errors=0 warnings=718` (pre-fix: `errors=0 warnings=733`)
- Site links: 0 errori (invariato)

---

## Suggested next actions

| Priorità | Azione | Owner |
|---|---|---|
| P0 | Aggiorna CLAUDE.md "Sprint context" con handoff corrente | master-dd |
| P1 | Decide o ritira ADR-2026-07-10 (Sistema action symmetry) | master-dd |
| P1 | Decide o ritira ADR-2026-07-14 (Worldgen data model) | master-dd |
| P1 | Configura GitHub MCP connector (claude.ai/connect-github) per sbloccare check 1/4/6/7 | master-dd |
| P2 | Campagna stale_document: 718 warning residui. Consulta `docs/guide/docs-governance-stale-lifecycle.md` | governance |
