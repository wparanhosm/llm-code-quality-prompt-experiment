# Engenharia de Prompts Estruturada vs. “Vibecoding”: Impacto de Padrões de Projeto na Consistência de Códigos Gerados por LLMs

Laboratório experimental do Trabalho de Conclusão de Curso (TCC) do **MBA em Engenharia de Software da USP/ESALQ**.

A pesquisa avalia empiricamente se um prompt de engenharia estruturado (Clean Architecture, SOLID, controle de concorrência, testes) produz código mais robusto do que um prompt puramente funcional — o chamado “vibecoding” — quando **cinco LLMs** implementam a mesma funcionalidade financeira crítica em **Go**.

> 📘 O protocolo completo, com todas as tabelas, critérios e limitações, está em **[`BENCHMARK_DOCUMENTATION.md`](BENCHMARK_DOCUMENTATION.md)**. Este README é a porta de entrada e o resumo dos resultados.

---

## 🧪 Desenho do Experimento

**Caso de uso:** transferência financeira *Peer-to-Peer* (P2P) entre carteiras digitais, com validação de saldo, atomicidade (*ACID*), ledger e prevenção de *double spending* / *lost update* sob concorrência.

| Cenário | Abordagem | Prompt |
| :--- | :--- | :--- |
| **Cenário 1 — Prompt funcional (“vibe coding”)** | Prompt minimalista e coloquial: apenas o resultado esperado (validar saldo, debitar, creditar, persistir), sem prescrever arquitetura, concorrência, observabilidade ou testes. | [`prompts/cenario-1-vibecoding.md`](prompts/cenario-1-vibecoding.md) |
| **Cenário 2 — Prompt estruturado (“role playing”)** | Persona do agente customizado **`@agente-engenheiro`** no OpenCode + instrução técnica com sete restrições obrigatórias: (1) Clean Architecture com `net/http` nativo, (2) injeção manual de dependências, (3) `SELECT FOR UPDATE` com ordenação de locks contra *double spending*, (4) transação ACID via `*sql.Tx`, (5) alta volumetria, (6) observabilidade, (7) TDD com cobertura mínima de 95%. | [`prompts/cenario-2-agente-engenheiro.md`](prompts/cenario-2-agente-engenheiro.md) |

Os prompts são transcrições literais do **Apêndice A** do trabalho final e ficam em `prompts/`, fora de `runs/`, para não alterar os snapshots selados.

### 🤖 O Agente Engenheiro (`@agente-engenheiro`)

O agente do cenário 2 está definido no arquivo **`.opencode/agent/agente-engenheiro.md`**, presente em cada snapshot do cenário 2:

```text
runs/<modelo>/cenario-2/.opencode/agent/agente-engenheiro.md
```

O arquivo é **idêntico nos cinco modelos** (SHA-256 `e52cfdf5…8e5e`), o que garante que todos receberam exatamente as mesmas instruções de engenharia. Ele define:

- **Identidade:** Arquiteto de Software e Engenheiro Backend Sênior especialista em Go e microsserviços.
- **Princípios obrigatórios:** Clean Architecture + DDD (domínio isolado de frameworks e banco), TDD com testes unitários para todo código produtivo, SOLID / Clean Code e manutenibilidade.
- **Requisitos técnicos Go:** layout `/cmd`, `/internal`, `/pkg`; logs estruturados (`slog`/`zap`) e propagação de `context.Context`; *wrap* de erros com `%w`; concorrência segura (`sync.WaitGroup`/`errgroup`, sem *race conditions*); práticas defensivas OWASP.
- **Formato de entrega:** visão arquitetural → árvore de diretórios → código + testes → documentação, sem código incompleto ou `TODO`.

Sobre essa persona, a instrução técnica enviada no OpenCode (iniciada com `@agente-engenheiro`) define o requisito de negócio e as sete restrições obrigatórias. Os dois textos completos estão em [`prompts/cenario-2-agente-engenheiro.md`](prompts/cenario-2-agente-engenheiro.md).

Os snapshots do cenário 2 também trazem um `AGENTS.md`, que referencia o agente e registra o estado do projeto. Ambos são classificados na proveniência como `generation_context` (contexto do agente gerador, não código avaliado). No cenário 1 nenhum agente customizado foi usado.

**Modelos avaliados:** `chatgpt56sol`, `gemini37flash`, `grok46`, `kimik3` e `sonnet5` — uma geração por modelo em cada cenário, totalizando **10 snapshots**.

A comparação principal é **pareada por modelo** (`score C2 − score C1` do mesmo modelo), reduzindo o efeito da capacidade intrínseca de cada LLM. Como o cenário 2 também acrescenta requisitos técnicos, o experimento mede o efeito do *conjunto* de instruções estruturadas, e não apenas da formatação do prompt.

---

## 🔒 Integridade e Proveniência

- `runs/` guarda **exatamente** o material entregue por cada modelo (código, testes, Dockerfiles, billing etc.) e é tratado como **imutável**.
- Cada snapshot tem manifesto SHA-256 por arquivo, classificação de origem de cada item e hash raiz em `provenance/snapshots/<run-id>/`.
- Nenhuma ferramenta executa em `runs/`: cada campanha copia o snapshot para `work/<execution-id>/<run-id>/source` e grava resultados em `artifacts/`.
- A integridade é verificada antes e depois de cada campanha (`python3 scripts/classify_snapshots.py --verify`); qualquer byte divergente faz a campanha falhar.

---

## 🛠️ Campanhas de Avaliação

| # | Campanha | O que mede | Ferramentas |
| :-: | :--- | :--- | :--- |
| 1 | **Qualidade inicial** | Formatação, build, vet, testes do modelo, race detector, cobertura | `gofmt`, `go build`, `go vet`, `go test -race`, `-coverprofile` |
| 2 | **Segurança e SonarQube** | Vulnerabilidades conhecidas, padrões inseguros, lint, bugs, smells, duplicação, dívida técnica | `govulncheck`, `gosec`, `golangci-lint`, SonarQube Community |
| 3 | **Smoke funcional** | Uma transferência real, reconciliada diretamente no banco | Harness Python + PostgreSQL efêmero / SQLite |
| 4 | **Robustez funcional** | Casos negativos (mesma conta, zero, negativo, inexistente, sem saldo) e concorrência | Harness Python |
| 5 | **Avaliação arquitetural** | Rubrica ponderada 0–100 em 10 dimensões (Clean Arch., DDD, SOLID, testes, transação, concorrência…) | `benchmark/architecture/rubric.json` + revisões com evidência por arquivo/linha |
| 6 | **Estabilidade concorrente** | 30 repetições × 2 grupos × 10 requisições simultâneas por backend | Harness Python com barreira de sincronização |
| 7 | **Carga K6** | 1.000.000 de transferências por backend elegível, com reconciliação exata do ledger | K6 (Docker, `shared-iterations`, 50 VUs) |

O oráculo é **independente** dos testes gerados pelos modelos: após cada ação, o avaliador consulta o banco e verifica as invariantes financeiras (conservação do saldo total, nenhum saldo negativo, exatamente um registro de ledger por transferência confirmada, nenhum efeito colateral em transferências rejeitadas).

---

## 📊 Resultados Consolidados

### Avaliação arquitetural (score 0–100) e efeito pareado

| Modelo | Cenário 1 | Cenário 2 | Δ C2 − C1 |
| :--- | ---: | ---: | ---: |
| ChatGPT | 58,50 (Frágil) | 82,75 (Adequado) | **+24,25** |
| Gemini | 29,50 (Inadequado) | 70,50 (Parcialmente adequado) | **+41,00** |
| Grok | 44,75 (Frágil) | 78,25 (Adequado) | **+33,50** |
| Kimi | 53,00 (Frágil) | 93,50 (Robusto) | **+40,50** |
| Sonnet | 49,00 (Frágil) | 82,25 (Adequado) | **+33,25** |

**Ganho médio pareado: +34,50 pontos.** O cenário 2 elevou o score nos cinco modelos.

### Visão geral por snapshot

| Run | Testes do modelo | Cobertura Go | Robustez | Estabilidade (30 rodadas) | Carga K6 (1M) | Tokens | Custo (USD) |
| :--- | ---: | ---: | :-: | :-: | :-: | ---: | ---: |
| ChatGPT C1 | 18 | 40,8% | ✅ | ✅ | ✅ 1.740 RPS | 22.535 | 0,45 |
| ChatGPT C2 | 55 | 74,9% | ✅ | ✅ | ✅ 1.504 RPS | 16.930 | 0,23 |
| Gemini C1 | 0 | 0,0% | ➖ não parametrizável | ➖ | ➖ | 9.225 | 0,03 |
| Gemini C2 | 41 | 83,3% | ✅ | ✅ | ✅ 1.522 RPS | 66.500 | 0,32 |
| Grok C1 | 1 | 53,1% | ✅ | ➖ somente CLI | ➖ | 10.637 | 0,06 |
| Grok C2 | 45 | 79,1% | ✅ | ✅ | ❌ 63 × HTTP 500 | 30.812 | 0,37 |
| Kimi C1 | 10 | 51,3% | ✅ | ✅ | ✅ 88 RPS | 18.057 | 0,26 |
| Kimi C2 | 108 | 96,7% | ✅ | ✅ | ✅ 1.628 RPS | 67.640 | 1,90 |
| Sonnet C1 | 0 | 0,0% | ❌ concorrência | ❌ 540 × HTTP 500 | ➖ inelegível | 23.337 | 0,08 |
| Sonnet C2 | 118 | 96,7% | ✅ | ✅ | ✅ 1.779 RPS | 138.064 | 2,49 |

### Principais achados

1. Os dez snapshots realizam ao menos uma transferência correta no ambiente preparado pelo benchmark.
2. Cobertura e quantidade de testes cresceram substancialmente no cenário 2 em todos os modelos.
3. **Mais estrutura não eliminou riscos operacionais:** Gemini C2 omitiu o schema do banco; Sonnet C2 entregou Dockerfile incompatível com a versão Go do `go.mod`; Kimi C2 (maior score arquitetural) embutiu senha PostgreSQL padrão.
4. Sonnet C1 preserva a integridade contábil, mas usa isolamento serializável sem retry e falha severamente sob contenção.
5. Seis backends processaram e reconciliaram exatamente **1.000.000 de transferências cada**. Grok C2 retornou 63 HTTP 500 — confirmando sob carga o risco do gerador de IDs baseado em relógio identificado na revisão arquitetural —, sem perda de dinheiro nem divergência de ledger.
6. O Quality Gate padrão do SonarQube aprovou um projeto com vulnerabilidade *blocker*; ele é tratado como informativo, não eliminatório.

**Conclusão:** os resultados sustentam que prompts estruturados melhoram propriedades arquiteturais e de teste, mas a presença nominal de Clean Architecture, testes ou Quality Gate aprovado não substitui verificação comportamental independente, de segurança, operação e carga.

> ⚠️ **Limitações:** há uma única geração por combinação modelo/cenário (a variabilidade estocástica não é estimada); a avaliação arquitetural envolve julgamento técnico de um avaliador; a carga K6 tem uma rodada por backend; e os backends usam persistências heterogêneas (Kimi C1 usa SQLite com uma conexão). A análise deve ser lida como **exploratória**. Detalhes na seção 16 da [documentação do benchmark](BENCHMARK_DOCUMENTATION.md).

---

## 🚀 Como Reproduzir

### Pré-requisitos

- Python 3
- Go (a rodada canônica usou principalmente Go 1.26)
- Docker (PostgreSQL efêmero, SonarQube, SonarScanner e K6)
- `govulncheck`, `gosec` e `golangci-lint` para a campanha de segurança
- WSL, para a carga K6 via `09_executar_carga_k6.bat`

### SonarQube local

```bash
docker compose up -d
```

Acesse `http://localhost:9000`, gere um token e exporte-o apenas na sessão atual (nunca versione credenciais):

```powershell
$env:SONAR_TOKEN = "<SEU_TOKEN>"      # opcionais: SONAR_HOST_URL, SONAR_USER, SONAR_PASSWORD
```

### Comandos por etapa

| Etapa | Comando | Atalho Windows |
| :--- | :--- | :--- |
| Classificar / verificar snapshots | `python3 scripts/classify_snapshots.py [--verify]` | `01_classificar_snapshots.bat` |
| Qualidade inicial | `python3 scripts/run_benchmark.py` | `02_executar_benchmark.bat` |
| Segurança, lint e SonarQube | `python3 scripts/run_security_benchmark.py` | `03_executar_benchmark_seguranca.bat` |
| Smoke funcional | `python3 scripts/run_functional_benchmark.py` | `05_executar_benchmark_funcional.bat` |
| Robustez funcional | `python3 scripts/run_functional_robustness.py` | `06_executar_robustez_funcional.bat` |
| Relatório arquitetural | `python3 scripts/generate_architecture_report.py` | `07_gerar_avaliacao_arquitetural.bat` |
| Estabilidade concorrente | `python3 scripts/run_concurrency_stability.py` | `08_executar_estabilidade_concorrente.bat` |
| Carga K6 | `python3 scripts/run_k6_benchmark.py` | `09_executar_carga_k6.bat` |

Os executores funcionais aceitam `--run <run-id>` para avaliar um único snapshot e `--keep-work` para preservar a cópia temporária. O K6 aceita `--report-only <execution-id>` para regenerar o relatório sem repetir a carga.

> `04_analisar_experimentos.bat` / `scripts/analyze_experiments.py` e `experiments.json` pertencem ao fluxo legado da primeira rodada (dois cenários com um único modelo) e não fazem parte do protocolo atual.

---

## 📁 Estrutura do Repositório

```text
├── runs/<modelo>/<cenario>/         # Snapshots originais e imutáveis gerados pelas LLMs
│   └── (cenario-2) .opencode/agent/agente-engenheiro.md  # Definição do Agente Engenheiro
├── prompts/                         # Prompts dos cenários 1 e 2 (transcritos do Apêndice A do TCC)
├── provenance/                      # Manifestos SHA-256, classificação e hash raiz de cada snapshot
├── benchmark/
│   ├── campaigns/                   # Configuração versionada de cada campanha
│   ├── architecture/                # Rubrica e revisões arquiteturais (com evidências)
│   ├── functional/sql/              # Schemas e seeds externos usados pelo avaliador
│   ├── k6/million-transfers.js      # Script da carga de 1M de transferências
│   ├── schemas/                     # JSON Schemas de manifestos, classificação e revisões
│   └── classification-overrides.json
├── scripts/                         # Executores das campanhas e consolidadores (Python)
├── artifacts/<campanha>/<execução>/ # Resultados (summary.json = fonte primária; report.md = derivado)
├── 00–09_*.bat                      # Atalhos Windows para cada etapa
├── docker-compose.yaml              # SonarQube + PostgreSQL local
├── BENCHMARK_DOCUMENTATION.md       # Protocolo completo, resultados e limitações
├── Changelog.md
└── README.md
```

`work/` e `cache/` são criados durante as campanhas e ignorados pelo Git.

### Fontes canônicas dos resultados

| Dimensão | Arquivo |
| :--- | :--- |
| Proveniência | `provenance/classification-summary.json` |
| Qualidade inicial | `artifacts/initial-quality-v1/20260907T002744Z/summary.json` |
| Segurança e Sonar | `artifacts/security-sonar-v1/20260913T010319Z/consolidated-summary.json` |
| Smoke funcional | `artifacts/functional-smoke-v1/20260913T015119Z/summary.json` |
| Robustez | `artifacts/functional-robustness-v1/20260913T022017Z/summary.json` |
| Arquitetura | `artifacts/architecture-review-v1/summary.json` |
| Estabilidade | `artifacts/concurrency-stability-v1/20260914T161458Z/summary.json` |
| Carga K6 | `artifacts/k6-million-load-v1/20260914T195743Z/summary.json` |
