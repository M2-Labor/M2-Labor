# Olá 👋

[![Markdownlint](https://github.com/M2-Labor/M2-Labor/actions/workflows/markdownlint.yml/badge.svg)](https://github.com/M2-Labor/M2-Labor/actions/workflows/markdownlint.yml)

Desenvolvedor com foco em **IA aplicada à produtividade**: LLMs, automações, integrações via API REST e webhooks.

## O que eu sei fazer

- Integrar LLMs via API com **saída estruturada e validada** (Pydantic)
- Criar **webhooks** e validar **assinatura HMAC** (timing-safe, replay protection)
- Integrar **Stripe Checkout** com webhook de confirmação
- **Comparar prompts quantitativamente** (acurácia, não "achismo")
- **Revisar código gerado por IA** — encontrar bugs reais e escrever testes que os expõem
- Scripts de automação cross-platform em Python (`.venv`/pip no Windows e POSIX; `openai`, `stripe`, `pydantic`, stdlib)
- Qualidade de código com **ruff** (lint), **pyright** (tipos) e **markdownlint**, com **CI no GitHub Actions**

## Portfólio — 8 snippets executáveis

| # | Repositório | O que prova |
| --- | --- | --- |
| 01 | [api-rest-get](https://github.com/M2-Labor/snippet_api-rest-get) | Consumo de API REST com tratamento de erro (timeout, HTTP, rede) |
| 02 | [webhook-receiver](https://github.com/M2-Labor/snippet_webhook-receiver) | Receber webhook e tratar payload inválido sem quebrar |
| 03 | [llm-structured-output](https://github.com/M2-Labor/snippet_llm-structured-output) | LLM com saída JSON validada por Pydantic + fallback |
| 04 | [prompt-ab-test](https://github.com/M2-Labor/snippet_prompt-ab-test) | Comparação quantitativa de prompts (v1 9/10 → v2 10/10) |
| 05 | [webhook-llm-save](https://github.com/M2-Labor/snippet_webhook-llm-save) | Fluxo end-to-end: webhook → LLM → CSV |
| 06 | [ai-code-review-diff](https://github.com/M2-Labor/snippet_ai-code-review-diff) | Revisar código gerado por IA: 3 bugs achados, corrigidos, testados |
| 07 | [webhook-hmac-validator](https://github.com/M2-Labor/snippet_webhook-hmac-validator) | Validação HMAC-SHA256 de webhook (timing-safe + replay protection) |
| 08 | [stripe-checkout-sandbox](https://github.com/M2-Labor/snippet_stripe-checkout-sandbox) | Stripe Checkout em sandbox + webhook assinado |

Cada repo tem README com **output real colado** (não `...`), **análise do que funcionou e do que não**, **limitações declaradas**, configuração de linters e **CI**.

## Qualidade — linters e CI

Todos os 8 repositórios têm:

- `ruff.toml` — lint Python (`ruff check .`: regras E/F/I/UP/PIE/BLE, target 3.12)
- `pyrightconfig.json` — type-check (Pylance) usando o `.venv` do snippet (02, 06 e 07 usam só stdlib)
- `.markdownlint.json` + `typos.toml` + `.lychee.toml` — README, ortografia e links
- **bandit** (SAST) + **pip-audit** (vulnerabilidades) com `requirements.lock` exato (dependabot semanal)
- `pre-commit` (`ruff`, `pyright`, `markdownlint`), `CONTRIBUTING.md` e template de PR
- `.github/workflows/ci.yml` — **matrix Ubuntu + Windows**, cache de pip e `concurrency`, rodando ruff, pyright, bandit, pip-audit, markdownlint, typos, lychee e testes
- Testes: `pytest` com cobertura mínima (`--cov-fail-under`) nos snippets 01–05 e 08; `python tests.py` (exit code ≠ 0 em falha) nos 06 e 07
- `main` protegida com ruleset (checks obrigatórios `quality (ubuntu-latest)` e `quality (windows-latest)`), LICENSE MIT, releases `v0.1.0` e ADRs nos snippets 07/08

Correções recentes nos repos: guards para valores `Optional` (01, 03, 08), migração para `allowed_payment_method_types` (API `2026-09-30`) e `stripe.SignatureVerificationError` (08), `datetime.UTC` (05) e testes com exit code (06, 07).

## Contato

- GitHub: [github.com/M2-Labor](https://github.com/M2-Labor)
