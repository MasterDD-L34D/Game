---
title: Drift Audit 2026-12-21
date: 2026-12-21
doc_status: active
doc_owner: governance-illuminator
workstream: ops-qa
last_verified: 2026-12-21
source_of_truth: false
language: it
---

# Drift Audit 2026-12-21

## TL;DR

**BLOCKED: GitHub MCP tools (`mcp__github__*`) non disponibili in questa sessione.** `ToolSearch` (select esatto + keyword `github`) non ha trovato nessun tool GitHub. Stop condition attivata: nessun audit eseguito, nessuna PR aperta, nessun auto-fix.

| Sev | Count |
|-----|-------|
| P0  | 1 (audit non eseguibile) |
| P1  | 0 |
| P2  | 0 |

PR: nessuna.

## Findings

### P0

| ID | Finding | Dettaglio |
|----|---------|-----------|
| BLOCKED | GitHub MCP assente | `mcp__github__get_me` e tool correlati non caricabili. Check 1, 4 (CI), 6, 7 richiedono GitHub; check 2, 3, 5 erano eseguibili in locale ma l'istruzione impone STOP. |

### P1 / P2

Nessuno (audit non eseguito).

## Auto-fix changelog

Nessuno.

## Suggested next actions

- Verificare che il connettore GitHub MCP sia abilitato per la routine "Evo-Tactics weekly drift auditor".
- Rilanciare la routine dopo il fix.
