---
title: Drift Audit 2026-11-30
date: 2026-11-30
doc_status: active
doc_owner: governance-illuminator
workstream: ops-qa
last_verified: 2026-11-30
source_of_truth: false
language: it
---

# Drift Audit 2026-11-30

## TL;DR

| Metrica | Valore |
|---|---|
| Data audit | 2026-11-30 |
| CI main | ✅ GREEN (ultimo run 2026-07-14, `success`) |
| Findings totali | 50+ (TRUNCATED a 50) |
| P0 | 0 |
| P1 | 1 (SPRINT_STALE) |
| P2 | 49+ |
| Auto-fix PR | `chore/weekly-drift-audit-2026-11-30` (questo branch) |

> ⚠️ Nota: last commit su main = 2026-07-14. Repo in idle da **139 giorni**. Sprint context non aggiornato da 149 giorni.

---

## Findings P1

### SPRINT_STALE

| File | Ultimo aggiornamento | Età |
|---|---|---|
| `CLAUDE.md` sprint pointer | 2026-07-04 | **149 giorni** |

Sprint context punta a `docs/archive/historical-snapshots/planning-handoffs/2026-07-04-tkt-p6-ap3-closure-handoff.md` (TKT-P6-AP3 CHIUSO). Nessun nuovo sprint registrato da luglio 2026.

**Azione suggerita**: master-dd aggiorna il pointer con l'eventuale sprint attivo o conferma repo in pausa.

---

## Findings P2

### STALE_ADR (2 trovati)

ADR con `status: proposed` e ultimo commit >14 giorni.

| File | Status | Ultimo commit | Età |
|---|---|---|---|
| `docs/adr/ADR-2026-07-10-sistema-action-symmetry.md` | proposed | 2026-07-10 | 143 gg |
| `docs/adr/ADR-2026-07-14-worldgen-data-model.md` | proposed | 2026-07-14 | 139 gg |

**Azione suggerita**: master-dd decide accept/reject o aggiorna le ADR con i progressi.

---

### BACKLOG_DRIFT (nessun STALE_TICKET trovato)

TKT aperti letti in `BACKLOG.md`: tutti i marker `[ ]` sono coerenti con lo stato delle PR citate (nessuna PR merged trovata che risulti ancora open in BACKLOG). Nessun STALE_TICKET flaggato.

TKT owner-gated ancora aperti (per riferimento):

| TKT | Descrizione breve | Gate |
|---|---|---|
| `TKT-SIM-COOP-SEED` | batch-ai-runner non pinna combat RNG | owner + fix backend |
| `TKT-KEEPER-CONTENT-DEBT` | ~138/173 trait solo-keeper senza specie reali | content / master-dd |
| `TKT-KEEPER-VALIDATOR-SCOPE` | scope dir hardcoded in run_all_validators.py | follow-up |
| `TKT-P6` | 17 trait non-combat orphans | design-call |
| `TKT-PERSISTENCE-LAYER` | cross-restart durable state (sblocca I3+I4) | workstream dedicato |

---

### HANDOFF_STALE (89 trovati — TRUNCATED a 50)

Tutti i 89 file `docs/planning/*handoff*.md` hanno ultimo commit git 2026-07-10 (143 giorni > 45 gg soglia). **Auto-fix applicato**: archiviate 49 handoff con nome `2026-04-*` e `2026-05-*` (non referenziate in CLAUDE.md sprint pointer corrente) → `docs/archive/historical-snapshots/planning-handoffs/`.

Handoff **non archiviate** (referenziate in CLAUDE.md o post-giugno 2026, 40 file):

| Gruppo | Esempio |
|---|---|
| Sprint corrente luglio 2026 | `2026-07-04-tkt-p6-ap3-closure-handoff.md` |
| Sprint W5/W6 luglio 2026 | `2026-07-01-session-handoff-w5-inc123.md` (serie) |
| Giugno 2026 close-out | `2026-06-29-closeout-master-plan.md` (serie) |
| Maggio-giugno 2026 | `2026-05-*/2026-06-*` varie |

**Azione suggerita**: prossimo sprint — archiviate le rimanenti handoff pre-luglio 2026 non più referenziate.

---

### PR_ROT (20 trovati)

Open PR senza aggiornamenti >7 giorni (cutoff: 2026-11-23).

| # | Titolo | Ultima update | Età (gg) |
|---|---|---|---|
| #3306 | fix(species): recover rovine_planari | 2026-07-14 | 139 |
| #3308 | weekly drift audit 2026-07-20 | 2026-07-20 | 133 |
| #3309 | weekly drift audit 2026-07-27 | 2026-07-27 | 126 |
| #3310 | weekly drift audit 2026-08-03 | 2026-08-03 | 119 |
| #3311 | weekly drift audit 2026-08-10 | 2026-08-10 | 112 |
| #3312 | weekly drift remediation 2026-08-17 | 2026-08-17 | 105 |
| #3313 | weekly drift remediation 2026-08-24 | 2026-08-24 | 98 |
| #3314 | weekly drift remediation 2026-08-31 | 2026-08-31 | 91 |
| #3315 | weekly drift remediation 2026-09-07 | 2026-09-07 | 84 |
| #3316 | weekly drift remediation 2026-09-14 | 2026-09-14 | 77 |
| #3317 | weekly drift remediation 2026-09-21 | 2026-09-21 | 70 |
| #3318 | weekly drift remediation 2026-09-28 | 2026-09-28 | 63 |
| #3319 | weekly drift remediation 2026-10-05 | 2026-10-05 | 56 |
| #3320 | weekly drift audit 2026-10-12 | 2026-10-12 | 49 |
| #3321 | weekly drift audit 2026-10-19 | 2026-10-19 | 42 |
| #3322 | weekly drift remediation 2026-10-26 | 2026-10-26 | 35 |
| #3323 | weekly drift audit 2026-11-02 | 2026-11-02 | 28 |
| #3324 | weekly drift remediation 2026-11-09 | 2026-11-09 | 21 |
| #3325 | weekly drift remediation 2026-11-16 | 2026-11-16 | 14 |

> ℹ️ Nota: le PR `chore(governance): weekly drift *` si accumulano perché non vengono merge né chiuse. 18 PR di audit aperte = signal strutturale. Considerare un processo di close/merge o di archiviazione automatica dopo N settimane senza attività.

**Azione suggerita**: master-dd chiude o mergia le vecchie weekly drift PR, e decide se continuare la task automatica con questo ritmo.

---

### BRANCH_STALE (campione 10, tutti >30 giorni, nessuna PR open)

| Branch | Ultimo commit | Età (gg) |
|---|---|---|
| `biome/badlands-ptpf-it` | 2025-10-25 | ~401 |
| `aa01/cap-02-tracking-commit` | 2026-04-25 | ~219 |
| `aa01/cap-07-terrain-reactions-wire` | 2026-04-25 | ~219 |
| `autoresearch/coop-broadcast-debrief-payload` | 2026-05-15 | ~199 |
| `auto/mission-console-dist-2026-05-10-1919` | 2026-05-10 | ~204 |
| `claude/d4-ecoyaml` | 2026-05-31 | ~183 |
| `claude/busy-fermat-4cddcb` | 2026-06-30 | ~153 |
| `canon/orphan-biomes-map` | 2026-06-30 | ~153 |
| `ci/flip-derived-guard-enforcing` | 2026-06-30 | ~153 |
| `claude/f1-species-id-normalize` | 2026-07-02 | ~151 |

> Campione rappresentativo. Molti altri branch (aa01/\*, claude/\*, chore/\*) probabilmente stale. Lista completa fuori scope (>50 branch candidati).

**Azione suggerita**: master-dd delete branch stale non più necessari (non auto-fixabile per policy).

---

### GOVERNANCE_WARNINGS

```
errors=0  warnings=687
```

Governance tool (strict) → 0 errori bloccanti. 687 warning = principalmente `stale_document` (campagna stale ridotta da 397 a 362 in sprint luglio 2026, numero aumentato da allora per inattività). Nessun auto-fix applicato (requires HITL review per policy).

---

## Auto-fix changelog

| Fix | Dettaglio | Commit |
|---|---|---|
| `git mv` 49 handoff `2026-04-*/2026-05-*` → archive | Batch move handoff pre-giugno 2026 → `docs/archive/historical-snapshots/planning-handoffs/` | (vedi commit 2 in questo PR) |

---

## Suggested next actions

1. **[master-dd]** Aggiorna sprint pointer in `CLAUDE.md` o conferma repo in pausa consapevole.
2. **[master-dd]** Decide su 2 ADR `proposed` stale (accept / reject / extend).
3. **[master-dd]** Chiude/mergia le 19 PR drift backlog (#3306, #3308–#3325). Considera stop o merge-auto della task schedulata.
4. **[master-dd]** Delete dei ~10+ branch stale (vedi lista sopra).
5. **[next-sprint]** Archivia le rimanenti 40 handoff post-maggio 2026 non più referenziate da sprint attivo.
6. **[next-sprint]** Flip `ci/flip-derived-guard-enforcing` branch → enforing (togli `--warn-only` dal derived-guard CI step, forbidden-path richiede merge manuale).

---

> TRUNCATED at 50 findings (totale reale >50).
