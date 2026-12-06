# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Sincronizado `Changelog.md` com todo o histórico de commits e Pull Requests até o PR #9 (2026-12-06).

---

## [main] - 2026-12-06

> PR #10 (`feature/final-project` → `develop`) e PR #9 (`develop` → `main`)
> Commits: `a35fab7` (2026-09-20) → `9ccefec` → `c270089` (2026-12-06)

### Added
- Adicionados os snapshots imutáveis de **5 LLMs × 2 cenários** em `runs/<modelo>/<cenario>/` (`chatgpt56sol`, `gemini37flash`, `grok46`, `kimik3`, `sonnet5`), gerados via OpenCode. Os snapshots do cenário 2 incluem o agente `@agente-engenheiro` (`.opencode/agent/agente-engenheiro.md`) e os metadados de billing (tempo, tokens e custo).
- Adicionada a camada de proveniência em `provenance/`: manifesto SHA-256 por arquivo, classificação de origem e hash raiz de cada snapshot (`scripts/classify_snapshots.py`, com modo `--verify` executado antes e depois de cada campanha para garantir que nenhum benchmark altere os artefatos gerados).
- Adicionadas as configurações versionadas das campanhas em `benchmark/campaigns/`: qualidade inicial, segurança/SonarQube, smoke funcional, robustez funcional, estabilidade concorrente e carga K6 de 1.000.000 de requisições.
- Adicionada a rubrica de avaliação arquitetural ponderada (`benchmark/architecture/rubric.json`) e as revisões das 10 execuções com evidências por arquivo/linha (`benchmark/architecture/reviews.json`).
- Adicionados schemas e seeds SQL externos do avaliador (`benchmark/functional/sql/`), o script de carga `benchmark/k6/million-transfers.js`, os JSON Schemas de manifesto, classificação e revisão (`benchmark/schemas/`) e as regras `benchmark/classification-overrides.json`.
- Adicionados os executores Python em `scripts/`: `run_benchmark.py`, `run_security_benchmark.py`, `consolidate_security_report.py`, `recover_security_results.py`, `run_functional_benchmark.py`, `run_functional_robustness.py`, `generate_architecture_report.py`, `run_concurrency_stability.py`, `run_k6_benchmark.py` e `analyze_experiments.py`.
- Adicionados os atalhos Windows `00_executar_todos.bat` a `09_executar_carga_k6.bat`.
- Adicionados os resultados de todas as campanhas em `artifacts/` (`summary.json` como fonte primária e `report.md` derivado).
- Adicionado `BENCHMARK_DOCUMENTATION.md` com o protocolo completo, resultados, riscos por execução e limitações metodológicas.
- Adicionados `docker-compose.yaml` (SonarQube + PostgreSQL local) e `experiments.json` (matriz configurável de modelos e cenários, hoje parte do fluxo legado).
- Adicionado o ADR-002 em `.agents/decisions.md`: matriz configurável de modelos e cenários com análise local automatizada, substituindo o Langfuse pelo custo nativo do OpenCode.
- Adicionada a pasta `prompts/` com os prompts dos cenários 1 e 2 (persona do `@agente-engenheiro` + instrução técnica), transcritos literalmente do Apêndice A do TCC.

### Changed
- Reescrito `README.md` para refletir o benchmark atual: desenho experimental, Agente Engenheiro, integridade e proveniência, 7 campanhas de avaliação, resultados consolidados (ganho arquitetural médio pareado de +34,50 pontos), limitações, instruções de reprodução e estrutura do repositório.
- Template de ADR em `.agents/decisions.md` passou a registrar a execução OpenCode (modelo, cenário e custo) em vez do trace ID do Langfuse.
- `.gitignore` passou a ignorar perfis de cobertura (`coverage`, `coverage_*`, `coverage.out`) e os diretórios temporários `work/` e `cache/` do benchmark.

### Removed
- Removidos os diretórios `cenario-1-vibecoding/` e `cenario-2-agente-engenheiro/` da rodada preliminar (modelo único), substituídos pelos snapshots em `runs/`.
- Removidos `sync_traces.py`, `.agents/system_instruction.md` e os arquivos `trace_langfuse.json`, eliminando a dependência do Langfuse.

---

## [develop] - 2026-06-07

> PR #8 (`feature/code-generation` → `develop`)
> Commits: `880cff2` → `e887aa5`

### Added
- Gerado `cenario-1-vibecoding/sonar_output.json`: métricas SonarQube extraídas via API REST após execução do `sonar-scanner-cli` (Docker) — coverage 72.7%, bugs 0, vulnerabilidades 0, code smells 2, complexidade ciclomática 29, complexidade cognitiva 18, dívida técnica 12 min.
- Gerado `cenario-2-agente-engenheiro/sonar_output.json`: métricas SonarQube extraídas via API REST — coverage 87.7%, bugs 0, vulnerabilidades 0, code smells 1, complexidade ciclomática 81, complexidade cognitiva 63, dívida técnica 10 min.
- Adicionados arquivos `sonar-project.properties` em ambos os cenários para configuração do scanner local.

### Changed
- Atualizado `README.md` com seção de Resultados SonarQube (Rodada 1 — 2026-06-07): tabela comparativa completa com as métricas extraídas dos `sonar_output.json` de ambos os cenários e análise dos destaques.
- Atualizado `README.md` com dados reais da branch: modelos e temperaturas efetivamente usados, resultados dos testes de ambos os cenários, estrutura completa de arquivos do repositório e tabela comparativa de métricas apuradas.
- Atualizado `Changelog.md` para refletir o histórico completo de commits.
- Removida do `README.md` a tabela preliminar de resultados de 2026-06-04, mantendo apenas a Rodada 1 consolidada (`e887aa5`).

### Removed
- Removido `cenario-2-agente-engenheiro/coverage.out` do versionamento (`e887aa5`).

---

## [develop] - 2026-06-04

> Commit: `be027a1` — `:test_tube: feat: add AI-generated scenarios 1 and 2 for LLM code quality experiment`

### Added
- Adicionado `cenario-1-vibecoding/`: implementação Pix P2P em Go gerada por IA (`claude-opus-4-5-20260415`, temp. 1.0) com abordagem vibe coding — DDD + SQLite puro (`modernc.org/sqlite`); inclui `domain/`, `infra/`, `service/`, `main.go`, `main_test.go` (5 testes, 100% PASS), `prompt.txt`, `trace_langfuse.json` e `decisions.md` (ADR-001).
- Adicionado `cenario-2-agente-engenheiro/`: implementação P2P Transfer em Go gerada por IA (`claude-opus-4-5-20260415`) com prompt estruturado de engenharia — Clean Architecture (Domain, Usecase, Infra, Delivery), PostgreSQL com bloqueio pessimista (`SELECT FOR UPDATE`), `TxManager` via `context.Value`, structured JSON logs (`log/slog`) e `net/http` puro; 47 testes, 97.6% de cobertura global, race detector limpo.
- Adicionado `.agents/decisions.md`: template de instrução para o agente registrar ADRs com metadados de LLM, trace ID e resultado de testes.
- Adicionado `.agents/system_instruction.md`: instrução para o agente gerar/atualizar `trace_langfuse.json` com spans por tentativa (Self-Correction Loop), tokens e timestamps ISO-8601.
- Adicionado `sync_traces.py`: script Python para sincronização de traces locais com a plataforma Langfuse.

---

## [main] - 2026-06-04

> Commits: `b1fedbd` → `b10fe9d` → `0d09e45` → `f841da4`

### Added
- Criado `README.md` com documentação científica do laboratório experimental (TCC MBA USP/ESALQ).
- Criado `Changelog.md` para rastreamento de alterações do projeto.
- Adicionado `.gitignore` para ignorar variáveis de ambiente e arquivos temporários.
- Configurado Git Flow localmente (branches `main` e `develop`).
- Criado `.github/CODEOWNERS` para definir ownership padrão e exigir revisão de código nas branches protegidas.
- Criado `.github/workflows/auto-pr.yml` com criação automática de Pull Request de `develop` → `main`.

### Changed
- Expandido `.github/workflows/auto-pr.yml` para suportar também branches `feature/*` → `develop`, com título de PR dinâmico baseado no nome da feature.
