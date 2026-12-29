# Case de IP&D — da dor operacional à automação medida (P2P)

> Documento de portfólio (não é código). Baseado em experiência real declarada no
> perfil profissional e nos snippets de referência do repositório. Números marcados
> como **real** vêm do histórico profissional; números marcados como **estimativa**
> são metodologia ilustrativa e devem ser recalculados com dados da operação.

## 1. Contexto e dor

Em suprimentos e custo (GRN, 2018–2020), o ciclo **Procure-to-Pay (P2P)** atendia
**300+ fornecedores** (real) e a conciliação tripla (pedido de compra × nota fiscal
× recebimento) envolvia **~10 mil notas fiscais** (real), com verificação de
retenções (PIS, COFINS, CSLL, IRRF, CFOPs). O passivo documental era de
**~4 mil NFs**, regularizado em **6 meses** (real). Em paralelo, a interface
com **5 áreas** e múltiplos sistemas (SAP MM/FI, Planner, Forms, Teams, Outlook)
gerava filas de aprovação e retrabalho. Na consultoria (Arche, 2024–2026),
o mesmo padrão apareceu na gestão de custos: **redução de retrabalho no fechamento
mensal** (real, sem número divulgado).

Dor em uma frase: **o processo dependia de conferência manual, planilhas e
comunicação entre áreas — caro, lento e com retrabalho**.

## 2. Diagnóstico (como medir antes de automatizar)

Método aplicado: mapear o processo como eventos (etapa, início, fim, esforço
manual, retrabalho) e extrair indicadores objetivos — implementação de referência
no snippet [`mapeamento-processo`](https://github.com/M2-Labor/snippet_mapeamento-processo).

| Indicador | Como medir | Exemplo de leitura |
| --- | --- | --- |
| Tempo de ciclo médio | `max(fim) - min(inicio)` por caso | identifica casos que param em aprovação |
| Gargalo | maior duração média por atividade | onde automatizar primeiro |
| Taxa de retrabalho | eventos marcados como retrabalho / total | custo escondido da má qualidade |
| Horas manuais | soma de `horas_manuais` por atividade | base para o cálculo de economia |
| Horas economizáveis | horas manuais × 60% (premissa explícita) | priorização pela dor |

**Exemplo ilustrativo (estimativa, não métrica real):** 10 mil NFs/ano com 2 min
manuais por NF = ~333 h/ano; 60% automatizável ≈ **200 h/ano**. O cálculo só vale
com o tempo real medido na operação.

## 3. Solução proposta (arquitetura)

Princípio: **o LLM propõe, a regra valida, o humano decide** (HITL).

1. **Ingestão** de pedidos, notas e recebimentos (API/arquivo/portal) com
   validação de contrato e logs de auditoria.
2. **Núcleo determinístico** de conciliação tripla com tolerâncias e regras
   versionadas; LLM apenas onde há variação semântica (extração de NF, texto livre,
   resumo).
3. **Idempotência** por chave do evento (replay não duplica processamento).
4. **Fila de exceções** com HITL por threshold e trilha de decisão.
5. **Indicadores** de taxa de exceção, taxa de escalonamento, tempo e custo por
   tarefa.
6. **Governança**: LGPD (classificação/anonimização/retenção/auditoria),
   POP documentado e checklist de treinamento.

### Snippets de referência que sustentam cada parte

| Parte | Evidência |
| --- | --- |
| Medir antes de automatizar | [mapeamento-processo](https://github.com/M2-Labor/snippet_mapeamento-processo) |
| Priorizar entregas por impacto | [backlog-priorizacao](https://github.com/M2-Labor/snippet_backlog-priorizacao) |
| Tratar dados pessoais com LGPD | [lgpd-governanca](https://github.com/M2-Labor/snippet_lgpd-governanca) |
| Automação low-code versionada | [automacao-n8n](https://github.com/M2-Labor/snippet_automacao-n8n) |
| POP e treinamento | [pop-documentacao](https://github.com/M2-Labor/snippet_pop-documentacao) |
| Integração idempotente/resiliente | [integracao-resiliente](https://github.com/M2-Labor/snippet_integracao-resiliente) |
| Revisão de código gerado por IA | [ai-code-review-diff](https://github.com/M2-Labor/snippet_ai-code-review-diff) |

Complemento de projetos públicos: [payments-api](https://github.com/M2-Labor/payments-api)
(Stripe/PayPal, idempotência, webhooks, 96 testes) e
[meta-whatsapp-bot](https://github.com/M2-Labor/meta-whatsapp-bot)
(webhook assinado, LLM, 98 testes).

## 4. Resultados e indicadores

| Camada | Evidência | Número |
| --- | --- | --- |
| Escala do processo | GRN, P2P | 300+ fornecedores (real) |
| Volume de conciliação | GRN | ~10 mil NFs (real) |
| Passivo documental | GRN | ~4 mil NFs regularizadas em 6 meses (real) |
| Retrabalho | Arche e GRN | redução de retrabalho no fechamento mensal (real, qualitativo) |
| Equipe/treinamento | GRN/Termares | coordenação de ~5 pessoas; treinamento de aprendizes/auxiliares (real) |
| Meta de automação | método do snippet 16 | horas economizáveis = horas manuais × 60% (estimativa configurável) |
| Saúde da automação | definição | taxa de exceção, escalonamento HITL, custo/tarefa, tempo/tarefa |

## 5. Governança e limitações

- **Honestidade:** este é um case de IP&D construído a partir de experiência real
  e de métodos de referência; não descreve um sistema de produção implantado.
- **LGPD:** dados reais de fornecedores/NFs não são publicados; snippets usam
  dados de teste e anonimização.
- **Segurança:** segredos em variáveis de ambiente; webhooks com assinatura;
  decide-se com base em regra e revisão humana.
- **Próximos passos:** aplicar o método de 16 a uma amostra real (anônima),
  medir baseline, calcular horas economizadas e registrar decisão em ADR.
