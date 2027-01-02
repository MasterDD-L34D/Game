---
title: AGENTS.md – Bootstrap per Codex
doc_status: active
doc_owner: platform-docs
workstream: cross-cutting
last_verified: 2026-06-06
source_of_truth: false
language: it-en
review_cycle_days: 14
---

# AGENTS.md – Bootstrap per Codex

Progetto: Game / Evo Tactics

Questo file reindirizza Codex al sistema di orchestrazione completo del progetto.

> **2026-06-06 re-verify**: bootstrap ancora valido come indice non-SOT.
> Per stato corrente, branch, comandi e guardrail live prevalgono `CLAUDE.md`,
> `COMPACT_CONTEXT.md`, `docs/planning/2026-06-06-evo-tactics-kl-operational-matrix.md`
> e il registry governance.

## Istruzioni principali per gli agenti AI

Quando Codex lavora in questo repository:

1. **Leggi e applica il profilo di avvio**:
   .ai/BOOT_PROFILE.md

## Quick start / Indice rapido

- **Punto d’ingresso unico**: usa questo file come indice. Per l’avvio completo leggi `.ai/BOOT_PROFILE.md`; per domande rapide resta su questa pagina e segui la tabella qui sotto.
- **Mappa dei documenti attivati da BOOT_PROFILE** (obbligatori → identità e routing; opzionali → strumenti avanzati):
  - Obbligatori: `agent_constitution.md` (principi di sicurezza), `agent.md` (comportamento operativo), `agents/agents_index.json` + `router.md` (instradamento automatico), `.ai/GLOBAL_PROFILE.md` (stile e vincoli globali).
  - Opzionali: `docs/COMMAND_LIBRARY.md` (macro-comandi), `docs/pipelines/GOLDEN_PATH.md` e `docs/PIPELINE_TEMPLATES.md` (pipeline). Se non servono macro-comandi, puoi saltarli.
- **Ridondanze ridotte**: ogni documento ora rimanda a questa sezione per il bootstrap. Consulta i file specifici solo quando devi approfondire (es. sintassi dei comandi → Command Library; logica di routing → router.md).
- **Percorso consigliato**: 1) leggi questa sezione, 2) apri `.ai/BOOT_PROFILE.md` per l’avvio completo oppure usa il “profilo light” indicato lì, 3) passa ai documenti opzionali solo se richiesto dal task.
- **Eccezione per task semplici**: se il task rispetta i criteri di rischio basso/patch < 20 righe/nessuna dipendenza (vedi `docs/PIPELINE_TEMPLATES.md` → MINI_PIPELINE_SEMPLICE), puoi seguire la mini-pipeline a 2 step senza caricare il Golden Path.

2. Questo attiva in automatico:

- agent_constitution.md
- agent.md
- agents/agents_index.json
- router.md
- .ai/GLOBAL_PROFILE.md
- docs/COMMAND_LIBRARY.md
- docs/PIPELINE_TEMPLATES.md
- docs/pipelines/GOLDEN_PATH.md

3. Attiva inoltre:

- STRICT MODE operativo
- ROUTER AUTOMATICO
- interpretazione della Command Library

## Entrata suggerita per l’operatore umano

All’inizio della sessione Codex:
Per favore leggi e applica .ai/BOOT_PROFILE.md.
Conferma quando l’ambiente è pronto.

## Riusa prima di costruire

Prima di costruire un sistema nuovo: cerca nel repo uno esistente da riusare o estendere (grep dei nomi, cartella dei sistemi, documenti di design). Se ne esiste uno simile, estendilo; se costruisci comunque un sistema nuovo, scrivi nella PR perche' il vecchio non basta.

**Prompt di controllo:**
> Rivedi l'architettura del codice e indica le aree da consolidare o ottimizzare:
> cosa, perche' in parole semplici, e il rischio per il progetto.
> Cerca soprattutto sistemi duplicati.
