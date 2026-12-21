# Exemplo de cálculo dos 12 KPIs núcleo

> ⚠️ **Todos os números deste documento são fictícios**, inventados apenas
> para mostrar as fórmulas funcionando. Não são dados reais, não são
> benchmarks, não são metas e não descrevem nenhuma empresa. Se você copiar
> este exemplo, mantenha este aviso.

## Cenário fictício

Uma jornada fictícia de contestação de cobrança, numa semana fictícia, com os
seguintes dados brutos inventados:

| Dado bruto (fictício) | Valor |
|---|---|
| Casos abertos na semana | 1.000 |
| Casos com evidência de resolução | 820 |
| Casos resolvidos com recontato pelo mesmo motivo em 7 dias | 41 |
| Interações vinculadas aos casos resolvidos | 1.476 |
| Casos iniciados no canal automatizado | 600 |
| Casos automatizados com resolução efetiva e sem reincidência em 7 dias | 390 |
| Conversas automatizadas encerradas sem humano (contenção) | 480 |
| Operações executadas | 900 |
| Operações revertidas/corrigidas | 9 |
| Pesquisas de percepção enviadas | 500 |
| Respostas de percepção recebidas | 100 |
| Sondas sintéticas executadas | 288 |
| Sondas que alcançaram a jornada | 285 |
| Execuções sintéticas que completaram a jornada | 270 |

Tempos fictícios de resolução dos 820 casos resolvidos: mediana (p50) de
**26 horas** e p90 de **96 horas**. Latência fictícia da etapa crítica:
p50 de **1,2 s** e p95 de **4,8 s**. Casos fictícios ainda abertos além do
prazo esperado: **60**.

Respostas fictícias de pesquisa (100 respondentes):

- **CES (1–7):** média **5,4**; 68 respostas entre 5 e 7.
- **CSAT do resultado (1–5):** 78 respostas 4–5 (*top-2*).
- **NPS (0–10):** 45 promotores (9–10), 35 neutros (7–8), 20 detratores (0–6).

## Cálculo, KPI a KPI

### Outcome

1. **Taxa de resolução efetiva** = 820 ÷ 1.000 = **82,0%**
   *(evidência de resolução ÷ casos abertos)*
2. **Tempo até a resolução** = **p50 de 26 h; p90 de 96 h**
   *(percentis dos casos resolvidos; guardrail: 60 casos abertos além do
   prazo — sem ele, o TTR esconde quem ficou para trás)*
3. **Taxa de reincidência (7 dias)** = 41 ÷ 820 = **5,0%**
   *(recontato mesmo motivo ÷ casos resolvidos)*

### Effort

4. **CES transacional** = **média 5,4** (escala 1–7) e **68%** de respostas
   5–7 (68 ÷ 100)
5. **Interações por caso resolvido** = 1.476 ÷ 820 = **1,8**

### Agent Experience (AX)

6. **Sucesso automatizado qualificado** = 390 ÷ 600 = **65,0%**
   *(resolução efetiva sem reincidência ÷ casos iniciados no automatizado)*
   - Comparação que importa: a **contenção** fictícia seria 480 ÷ 600 =
     **80,0%**. A diferença de 15 pontos percentuais entre "ficou no canal
     automatizado" e "resolveu de verdade sem voltar" é exatamente o vão que
     o CXIF quer tornar visível. Contenção é diagnóstico, não meta.

### Trust & Reliability

7. **Taxa de reversão/correção** = 9 ÷ 900 = **1,0%**

### Relationship & Loyalty

8. **CSAT do resultado** = 78 ÷ 100 = **78%** (*top-2*)
9. **NPS transacional** = 45% promotores − 20% detratores = **+25**
   *(sempre reportado com `n = 100` e taxa de resposta de 100 ÷ 500 = 20%)*

### Observabilidade

10. **Disponibilidade sintética da jornada** = 285 ÷ 288 = **99,0%**
11. **Sucesso sintético ponta a ponta** = 270 ÷ 288 = **93,8%**
    *(a porta abre em 99,0% das sondas, mas a jornada completa só em 93,8% —
    disponibilidade de canal não é jornada executável)*
12. **Latência p95 da etapa crítica** = **4,8 s** (p50 de 1,2 s)

## Quadro-resumo (fictício)

| # | KPI | Valor fictício | Guardrail ao lado |
|---|---|---|---|
| 1 | Resolução efetiva | 82,0% | Reincidência de 5,0% |
| 2 | Tempo até a resolução | p50 26 h / p90 96 h | 60 casos abertos além do prazo |
| 3 | Reincidência (7d) | 5,0% | — |
| 4 | CES | 5,4 de média; 68% em 5–7 | `n = 100`; taxa de resposta de 20% |
| 5 | Interações por caso resolvido | 1,8 | Resolução efetiva de 82,0% |
| 6 | Sucesso automatizado qualificado | 65,0% | Contenção de 80,0% (diagnóstico) |
| 7 | Reversão/correção | 1,0% | — |
| 8 | CSAT do resultado | 78% | `n = 100`; taxa de resposta de 20% |
| 9 | NPS transacional | +25 | `n = 100`; taxa de resposta de 20% |
| 10 | Disponibilidade sintética | 99,0% | Cobertura da sonda declarada |
| 11 | Sucesso sintético ponta a ponta | 93,8% | — |
| 12 | Latência p95 da etapa crítica | 4,8 s | p50 de 1,2 s |

## Como ler (e como não ler) este exemplo

- **Leia os pares, não os números soltos:** contenção (80,0%) sem sucesso
  qualificado (65,0%) contaria uma história melhor que a real; disponibilidade
  (99,0%) sem sucesso ponta a ponta (93,8%) idem; TTR sem os casos abertos
  além do prazo idem.
- **Pesquisa descreve respondentes:** 100 respostas de 500 envios (20%) não
  são "os clientes" — são quem respondeu, com viés provável de extremos.
- **Nenhum valor aqui é bom ou ruim:** sem linha de base, janela comparável e
  contexto da jornada, 82,0% de resolução não significa nada. Meta nasce de
  medição própria ao longo do tempo, não de exemplo nem de benchmark alheio.
- **Denominadores foram declarados em todas as fórmulas** — é essa a parte do
  exemplo que deve ser copiada.
