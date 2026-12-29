# Olá 👋

[![Markdownlint](https://github.com/M2-Labor/M2-Labor/actions/workflows/markdownlint.yml/badge.svg)](https://github.com/M2-Labor/M2-Labor/actions/workflows/markdownlint.yml)

Desenvolvedor com foco em **IA aplicada à produtividade**: LLMs, automações, integrações via API REST e webhooks.

## O que eu sei fazer

- Integrar LLMs via API com **saída estruturada e validada** (Pydantic)
- Criar **webhooks** e validar **assinatura HMAC** (timing-safe, replay protection)
- Integrar **Stripe Checkout** com webhook de confirmação
- **Comparar prompts quantitativamente** (acurácia, não "achismo")
- **Revisar código gerado por IA** — encontrar bugs reais e escrever testes que os expõem
- **Agentes com tool-calling**, guardrails contra prompt injection e RAG mínimo
- **Gestão e inovação**: mapeamento de processo, backlog RICE, LGPD, BI, n8n, POP e fornecedores
- Qualidade de código com **ruff** (lint), **pyright** (tipos) e **markdownlint**, com **CI no GitHub Actions**

## Trilha rápida por vaga

**Assistente de TI / Desenvolvedor Júnior IA:** [llm-structured-output](https://github.com/M2-Labor/snippet_llm-structured-output) · [webhook-llm-save](https://github.com/M2-Labor/snippet_webhook-llm-save) · [ai-code-review-diff](https://github.com/M2-Labor/snippet_ai-code-review-diff) · [stripe-checkout-sandbox](https://github.com/M2-Labor/snippet_stripe-checkout-sandbox) · [agente-tool-calling](https://github.com/M2-Labor/snippet_agente-tool-calling) · [prompt-injection-guard](https://github.com/M2-Labor/snippet_prompt-injection-guard)

**Gestor de IP&D com foco em IA:** [mapeamento-processo](https://github.com/M2-Labor/snippet_mapeamento-processo) · [backlog-priorizacao](https://github.com/M2-Labor/snippet_backlog-priorizacao) · [lgpd-governanca](https://github.com/M2-Labor/snippet_lgpd-governanca) · `automacao-n8n` · `pop-documentacao` · `b2g-licitacoes-pesquisa` *(3 repositórios em publicação)*

**Case em destaque (IP&D):** [da dor operacional à automação medida (P2P)](docs/CASE-IPD-p2p.md)

## Portfólio — 22 snippets executáveis + 1 P&D

### IA e desenvolvimento (Vaga 1)

| # | Repositório | O que prova |
| --- | --- | --- |
| 01 | [api-rest-get](https://github.com/M2-Labor/snippet_api-rest-get) | Consumo de API REST com tratamento de erro (timeout, HTTP, rede) |
| 02 | [webhook-receiver](https://github.com/M2-Labor/snippet_webhook-receiver) | Receber webhook e tratar payload inválido sem quebrar |
| 03 | [llm-structured-output](https://github.com/M2-Labor/snippet_llm-structured-output) | LLM com saída JSON validada por Pydantic + fallback |
| 04 | [prompt-ab-test](https://github.com/M2-Labor/snippet_prompt-ab-test) | A/B quantitativo de prompts (v1 9/10 → v2 10/10) + biblioteca versionada de prompts |
| 05 | [webhook-llm-save](https://github.com/M2-Labor/snippet_webhook-llm-save) | Fluxo end-to-end: webhook → LLM → CSV |
| 06 | [ai-code-review-diff](https://github.com/M2-Labor/snippet_ai-code-review-diff) | Revisar código gerado por IA: 3 bugs achados, corrigidos, testados |
| 07 | [webhook-hmac-validator](https://github.com/M2-Labor/snippet_webhook-hmac-validator) | Validação HMAC-SHA256 de webhook (timing-safe + replay protection) |
| 08 | [stripe-checkout-sandbox](https://github.com/M2-Labor/snippet_stripe-checkout-sandbox) | Stripe Checkout em sandbox + webhook assinado |
| 09 | [sqlite-crud](https://github.com/M2-Labor/snippet_sqlite-crud) | SQLite: schema com constraints, CRUD e queries parametrizadas |
| 10 | [agente-tool-calling](https://github.com/M2-Labor/snippet_agente-tool-calling) | Agente LLM com tool-calling, allowlist e limite de passos |
| 11 | [meta-webhook](https://github.com/M2-Labor/snippet_meta-webhook) | Webhook da Meta/WhatsApp: handshake, assinatura e parse |
| 12 | [cloudflare-dns](https://github.com/M2-Labor/snippet_cloudflare-dns) | Cliente API Cloudflare: zonas e registros DNS |
| 13 | [rag-minimo](https://github.com/M2-Labor/snippet_rag-minimo) | RAG mínimo: chunking, busca por relevância e prompt citado |
| 14 | [prompt-injection-guard](https://github.com/M2-Labor/snippet_prompt-injection-guard) | Guardrails: prompt injection, allowlist de tools e redação de segredos |
| 15 | [integracao-resiliente](https://github.com/M2-Labor/snippet_integracao-resiliente) | Retry com backoff, idempotência e rate limit |

### Gestão, dados e inovação (Vaga 2)

| # | Repositório | O que prova |
| --- | --- | --- |
| 16 | [mapeamento-processo](https://github.com/M2-Labor/snippet_mapeamento-processo) | Ciclo, gargalo, retrabalho, horas automatizáveis + 1-pager executivo |
| 17 | [backlog-priorizacao](https://github.com/M2-Labor/snippet_backlog-priorizacao) | Priorização RICE + KPIs + métricas Kanban (lead/cycle time, throughput, WIP) |
| 18 | [lgpd-governanca](https://github.com/M2-Labor/snippet_lgpd-governanca) | LGPD: PII, anonimização, retenção, auditoria e logs estruturados JSON |
| 19 | `dashboard-bi` | SQL agregado + dashboard HTML/SVG standalone *(em publicação)* |
| 20 | `automacao-n8n` | Workflow n8n versionado + validador estrutural *(em publicação)* |
| 21 | `avaliacao-fornecedor` | Scorecard ponderado de fornecedores + ranking *(em publicação)* |
| 22 | `pop-documentacao` | POP com seções obrigatórias + checklist de treinamento *(em publicação)* |
| 31 | `b2g-licitacoes-pesquisa` | P&D sobre automação com IA para licitações/B2G (estudo, prompt de deep research) *(em publicação)* |

### Extensões criadas (em publicação)

| # | Repositório | O que prova |
| --- | --- | --- |
| 23 | `controle-acesso-backup` | RBAC, hash de senha PBKDF2 e backup com checksum SHA-256 |
| 25 | `triagem-demandas-ia` | Triagem de demandas com LLM estruturado + fallback HITL |
| 26 | `spec-tdd-slice` | Spec → plano → tasks → TDD (red → green documentado) |
| 27 | `integracao-erp-sync` | Sincronização idempotente com ERP/CRM + reconciliação |
| 32 | `web-app-minimal` | HTML + JavaScript com validação e testes (Node) |

Cada repo tem README com **"Em 30 segundos"** (problema → decisão → prova → limitação), **output real colado**, **análise do que funcionou e do que não**, **limitações declaradas**, configuração de linters e **CI**.

## Qualidade — linters e CI

Os 22 snippets têm:

- `run.py` — 1 comando para executar (venv + dependências quando há `requirements.txt`; stdlib-only nos 09–22)
- `ruff.toml` — lint Python (`ruff check .`)
- `pyrightconfig.json` — type-check (Pylance)
- `.markdownlint.json` + `typos.toml` + `.lychee.toml` — README, ortografia e links
- **bandit** (SAST) + **pip-audit** (vulnerabilidades) quando há dependências
- `pre-commit`, `CONTRIBUTING.md`, template de PR, dependabot e LICENSE MIT
- `.github/workflows/ci.yml` — **matrix Ubuntu + Windows**, cache de pip e `concurrency`
- Testes: `pytest` com cobertura mínima em 01–05 e 08–22; `python tests.py` (exit code ≠ 0 em falha) nos 06 e 07
- Snippets 01–08: `main` protegida com ruleset (checks obrigatórios `quality (ubuntu-latest)` e `quality (windows-latest)`) e release `v0.1.0`
- 31 (P&D) usa CI docs-only (`markdownlint`)

## Contato

- GitHub: [github.com/M2-Labor](https://github.com/M2-Labor)
