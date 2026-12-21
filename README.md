# CXIF — Customer Experience Intelligence Framework

> **Status: proposta conceitual em discussão (versão 0.1).**
> Este repositório é um rascunho de framework de **medição**, não um produto,
> não uma ferramenta e não um estudo empírico concluído. Ele **não apresenta
> dados, resultados, benchmarks ou casos reais**. Números que aparecem nos
> exemplos são fictícios e marcados como tal. Limiares, prazos e cadências
> citados são propostas a calibrar com linha de base real — não metas de mercado.

## A pergunta

Se um *Personal Agent* passa a resolver os problemas do cliente direto com a
empresa — em segundos, sem o cliente abrir aplicativo, acessar site ou ligar
para uma central —, como se mede a qualidade do atendimento?

Indicadores clássicos como TMA (tempo médio de atendimento), TME (tempo médio
de espera) e CSAT do atendente pressupõem um contato perceptível. Quando o
melhor atendimento é aquele que o cliente nem percebe, medir o contato deixa
de representar a experiência.

**Tese central:** o atendimento deixa de ser apenas uma interação entre
pessoas e passa a ser uma **capacidade de resolução de problemas**. Deve ser
medido não pela eficiência dos mecanismos (canal, URA, chatbot, agente), mas
pela capacidade de resolver o problema do cliente de forma **confiável,
transparente, segura e com pouco esforço** — hoje para o humano, amanhã
também para o *Personal Agent* que o representa.

> Automação não é sinônimo de qualidade. Um atendimento totalmente
> automatizado que resolve incorretamente o problema não é um bom atendimento.

## O problema que o CXIF tenta resolver

1. **Medimos o mecanismo, não o resultado.** Disponibilidade de canal,
   contenção e *deflection* podem melhorar enquanto o problema do cliente
   continua sem solução.
2. **"Resolvido" virou uma palavra disputada.** *Deflection* (o contato nem
   virou demanda), *containment* (a conversa ficou no canal automatizado),
   *resolution* (declarado resolvido) e *verified resolution* (resolvido de
   fato, com evidência e sem reincidência) são números diferentes,
   frequentemente apresentados como se fossem o mesmo. Quando quem define
   "resolvido" também cobra por ele, a definição vira cláusula econômica —
   e falta uma régua neutra e verificável.
3. **Sinais complementares vivem separados.** A **observabilidade de
   jornadas** diz se a experiência *funciona* (disponibilidade, execução
   ponta a ponta, testes sintéticos). A **percepção do cliente** diz como
   ela foi *vivida* (satisfação, esforço, feedback). Separados, nenhum dos
   dois responde por que a experiência está boa ou ruim — nem se o problema
   foi realmente resolvido.
4. **Um novo usuário está chegando: o agente do cliente.** Empresas
   passarão a competir também pela capacidade de atender bem os agentes que
   representam seus clientes — a **Agent Experience (AX)**. Uma empresa que
   o agente do cliente não consegue usar pode simplesmente deixar de ser
   considerada, sem nunca ter falado com ele.


## As seis dimensões

| # | Dimensão | Pergunta que responde |
|---|---|---|
| 1 | **Customer Outcome** (resultado) | O problema foi resolvido de verdade? |
| 2 | **Customer Effort** (esforço) | Quanto o cliente precisou fazer? |
| 3 | **Agent Experience — AX** | Quão fácil é para um agente interagir com a empresa? |
| 4 | **Trust & Reliability** (confiança) | As decisões e operações foram corretas, reversíveis e auditáveis? |
| 5 | **Relationship & Loyalty** (lealdade) | A experiência fortalece ou corrói o relacionamento? |
| 6 | **Observabilidade** (jornada) | A jornada está de pé, rápida e executável ponta a ponta? |

Princípios de leitura:

- **Resultado antes de automação.** Contenção e *deflection* são meios (ou
  sintomas), não qualidade.
- **Três perspectivas, nunca confundidas:** cliente humano (resultado +
  confiança), agente/canal automatizado (qualidade técnica da interação) e
  empresa (eficiência operacional). Uma API excelente pode negar um pedido
  legítimo: tecnicamente impecável, péssima para o cliente.
- **Sinal sintético ≠ percepção real.** Testes sintéticos dizem se a jornada
  funciona; pesquisas dizem como o cliente percebeu. Correlacionam-se por
  serviço × canal × jornada × janela — nunca se substitui um pelo outro.
- **Todo KPI de eficiência anda em par com um guardrail de qualidade.**
  Contenção só é reportada junto de resolução efetiva e reincidência.
- **Denominador explícito e congelado por versão.** Grande parte da
  maquiagem de KPI mora em redefinir quem entra no denominador.

Detalhes em [`docs/framework.md`](docs/framework.md).

## Núcleo de 12 KPIs para começar

O catálogo completo é referência; o que se mede no dia 1 é um núcleo enxuto,
numa única jornada. Critério: cobrir as seis dimensões, misturar percepção
real, funcionamento sintético e fato transacional, e ser medível sem
construir plataforma nova.

| # | KPI núcleo | Dimensão | Fonte típica |
|---|---|---|---|
| 1 | Taxa de resolução efetiva (com evidência) | Outcome | Transacional/CRM |
| 2 | Tempo até a resolução — p50/p90 (*Time to Resolution*) | Outcome | Transacional/CRM |
| 3 | Taxa de reincidência/recontato (7 dias; 30 quando couber) | Outcome | Transacional + canais |
| 4 | CES transacional (média 1–7 e % de respostas 5–7) | Effort | Pesquisa de percepção |
| 5 | Interações por caso resolvido | Effort | Transacional/logs |
| 6 | Taxa de sucesso automatizado qualificado | AX | Logs de canal + transacional |
| 7 | Taxa de reversão/correção de operações | Trust | Transacional/CRM |
| 8 | CSAT do resultado (não do atendente) | Loyalty | Pesquisa de percepção |
| 9 | NPS transacional da jornada (com `n` e taxa de resposta) | Loyalty | Pesquisa de percepção |
| 10 | Disponibilidade sintética da jornada | Observabilidade | Testes sintéticos |
| 11 | Sucesso sintético ponta a ponta da jornada | Observabilidade | Testes sintéticos |
| 12 | Latência p95 da etapa crítica | Observabilidade | Sintético/logs |

**Guardrails desde o dia 1** (travas de leitura, não metas): taxa de abandono
por etapa, taxa de contenção como diagnóstico, `n` e taxa de resposta de toda
pesquisa, e percentual de casos abertos além do prazo esperado. Se um KPI
núcleo melhora e um guardrail piora, a melhora está sob suspeita até prova em
contrário.

Definições, fórmulas, armadilhas e o catálogo completo:
[`docs/kpis.md`](docs/kpis.md). Exemplo de cálculo com números fictícios:
[`examples/exemplo-calculo-kpi.md`](examples/exemplo-calculo-kpi.md).

## Documentação

- [`docs/framework.md`](docs/framework.md) — visão, dimensões, modelo comum
  de dados, governança e anti-*gaming*.
- [`docs/kpis.md`](docs/kpis.md) — catálogo de KPIs por dimensão, fórmulas e
  o que acontece com os indicadores tradicionais.
- [`docs/ax.md`](docs/ax.md) — Agent Experience: o agente como usuário,
  protocolos, identidade/autorização e riscos.
- [`docs/voz.md`](docs/voz.md) — a voz como canal de confiança e de exceção;
  qualidade de voz mensurável; reaproveitamento de infraestrutura.
- [`docs/observabilidade.md`](docs/observabilidade.md) — CX Observability:
  correlacionar sinal técnico, comportamento real e percepção; SLI/SLO/
  *error budget* em jornadas.
- [`docs/testes-sinteticos.md`](docs/testes-sinteticos.md) — monitoramento
  sintético de jornadas e o "cliente sintético" *agent-to-agent*.
- [`examples/exemplo-jornada.md`](examples/exemplo-jornada.md) — jornada
  hipotética de contestação de cobrança, medida pelo CXIF.
- [`examples/exemplo-calculo-kpi.md`](examples/exemplo-calculo-kpi.md) —
  cálculo ilustrativo dos 12 KPIs com números fictícios.

## Roadmap: começar pequeno, testar na prática, melhorar

O princípio orientador deste projeto é um ciclo simples:

1. **Começar pequeno**
2. **Testar na prática**
3. **Melhorar**

Aplicado ao CXIF:

| Etapa | O que entra | Critério para avançar (proposta) |
|---|---|---|
| **0 — Fundação** | Dicionário comum (serviço/canal/jornada/motivo), definições versionadas dos 12 KPIs, escala de esforço fixada. | Definições revisadas por quem opera a jornada e por quem mede percepção e funcionamento. |
| **1 — Prova de conceito** | Uma única jornada (ex.: ligação para URA — contestação de cobrança), núcleo de 12 KPIs, correlação sintético × percepção por janela. Duração sugerida: ~6 semanas. | Sucesso = sistema de medição funcionando e uma leitura acionável. **Não** é meta de NPS. |
| **2 — Expansão** | Mais jornadas/canais no mesmo modelo; FCR qualificado, cumprimento de promessas, *error budget* com SLO calibrado por linha de base. | Denominadores reconciliando por algumas semanas seguidas. |
| **3 — Confiança** | Auditoria de decisões, rastreabilidade ponta a ponta, tempo para corrigir; cobertura *agent-ready* das jornadas prioritárias. | Trilha ponta a ponta demonstrável em amostra. |
| **4 — Agent-to-Agent** | KPIs de AX medidos em interações reais com *Personal Agents*; escopo de autorização como dado de primeira classe. | Existirem interações *agent-to-agent* reais e observáveis — não antecipar com número inventado. |

A recomendação é explícita: **não começar por uma ferramenta nova**. Começar
pelo framework de medição — barato, reversível e útil mesmo se o futuro
*agent-to-agent* demorar.

## Como contribuir

Este é um framework em formação; crítica fundamentada vale mais que
concordância. Formas de contribuir:

- **Discutir** conceitos, dimensões e hipóteses — veja
  [`discussions/README.md`](discussions/README.md) para as categorias
  sugeridas de GitHub Discussions.
- **Propor ou criticar um KPI** — use o template
  [`.github/ISSUE_TEMPLATE/proposta-kpi.md`](.github/ISSUE_TEMPLATE/proposta-kpi.md).
  Toda proposta precisa de fórmula, denominador, janela, fonte de verificação
  e guardrail: sem isso, não entra.
- **Trazer contraexemplos** — casos em que a métrica melhorou e a experiência
  piorou são especialmente bem-vindos.
- **Relatar uma aplicação** — se você testou alguma parte numa jornada real,
  conte o desenho e as limitações (sem dados pessoais nem dados internos da
  sua organização).

Leia [`CONTRIBUTING.md`](CONTRIBUTING.md) e o
[`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) antes de participar.

## O que este projeto não é

- Não é um produto, SaaS ou ferramenta instalável.
- Não contém resultados empíricos, dados de clientes ou benchmarks próprios.
- Não substitui desenho de política comercial, concessão ou risco: uma
  decisão correta pela política pode gerar CSAT baixo — o framework torna o
  *trade-off* visível, não o elimina.
- Não é orientação jurídica. Menções a LGPD e regulação são panorama
  informativo.

## Licença

A licença ainda não foi definida. Até a decisão final, nenhum uso deve pressupor uma licença concedida.

## Autor

Projeto pessoal de Tulio Zanini, engenheiro de software sênior. Textos e discussão em https://ztulio.substack.com/
---

*Ideia central para levar adiante: medir o atendimento não apenas pela
eficiência dos canais ou dos agentes, mas pela capacidade da empresa de
resolver os problemas dos clientes de maneira confiável, transparente, segura
e autônoma.*
