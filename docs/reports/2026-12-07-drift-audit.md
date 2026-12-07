---
title: Drift Audit 2026-12-07
date: 2026-12-07
doc_status: active
doc_owner: governance-illuminator
workstream: ops-qa
last_verified: 2026-12-07
source_of_truth: false
language: it
---

# Drift Audit 2026-12-07

## ⚠️ BLOCKED: GitHub Auth

```
gh auth status → "Failed to log in to github.com using token (GH_TOKEN) — invalid"
```

**Passi bloccati**: BACKLOG PR-state check (§1), CI status (§4), Open PR rot (§6), Branch stale (§7).  
**Auto-fix non eseguito**: nessun commit/PR prodotto (stop condition).  
I passi locali (§2 ADR, §3 governance, §4 sprint date, §5 handoff) sono stati completati.

---

## TL;DR

| Metrica | Valore |
|---------|--------|
| Totale findings | **18+** (5 bloccati da gh) |
| P0 | 0 |
| P1 | 1 (SPRINT_STALE) |
| P2 | 17+ |
| Auto-fix applicati | **0** (gh blocked → no PR) |
| PR remediation | **N/A** (gh blocked) |

---

## Findings P1

### SPRINT_STALE

| Campo | Valore |
|-------|--------|
| File | `CLAUDE.md` |
| Ultimo aggiornamento sprint | 2026-07-04 |
| Giorni fa | **156** (soglia 14) |
| Azione consigliata | Aggiornare sezione `## 🎮 Sprint context` con stato corrente |

---

## Findings P2

### STALE_ADR (6 ADR in `draft` da 150+ giorni)

| ADR | Status | Commit git |
|-----|--------|-----------|
| `ADR-2026-04-26-cross-bioma-worldstate-persistence.md` | draft | 2026-07-10 (150d) |
| `ADR-2026-04-26-multi-stage-encounter-schema.md` | draft | 2026-07-10 (150d) |
| `ADR-2026-04-26-parley-outcome-enum.md` | draft | 2026-07-10 (150d) |
| `ADR-2026-05-04-ennea-taxonomy-canonical.md` | draft | 2026-07-10 (150d) |
| `ADR-2026-05-10-mutation-auto-trigger-evaluator.md` | draft | 2026-07-10 (150d) |
| `ADR-2026-05-10-trait-editor-angularjs-migration.md` | draft | 2026-07-10 (150d) |

> Azione: master-dd promuove a `active` / `accepted` oppure `superseded` se obsoleto.

---

### STALE_DOC (725 warning, 296 con scadenza >90 giorni fa)

Governance checker: **errors=0, warnings=725** (codice `stale_document`).

Campione >90d overdue (top 10 per urgenza):

| File | Giorni scaduto |
|------|----------------|
| `docs/planning/2026-06-20-session-handoff.md` | 156 |
| `CHANGELOG.md` | 154 |
| `docs/process/web_handoff.md` | 150 |
| `docs/process/trait_review.md` | 150 |
| `docs/process/training/trait_style_session.md` | 150 |
| `docs/process/ticket-2025-10-27-playwright-deploy-checks.md` | 150 |
| `docs/process/sprint-2026-04-25-parallel-validation.md` | 150 |
| `docs/process/sprint-2026-04-24-playtest-prep.md` | 150 |
| `docs/process/sentience_rollout_plan.md` | 150 |
| `docs/process/qa_hud.md` | 150 |

> 296/725 stale scaduti >90d fa. Auto-fix (bump `last_verified`) non eseguito: gh blocked.

---

### FRONTMATTER_REGISTRY_MISMATCH (3)

| File | Mismatch |
|------|----------|
| `docs/adr/ADR-2026-04-16-session-engine-round-migration.md` | `last_verified`: frontmatter=2026-07-05, registry=2026-06-06 |
| `docs/archive/historical-snapshots/planning-handoffs/2026-05-09-fase1-2-handoff-next-session.md` | `doc_status`: frontmatter=active, registry=historical_ref |
| `docs/archive/historical-snapshots/planning-handoffs/2026-05-09-sera-k4-b-4task-handoff.md` | `doc_status`: frontmatter=active, registry=historical_ref |

---

### BROKEN_DOC_PIN (3)

| Pin path | Citato da |
|----------|-----------|
| `docs/planning/2026-04-27-skiv-personal-sprint-handoff.md` | `tools/py/batch_calibrate_skiv_solo_pack.py:13` |
| `docs/planning/2026-05-07-cutover-handoff-alternative-qa.md` | `tools/ts/tests/playwright/phone/phase-flow-ws.spec.ts:794` |
| `docs/planning/2026-05-10-tkt-bond-hud-surface-frontend-handoff.md` | `apps/backend/services/combat/bondReactionTrigger.js:275` |

> File referenced in codice/test non esistono su disco. Aggiornare path o rimuovere riferimento.

---

### HANDOFF_STALE (39 file in `docs/planning/` con >45 giorni)

Auto-fix (git mv → `docs/archive/historical-snapshots/planning-handoffs/`) **non eseguito**: gh blocked.

Top 20 candidati:

| File | Giorni git |
|------|-----------|
| `2026-07-04-tkt-p6-ap3-closure-handoff.md` | 150 |
| `2026-07-03-fase2c-grid-wiring-handoff.md` | 150 |
| `2026-07-02-session-handoff-w5-graded-close.md` | 150 |
| `2026-07-01-session-handoff.md` | 150 |
| `2026-07-01-session-handoff-w5-inc123.md` | 150 |
| `2026-07-01-session-handoff-w5-d8-w6-close.md` | 150 |
| `2026-07-01-session-handoff-tkt-p6-tier1-spec-f-b4.md` | 150 |
| `2026-07-01-session-handoff-spec-f-import.md` | 150 |
| `2026-07-01-session-handoff-spec-f-fc1-resync.md` | 150 |
| `2026-07-01-session-handoff-spec-f-auth-isolation.md` | 150 |
| `2026-07-01-session-handoff-grilling-value-picks-drained.md` | 150 |
| `2026-07-01-session-handoff-fc1-tier2-o8-closeout.md` | 150 |
| `2026-06-30-session-handoff-tier2-infra-closeout.md` | 150 |
| `2026-06-30-session-handoff-lethal-flip-grilling.md` | 150 |
| `2026-06-30-session-handoff-closeout-residuals.md` | 150 |
| `2026-06-30-session-handoff-aa01-codex-aisim.md` | 150 |
| `2026-06-29-session-handoff.md` | 150 |
| `2026-06-29-derived-canon-reproducibility-arc-handoff.md` | 150 |
| `2026-06-24-form-pulse-trait-v2-coverage-handoff.md` | 150 |
| `2026-06-23-derived-canon-salvage-session-handoff.md` | 150 |

_(39 totali — lista completa in `git log` su `docs/planning/*handoff*`)_

---

## Passi BLOCCATI da gh auth

| Passo | Stato | Motivo |
|-------|-------|--------|
| §1 BACKLOG PR-state check | BLOCKED | `gh pr view` richiede auth |
| §4 CI status check (main) | BLOCKED | `gh run list` richiede auth |
| §6 Open PR rot (>7d) | BLOCKED | `gh pr list` richiede auth |
| §7 Stale remote branches | BLOCKED | `gh api repos/…/branches` richiede auth |

---

## Auto-fix changelog

Nessun auto-fix eseguito (gh non autenticato → stop condition).

---

## Suggested next actions

| Priorità | Azione |
|----------|--------|
| P1 | Aggiornare `CLAUDE.md` sprint context (156d stale) |
| P2 | Rinnovare `GH_TOKEN` / riconnettere GitHub account per sbloccare i 4 passi gh-dipendenti e rieseguire l'audit completo |
| P2 | Promuovere o supersedere 6 ADR draft (150d stale) |
| P2 | Muovere 39 handoff >45d a `docs/archive/historical-snapshots/planning-handoffs/` |
| P2 | Correggere 3 broken doc pins in codice sorgente |
| P2 | Allineare 2 mismatch `doc_status` (frontmatter vs registry) per i file già archiviati |
| P3 | Campagna `last_verified` bump sui 296 stale >90d (batch, ticket separato) |
