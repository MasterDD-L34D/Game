---
title: Drift Audit 2026-12-28
date: 2026-12-28
doc_status: active
doc_owner: governance-illuminator
workstream: ops-qa
last_verified: 2026-12-28
source_of_truth: false
language: it
---

# Drift Audit 2026-12-28

**BLOCKED: GitHub MCP tools (`mcp__github__*`) non disponibili in questa sessione.**

## TL;DR

| Voce | Stato |
| --- | --- |
| Totale finding | 0 (audit non eseguito) |
| P0 / P1 / P2 | n/a |
| PR | nessuna (stop condition) |

`ToolSearch select:mcp__github__get_me,...` → "No matching deferred tools found". Ricerca keyword `github pull request` → nessun tool GitHub. Stop condition del task: MCP GitHub mancante → report BLOCKED, niente PR. `gh` CLI NON usata (token non valido per config).

## Findings P0/P1/P2

Nessuno. Check 1 (BACKLOG PR state), 4 (CI main), 6 (PR rot), 7 (branch stale) richiedono GitHub MCP → non eseguiti. Check locali 2, 3, 5 non eseguiti: audit parziale evitato per non produrre report fuorviante.

## Auto-fix changelog

Nessun auto-fix applicato.

## Suggested next actions

1. Verificare che il connector GitHub MCP sia abilitato per la routine "Evo-Tactics weekly drift auditor".
2. Rilanciare il task dopo il fix.
3. Opzionale: far eseguire i check locali (ADR staleness, governance, handoff) senza GitHub.
