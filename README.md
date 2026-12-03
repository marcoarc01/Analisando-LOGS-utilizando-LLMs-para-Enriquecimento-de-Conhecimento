# Detecção de Anomalias em Logs de Microsserviços usando LLMs para Enriquecimento de Conhecimento

TCC sobre detecção e diagnóstico de anomalias em logs de microsserviços, avaliando se o conhecimento especialista do framework LUK (gerado por LLMs) se transfere para outro domínio.

## Visão geral

O ambiente tem dois serviços: uma API em FastAPI e um serviço em Go. Uma stack de observabilidade coleta logs, métricas e traces dos dois. O k6 gera uma carga constante na API. Em cada execução, um orquestrador injeta uma falha por 120 segundos: estresse de CPU no serviço Go, latência de rede pelo Toxiproxy ou as duas juntas. Depois, os logs da execução são exportados do Loki. Um pipeline transforma esses logs em janelas de 30 segundos com rótulo. As janelas são usadas para treinar e comparar modelos em duas tarefas: detecção (janela normal ou anômala) e diagnóstico (normal, CPU, rede ou combinada).

## Arquitetura

```text
Caminho das requisições
  k6 --HTTP--> application-api (FastAPI, :8000) --HTTP--> toxiproxy (:8666) --> stresser-app (Go, :8080)

Logs
  application-api e stresser-app --stdout JSON--> Docker --> Promtail --> Loki --> Grafana

Métricas
  application-api e stresser-app --/metrics--> Prometheus --> Grafana
  k6 --remote write--> Prometheus

Traces
  stresser-app --OTLP--> OpenTelemetry Collector --> Tempo --> Grafana
```

Serviços do `docker-compose.yml`:

| Serviço | Imagem | Portas no host | Papel |
| --- | --- | --- | --- |
| application-api | construída de `application-api/` (fixada por digest) | 8000 | API FastAPI com `/products`, `/orders`, `/health`, `/live`, `/ready` e `/metrics`. Consulta o serviço Go (`GET /api/state`) passando pelo Toxiproxy. Cota de 1 CPU. |
| toxiproxy | ghcr.io/shopify/toxiproxy:2.12.0 | 127.0.0.1:8474 (API de controle) | Proxy `stresser` (porta 8666) entre a API e o serviço Go. Usado para injetar latência de rede. Seus logs não vão para o Loki. |
| stresser-app | construída de `stresser-app/` (fixada por digest) | 8080 | Serviço Go com `/api/state`, `/api/stress`, `/health`, `/metrics` e uma página de controle em `/`. Gera o estresse de CPU. Cota de 1 CPU. |
| prometheus | prom/prometheus:v3.11.0 | 9090 | Coleta as métricas dos dois serviços a cada 5 s e recebe as métricas do k6 por remote write. |
| grafana | grafana/grafana:12.4.2 | 3000 | Painéis. Fontes de dados e o painel "Stresser App" vêm de `grafana/provisioning/`. |
| loki | grafana/loki:2.9.3 | 3100 | Armazena os logs. |
| promtail | grafana/promtail:2.9.3 | nenhuma | Lê os logs dos containers e envia ao Loki só as linhas com `service` igual a `application-api` ou `stresser-app`. |
| tempo | grafana/tempo:2.3.1 | 3200 | Armazena os traces. |
| otel-collector | otel/opentelemetry-collector-contrib:0.91.0 | 4317, 4318, 8888 | Recebe traces por OTLP e envia ao Tempo. |
| k6 | grafana/k6:1.8.1 | nenhuma | Só sobe com o perfil `loadtest`. Executa `load-tests/baseline.js`. |

### Carga

O script `load-tests/baseline.js` usa taxa de chegada constante em quatro fluxos: `GET /products`, `POST /orders`, `GET /health` e um fluxo de pedidos inválidos (respostas 404 e 422, que não consultam o Go). Cada requisição leva os headers `X-Request-ID` e `X-Experiment-Run-ID`. O identificador da execução é um UUID v4 neutro, que não revela a condição. A semente do k6 (`K6_SEED`) torna os intervalos entre chegadas reproduzíveis. O launcher `load-tests/run.py` impede duas execuções do k6 ao mesmo tempo. Os detalhes estão em [load-tests/README.md](load-tests/README.md).

### Injeção de falhas

- CPU: o orquestrador envia `POST /api/stress` com `{"level": N}` ao stresser-app. No modo `duty` (definido no compose), uma goroutine por processador fica ocupada N% de cada ciclo de 100 ms.
- Rede: o orquestrador cria um toxic `latency` no proxy `stresser` pela API do Toxiproxy. A latência é 0,25 vez o timeout da consulta ao Go (rede lenta) ou 1,25 vez (timeout de rede). O jitter é 15% da latência.

Condições da coleta oficial (`CONDITIONS` em `dataset-extractor/orchestrator.py`):

| Condição | CPU | Rede | Repetições |
| --- | --- | --- | --- |
| baseline | 0 | sem toxic | 15 |
| cpu92, cpu100 | 92, 100 | sem toxic | 5 cada |
| net_slow | 0 | lenta | 5 |
| net_timeout | 0 | timeout | 5 |
| cpu75_net_slow, cpu92_net_slow, cpu100_net_slow | 75, 92, 100 | lenta | 5 cada |

Cada execução dura 360 s. A falha começa entre 60 s e 180 s, dura 120 s e é removida.

### Orquestrador e exportador

`dataset-extractor/orchestrator.py` conduz as execuções. Antes de cada uma, ele verifica:

- se os nove serviços estão ativos;
- se o stress está em 0 e não há toxic;
- se o Loki está pronto e os alvos do Prometheus estão ativos;
- se as imagens em execução têm o digest fixado no compose;
- no modo `official`, se a árvore Git está limpa.

Depois, ele recria a application-api com uma semente própria da execução, inicia o k6, aplica e remove a falha nos tempos previstos e limpa o estado. Nos modos `official` e `validation`, uma guarda de calibração de 120 s roda antes de cada bloco.

`dataset-extractor/exporter.py` não tem linha de comando própria. O orquestrador o chama no fim de cada execução. Ele consulta o Loki em janelas de 30 s, mantém só as linhas JSON da execução, remove duplicatas e grava `raw/<experiment_run_id>.jsonl`. O orquestrador também grava `control/<id>-phases.json`, uma linha em `control/runs.csv` e os hashes em `control/manifest.sha256`. Uma execução só é válida se, entre outros critérios, o k6 terminar sem erro, não houver iterações descartadas e cada consulta da API ao Go tiver exatamente um registro no Go.

## Estrutura do repositório

| Pasta | Conteúdo |
| --- | --- |
| `application-api/` | Serviço FastAPI, Dockerfile, dependências e testes (`tests/`). |
| `stresser-app/` | Serviço Go com o motor de estresse de CPU, métricas, logs, traces, página de controle e testes. |
| `toxiproxy/` | Configuração do proxy entre a API e o serviço Go. |
| `prometheus/`, `loki/`, `promtail/`, `tempo/`, `otel-collector/`, `grafana/` | Configuração da stack de observabilidade. |
| `load-tests/` | Script do k6, launcher `run.py`, teste do script e documentação da validação manual. |
| `dataset-extractor/` | Orquestrador das execuções, exportador do Loki, scripts de calibração, pilotos e teste da regra de rótulos. |
| `pipeline/` | Divisão, sanitização, Drain, janelas e rótulos. Os arquivos com sufixo `_v2` geram o dataset final. |
| `models/common/` | Leitura dos dados, métricas e texto de cada janela para os modelos de linguagem. |
| `models/cenario1/` | Regra simples e TF-IDF + Random Forest na detecção. |
| `models/cenario2/` | Fine-tuning do BERT-base na detecção. |
| `models/exploratorio/` | Estudos de viabilidade. |
| `models/avaliacao_ampliada/` | Rótulos de causa, sorteios de baixos recursos, pré-registro, modelos clássicos, modelos de linguagem (BERT-base, controle 2b e LUK) e comparação final. |

### Código de versões anteriores

Parte do código é de versões anteriores e não faz parte dos resultados finais:

- `pipeline/` sem sufixo `_v2` (`split_runs.py`, `sanitize.py`, `drain_templates.py`, `build_windows.py`, os `verify_*.py` e os testes correspondentes) gerou o dataset v1. As etapas `_v2` ainda importam funções desses arquivos.
- `models/common/data.py`, `models/cenario1/cenario1.py` e `models/exploratorio/dificuldade.py` foram feitos para o dataset v1. Os dois primeiros ainda são reutilizados pelo código v2.
- `application-api/app/degradation.py` implementa a política sintética de atrasos e erros 500/503 do v1. `application-api/app/config.py` usa essa política por padrão. Ela só fica desligada pelo `DEGRADATION_POLICY=off` do compose. Se a API rodar fora do compose, é preciso definir essa variável.
- `dataset-extractor/calibrate_cpu_prod.py`, `pilot_cpu_real.py`, `validate_v2.py` e `explore_levels.py` são de calibração e pilotos. Eles não geram o dataset oficial. `label_test.py` testou a regra de rótulos, e suas funções são reutilizadas por `pipeline/build_labels_v2.py`.
- `load-tests/README.md` e `load-tests/TESTE-MANUAL.md` descrevem a validação funcional preliminar. Alguns trechos, como as respostas 500/503 com stress 80 e 100 e a menção a oito serviços, valem para a configuração anterior.

## Requisitos

- Docker com Docker Compose.
- Python 3 no host, para o launcher, o orquestrador, o pipeline e os modelos.
- Go 1.23, só para compilar ou testar o `stresser-app` fora do Docker (`go.mod` declara `go 1.23.0`).
- Node.js, só para o teste do script do k6.
- `uuidgen` e `curl`, usados nos comandos de execução.
- GPU NVIDIA com CUDA para os modelos de linguagem. O código chama `nvidia-smi` e o PyTorch declarado é `2.5.1+cu124`.
- Windows: os caminhos `C:\tcc-data` (dados) e `C:\tcc-venv` (ambientes Python) estão fixos no código.

Ambientes Python usados (citados nos módulos):

| Ambiente | Arquivo de dependências | Principais versões | Uso |
| --- | --- | --- | --- |
| Drain | `pipeline/requirements-drain.txt` | drain3 0.9.11 | Pipeline até o Drain e as janelas. |
| `C:\tcc-venv\cenario1` | `models/cenario1/requirements.txt` | scikit-learn 1.5.2, numpy 2.1.3, scipy 1.14.1 | Rótulos, regra simples, TF-IDF + RF e estudos de viabilidade. |
| `C:\tcc-venv\bert` | `models/cenario2/requirements.txt` | torch 2.5.1+cu124, transformers 4.44.2 | BERT-base, controle 2b e LUK. |
| `C:\tcc-venv\comparacao` | nenhum | numpy 2.1.3, scipy 1.14.1, scikit-learn 1.5.2, matplotlib 3.9.2 | Comparação final. |

A imagem da API usa `python:3.12.11-slim` e as dependências de `application-api/requirements.txt` (FastAPI 0.116.1, Pydantic 2.11.7, Uvicorn 0.35.0, httpx 0.28.1). A imagem do serviço Go é compilada com `golang:1.23-alpine` e roda em `alpine:3.19`.

Os modelos de linguagem rodam sem acesso à internet (`HF_HUB_OFFLINE=1`). O `bert-base-uncased`, na revisão `86b5e0934494bd15c9632b12f734a8a67f723594`, precisa estar no cache `C:\tcc-data\hf-cache`.

## Como executar

Todos os comandos são executados na raiz do repositório.

### 1. Configurar

Copie `.env.example` para `.env` e troque a senha do Grafana. Variáveis usadas pelo compose, com os padrões:

| Variável | Padrão |
| --- | --- |
| `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD` | sem padrão, obrigatórias |
| `STRESSER_BASE_URL` | `http://toxiproxy:8666` |
| `STRESSER_TIMEOUT_SECONDS` | `0.292` |
| `EXPERIMENT_SEED` | `42` |
| `MAX_EXPERIMENT_DELAY_MS` | `2000` |
| `REQUEST_WORK_ITERATIONS` | `218000` |
| `STATE_WORK_ITERATIONS` | `931000` |
| `K6_BASE_URL` | `http://application-api:8000` |
| `K6_TEST_DURATION` | `30s` |
| `K6_SCENARIO` | `baseline` |
| `K6_EXPERIMENT_RUN_ID`, `K6_SEED` | vazios; o launcher preenche |

### 2. Subir a stack

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
curl --fail-with-body -sS http://localhost:8000/live
curl --fail-with-body -sS http://localhost:8080/health
```

As imagens da application-api e do stresser-app estão fixadas por digest no `docker-compose.yml`. O orquestrador compara esse digest com a imagem em execução e recusa a execução se forem diferentes.

Atenção: não use `docker compose down -v`. A opção `-v` apaga os volumes (`loki-data`, `prometheus-data`, `grafana-data`, `promtail-positions` e `tempo-data`), inclusive os logs do Loki que ainda não foram exportados.

### 3. Rodar uma carga do k6

```bash
K6_RUN_ID="$(uuidgen)"
python3 load-tests/run.py --testid "$K6_RUN_ID" --scenario baseline
```

Use um UUID novo a cada execução. Esse comando só gera carga, sem injetar falha e sem exportar logs. A sequência de validação manual, com o controle do stress e o encerramento, está em [load-tests/TESTE-MANUAL.md](load-tests/TESTE-MANUAL.md).

### 4. Rodar uma execução com falha e exportar os logs

O orquestrador aplica a falha e exporta os logs no fim. No modo `test`, as fases padrão são 30 s, 30 s e 30 s, e a saída vai para `C:\tcc-data\test-runs`. `--dry-run` mostra o plano sem executar nada.

```bash
python dataset-extractor/orchestrator.py run --mode test --condition cpu92 --repetition 1 --dry-run
python dataset-extractor/orchestrator.py run --mode test --condition cpu92 --repetition 1
```

O orquestrador também tem os subcomandos `batch`, `plan` e `guard`. A coleta oficial usa `plan --mode official` com `--plan-seed` e `--block K/N`, grava em `C:\tcc-data\official-v2` e exige a árvore Git limpa.

### 5. Rodar o pipeline

Cada script lê de `C:\tcc-data\official-v2`, grava em `C:\tcc-data\derived\v2` e recusa sobrescrever uma saída existente. Os scripts `verify_*` refazem os cálculos por outro caminho e conferem o resultado.

| Etapa | Script | Verificação | O que faz |
| --- | --- | --- | --- |
| C2a | `split_runs_v2.py` | | Divide execuções inteiras em treino, validação e teste, por condição (3/1/1; baseline 9/3/3). |
| C2a | `sanitize_v2.py` | `verify_sanitized_v2.py` | Gera as visões controlada e operacional. Remove campos de controle e nomes que revelam a falha. |
| C2b | `drain_templates_v2.py` | `verify_drain_v2.py` | Ajusta o Drain só no treino e aplica os templates na validação e no teste. |
| C2b | `build_windows_v2.py` | `verify_windows_v2.py` | Monta 12 janelas de 30 s por execução. |
| C2c | `operational_bins_v2.py` | `verify_operational_v2.py` | Define as faixas de latência da visão operacional e marca a janela de aquecimento. |
| C3 | `build_labels_v2.py` | `verify_labels_v2.py` | Rotula cada janela como normal, anômala ou excluída, com testes estatísticos do efeito da falha. |

Na ordem, com o ambiente do Drain até a etapa C2c:

```bash
python pipeline/split_runs_v2.py
python pipeline/sanitize_v2.py
python pipeline/verify_sanitized_v2.py
python pipeline/drain_templates_v2.py
python pipeline/verify_drain_v2.py
python pipeline/build_windows_v2.py
python pipeline/verify_windows_v2.py
python pipeline/operational_bins_v2.py
python pipeline/verify_operational_v2.py
```

Com o ambiente `C:\tcc-venv\cenario1`, que tem scipy:

```bash
python pipeline/build_labels_v2.py
python pipeline/verify_labels_v2.py
```

### 6. Rodar os modelos e as avaliações

Os módulos são executados da raiz do repositório com `python -m`. As etapas `evaluate` registram o acesso ao teste antes de lê-lo e recusam uma segunda avaliação. Nenhuma saída é sobrescrita.

Detecção com regra simples e TF-IDF + Random Forest (ambiente `cenario1`):

```bash
python -m models.cenario1.cenario1_v2
python -m models.cenario1.verify_cenario1_v2
```

Detecção com BERT-base (ambiente `bert`):

```bash
python -m models.cenario2.cenario2 preregister
python -m models.cenario2.cenario2 select
python -m models.cenario2.cenario2 control
python -m models.cenario2.cenario2 evaluate
python -m models.cenario2.verify_cenario2
```

Estudos de viabilidade (ambiente `cenario1`). Eles não abrem o conjunto de teste:

```bash
python -m models.exploratorio.viabilidade
python -m models.exploratorio.poucos_dados
```

Avaliação ampliada: rótulos de causa, sorteios de baixos recursos (1%, 5% e 10% do treino, 5 sorteios cada) e pré-registro. O pré-registro roda no ambiente `bert` e exige os checkpoints do controle 2b e do LUK:

```bash
python -m models.avaliacao_ampliada.causa
python -m models.avaliacao_ampliada.sorteios
python -m models.avaliacao_ampliada.preregistro
```

Modelos clássicos (classe mais comum, regra simples e TF-IDF + RF com contagem e com presença), na detecção, no diagnóstico e em baixos recursos (ambiente `cenario1`):

```bash
python -m models.avaliacao_ampliada.classicos select
python -m models.avaliacao_ampliada.classicos evaluate
```

BERT-base na mesma avaliação (ambiente `bert`):

```bash
python -m models.avaliacao_ampliada.modelos_linguagem select
python -m models.avaliacao_ampliada.modelos_linguagem evaluate
```

O controle 2b (BERT com pré-treinamento MLM) e o LUK usam o mesmo módulo. É preciso informar o modelo, a pasta do checkpoint, a pasta de saída e a pasta dos checkpoints do fine-tuning. O módulo mostra o formato:

```text
--model bert_mlm_2b|bert_luk --encoder <path> --output ... --checkpoints ...
```

A comparação final lê as saídas em `results/e1`, `results/e2`, `results/bert-mlm-2b` e `results/bert-luk` (dentro de `C:\tcc-data\derived\v2`). Ela roda testes de permutação pareados, McNemar, intervalos de confiança por bootstrap e correção de Holm, e gera tabelas e figuras (ambiente `comparacao`):

```bash
python -m models.avaliacao_ampliada.comparacao
```

O hash do pré-registro está fixado em `models/avaliacao_ampliada/classicos.py`. Um pré-registro gerado de novo precisa ter o mesmo hash para que as etapas seguintes o aceitem.

## Dados e modelos

Os dados brutos, os dados derivados e os modelos treinados ficam fora do repositório, em `C:\tcc-data`:

| Pasta | Conteúdo |
| --- | --- |
| `official-v2\` | Coleta oficial: `raw\` com os logs exportados e `control\` com fases, `runs.csv` e hashes. |
| `derived\v2\` | Visões sanitizadas, Drain, janelas, `c2c\`, rótulos, `e0\` e `results\`. |
| `checkpoints\` | Checkpoints do BERT-base, do controle 2b (`mlm2b-full`) e do LUK (`luk-full`). |
| `hf-cache\` | Cache do Hugging Face com o `bert-base-uncased`. |
| `pilot\`, `test-runs\` | Calibração, pilotos e execuções de teste. |
| `official\`, `derived\v1\`, `results\v1\` | Dataset v1, que não faz parte dos resultados finais. |

### Pré-treinamento do controle 2b e do LUK

O controle 2b e o LUK foram pré-treinados com os mesmos 30.281 logs públicos do repositório do LUK (arquivo `expert_chatgpt_output.json`), com os mesmos lotes e as mesmas posições mascaradas. A única diferença é que o LUK usa também a análise gerada pelo LLM para cada log, e o 2b usa só a tarefa de MLM sobre o log. Nenhum dos dois foi pré-treinado com os logs do ambiente.

O código do pré-treinamento não está neste repositório. Os pré-treinamentos foram feitos em uma cópia de trabalho do repositório oficial do LUK (<https://github.com/LeaperOvO/LUK>), fora deste repositório. A cópia tem mudanças mínimas: sementes, importações protegidas, retomada após interrupção e opções de teste rápido desligadas por padrão. Os pré-treinamentos rodaram antes do pré-registro. Este repositório só usa os checkpoints gerados por eles.

## Testes

Comandos documentados no repositório:

```bash
node --test load-tests/baseline.test.cjs
docker compose --profile loadtest config --quiet
K6_RUN_ID="$(uuidgen)"
docker compose --profile loadtest run --rm --no-deps -T \
  -e K6_EXPERIMENT_RUN_ID="$K6_RUN_ID" \
  k6 inspect --include-system-env-vars /scripts/baseline.js
```

Com o ambiente `bert`:

```bash
python -m unittest models.cenario2.test_cenario2
```

Outros testes automatizados:

| Local | Framework |
| --- | --- |
| `application-api/tests/` | pytest (declarado em `application-api/requirements.txt`) |
| `stresser-app/**/*_test.go` | testes Go |
| `dataset-extractor/test_*.py` | unittest |
| `pipeline/test_*.py` | unittest (`test_labels_v2.py` precisa de scipy) |
| `models/**/test_*.py` | unittest (`test_cenario2.py` e `test_modelos_linguagem.py` precisam de torch) |

## Resultados principais

Na detecção, todos os modelos e a regra simples obtiveram F1 de 0,931 no teste, que é o máximo possível com a representação usada. No diagnóstico, o TF-IDF + Random Forest com contagem obteve Macro-F1 de 0,811, e os modelos de linguagem ficaram entre 0,638 e 0,693, sem diferença estatisticamente significativa. Não houve evidência de que o conhecimento do LUK se transfira para os logs deste ambiente. Os detalhes estão no texto do TCC.

## Limitações

- O ambiente tem só dois serviços, e os logs variam pouco.
- O conjunto de teste é pequeno.
- A reprodução do LUK é parcial: não inclui a etapa de geração de conhecimento pelos LLMs.

## Autor e orientador

Marco Antonio Arcoverde, sob orientação do Prof. Pedro Rafael Ximenes do Carmo, Universidade Católica de Pernambuco (UNICAP).
