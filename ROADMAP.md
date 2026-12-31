# ROADMAP — AiSwarmBattle

Orchestrace AI swarmu: Go workspace (orchestrator, pkg) + Python LangGraph pipeline `mirrorbooth_retrieval` pro MirrorBooth.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: spí (SPARK „cold")
- Poslední commit 2026-11-17

## Zbývá

- [ ] Fáze 1 Ingest + knowledgebase: ≥80 % top-1000 ShaderToy shaderů, překlad do GLSL ES 3.0, ChromaDB embeddingy, resumable ingest (`Prompts/OPUS_PLAN.md`, ~20 nezaškrtnutých kritérií)
- [ ] Evaluator: `EvalResult` pod 30 s, fuzz harness, kalibrovaný cost model, HTTP API pod zátěží (`Prompts/OPUS_PLAN.md`)
- [ ] Battle: prompt suite v1 (≥50 promptů), orchestrátor, ELO/win-rate, Grafana, `make battle SUITE=v1 RUNS=3` (`Prompts/OPUS_PLAN.md`)
- [ ] `POST /api/v1/shader/request` kontrakt orchestrátoru (`Prompts/ORCHESTRATOR.md`, neověřeno)
- [ ] Odblokování SPARKu přes spark-broker (AiStack `PLAN-spark-scheduler.md` §6; instrukce v `Prompts/01-*.md` jsou zastaralé)

## Poznámky

- Kód existuje jen pro retrieval pipeline; battle/evaluator v repu nejsou.

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
