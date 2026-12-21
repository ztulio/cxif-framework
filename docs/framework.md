# CXIF — o framework

> **Status:** proposta conceitual, versão 0.1, para discussão e calibração.
> Este documento não apresenta dados, resultados ou benchmarks próprios.
> Limiares, prazos e cadências são propostas a calibrar com linha de base
> real.

## 1. Ideia central

> Medir o atendimento não pela eficiência dos mecanismos (canal, URA,
> chatbot, agente), mas pela **capacidade de resolver o problema do cliente
> de forma confiável, transparente, segura e com pouco esforço** — hoje para
> o humano, amanhã também para o *Personal Agent* que o representa.

A evolução do atendimento pode ser lida em três modelos:

1. **Tradicional:** o cliente procura a empresa, explica o problema e espera.
2. **Com IA da empresa:** agentes inteligentes da empresa automatizam
   interações e resolvem solicitações; o cliente continua sendo o
   interlocutor.
3. **Agent-to-Agent:** o *Personal Agent* do cliente interage diretamente com
   o agente ou sistema da empresa — consulta, negocia, executa e acompanha —
   e o cliente talvez nem abra aplicativo, site ou ligue para uma central.

A diferença decisiva do terceiro modelo é a **representação**: o cliente
também passa a ser representado por software. É isso que aposenta parte da
medição clássica e exige dimensões novas.

## 2. Princípios de medição

1. **Resultado antes de automação.** Automação, contenção e *deflection* são
   meios, não qualidade. Um atendimento 100% automatizado que resolve errado
   é um mau atendimento.
2. **Três perspectivas, nunca confundidas.** Cliente humano (resultado +
   confiança), agente/canal automatizado (qualidade técnica da interação) e
   empresa (eficiência operacional). Um número bom numa perspectiva pode
   esconder um desastre em outra: uma API excelente pode negar um pedido
   legítimo.
3. **Sinal sintético ≠ percepção real.** A observabilidade de jornadas mede
   se a experiência *funciona* (sonda sintética); a percepção do cliente mede
   como ela foi *vivida* (satisfação, esforço, feedback). Correlacionam-se
   por jornada/canal/janela — nunca se substitui um pelo outro.
4. **Todo KPI de eficiência anda em par com um guardrail de qualidade**
   (anti-Goodhart). Ex.: contenção só é reportada junto de resolução efetiva
   e reincidência.
5. **Denominador explícito e congelado por versão.** A maior parte da
   maquiagem de KPI mora em redefinir quem entra no denominador. Toda fórmula
   declara numerador e denominador.
6. **Começar pequeno.** O catálogo completo é referência; o que se mede no
   dia 1 é o núcleo de 12 KPIs, numa única jornada.


## 3. As seis dimensões

| # | Dimensão | Pergunta que responde | Fonte primária típica |
|---|---|---|---|
| 1 | **Customer Outcome** | O problema foi resolvido de verdade? | Transacional/CRM + percepção |
| 2 | **Customer Effort** | Quanto o cliente precisou fazer? | Pesquisa de esforço (CES) + logs |
| 3 | **Agent Experience (AX)** | Quão fácil é para um agente interagir com a empresa? | Logs de agentes/canais + testes sintéticos |
| 4 | **Trust & Reliability** | As decisões/operações foram corretas, reversíveis e auditáveis? | Transacional/CRM + logs de agentes |
| 5 | **Relationship & Loyalty** | A experiência fortalece ou corrói o relacionamento? | Pesquisa de percepção + CRM |
| 6 | **Observabilidade** | A jornada está de pé, rápida e executável ponta a ponta? | Testes sintéticos + telemetria |

As cinco primeiras dimensões vêm da pergunta original — como medir
atendimento quando um agente resolve pelo cliente. A sexta, observabilidade,
é a condição de possibilidade das outras: sem saber se a jornada funciona,
não há como interpretar percepção nem resultado.

## 4. As duas metades e a correlação

O CXIF conecta duas capacidades que costumam viver separadas:

- **Observabilidade de jornadas** observa se a experiência *funciona*:
  disponibilidade e execução de canais e jornadas, com testes sintéticos.
- **Percepção do cliente** entende como o cliente *percebe*: satisfação,
  esforço e feedback (NPS/CSAT/CES e confirmação de resultado).
- **CX Intelligence (a correlação)** conecta os dois sinais — por serviço,
  canal, jornada e janela — e ajuda a responder *por que* a experiência está
  boa ou ruim, e se o problema foi realmente resolvido. O fato transacional
  (o estorno caiu, o protocolo foi baixado) é o terceiro sinal, que ancora os
  outros dois.

```text
                 JORNADA DO CLIENTE
           Objetivo e necessidade do cliente
                         |
              +----------+----------+
              |                     |
     OBSERVABILIDADE DE      PERCEPÇÃO DO CLIENTE
     JORNADAS                - Satisfação (CSAT)
     - Disponibilidade       - Esforço (CES)
     - Execução sintética    - Recomendação (NPS)
     - Latência e erros      - Confirmação: "resolveu?"
              |                     |
              +----------+----------+
                         |
              CX INTELLIGENCE / ANALYTICS
          Correlação entre funcionamento técnico,
          fato transacional e experiência real
                         |
                  CUSTOMER OUTCOME
           O problema foi realmente resolvido?
```

## 5. Modelo comum mínimo de dados

Sem modelo comum, "correlação" vira duas telas lado a lado e uma opinião. O
mínimo viável é um dicionário compartilhado de dimensões, chaves de
correlação em três níveis e regras explícitas do que **não** pode ser
correlacionado.

### 5.1 Entidades e dimensões compartilhadas

| Entidade | Definição mínima |
|---|---|
| **Serviço** | O que a empresa oferece e pode falhar (ex.: cartão, conta, internet). |
| **Canal** | Meio de interação (voz/URA, WhatsApp, SMS, e-mail, chat, app, API/agente). |
| **Jornada** | Objetivo do cliente com início, etapas e estados finais de sucesso/falha definidos; sempre **versionada**. |
| **Motivo/intenção** | Por que o cliente veio, numa taxonomia única entre canais, também versionada. |
| **Janela** | Recorte temporal de agregação (hora/dia/semana), com fuso declarado. |
| **Caso** | Demanda concreta de um cliente (protocolo), com estado, evidência de resolução e promessas. |
| **Interação** | Um contato dentro de um caso (ligação, conversa, troca de mensagens, chamada de agente). |
| **Execução sintética** | Uma rodada de sonda sobre uma jornada, sempre marcada como sintética. |
| **Resposta de pesquisa** | Uma resposta de percepção, vinculada a caso/interação/jornada quando possível. |
| **Operação** | Ato com efeito no mundo (estorno, bloqueio, alteração), com executor, autorização e eventual reversão. |
| **Agente** (futuro) | Quem agiu — agente da empresa, *Personal Agent* do cliente, humano — e com qual escopo de autorização. |

### 5.2 Chaves de correlação — três níveis, em ordem de força

1. **Nível do caso (exata).** O protocolo (`case_id`) presente na interação,
   na operação e no convite/resposta de pesquisa; identificadores de
   interação e de *trace* ligando logs de canal/API/agente. É o único nível
   que autoriza frases como "este cliente, que sofreu esta falha, avaliou
   assim".
2. **Nível agregado (jornada × canal × janela).** Observabilidade e
   percepção se encontram aqui: para a mesma jornada e versão, canal e
   janela, compara-se sucesso sintético/latência com CES/CSAT/NPS, abandono e
   recontato reais — com `n`, defasagem e incerteza declarados.
3. **Nível de incidente.** Janela de incidente declarada (início/fim, jornadas
   afetadas) como recorte especial do nível 2, para medir impacto em
   percepção e recontato antes/durante/depois.

### 5.3 Regras de honestidade da correlação

- **Sintético nunca vira percepção.** Sonda não responde pesquisa, não entra
  em denominador de CSAT/NPS/CES e é sempre marcada como sintética. Tráfego
  sintético também é excluído dos KPIs de jornada real (ou reportado
  separado).
- **Versão da jornada é parte da chave.** Se o menu/fluxo mudou, é outra
  versão; comparar antes/depois sem declarar a mudança invalida a leitura.
- **Defasagem declarada.** Percepção e reincidência chegam depois do fato
  técnico; toda análise declara a defasagem assumida.
- **Amostra e incerteza sempre visíveis.** Recorte com `n` pequeno não gera
  conclusão (proposta inicial a calibrar: não publicar recorte com `n < 30`;
  tratar 30–100 como indicativo). Taxa de resposta acompanha todo escore de
  pesquisa.
- **Correlação ≠ causa.** O framework gera hipóteses; causa se estabelece com
  incidente conhecido, mudança registrada ou experimento.
- **Denominadores reconciliáveis.** Casos abertos ≈ soma dos desfechos;
  pesquisas enviadas ≥ respostas; sondas = sucesso + falha. Se não
  reconcilia, o KPI da janela é marcado como não confiável.

### 5.4 Privacidade e LGPD (desenho, não detalhe)

- Identificador de cliente nos dados de medição é **pseudônimo**, suficiente
  para vincular recontato ao caso sem expor identidade no painel.
- Finalidade declarada: medir e melhorar a jornada. Dado de medição não vira,
  sem base legal e consentimento próprios, insumo de marketing ou de decisão
  sobre o cliente individual.
- Minimização: o modelo não precisa de conteúdo de conversa/gravação para
  funcionar; onde auditoria amostral precisar de conteúdo, acesso restrito,
  retenção definida e registro de acesso fazem parte do desenho.
- No futuro *agent-to-agent*: o escopo de autorização do *Personal Agent* é
  dado de primeira classe, porque confiança sem escopo é só fé. No Brasil, a
  LGPD (art. 20) já assegura revisão de decisão tomada unicamente por
  tratamento automatizado — contestação e reversão são, portanto, também
  objetos de medição.

## 6. Como ler o conjunto (padrões de diagnóstico)

O valor do CXIF não está em números isolados, e sim em combinações que contam
uma história verificável:

| Padrão observado | Leitura provável | Próxima verificação |
|---|---|---|
| Sucesso sintético ↓, CES/CSAT reais ↓, recontato ↑ na mesma janela | Falha técnica com impacto real. | Incidente? A etapa que falhou na sonda é a do abandono real? |
| Sucesso sintético estável, CSAT ↓, resolução ↓ | A jornada "funciona", mas o resultado/política desagrada. | Auditoria de decisões; promessas cumpridas; comentários da pesquisa. |
| Contenção ↑, resolução estável/↓, abandono ↑ | Automação "segurando" o cliente sem resolver. | Sucesso automatizado qualificado; handoff; repetição de informação. |
| CES ↑ (mais fácil), reincidência ↑ | Ficou fácil *encerrar*, não resolver. | A evidência de resolução está frouxa? |
| Latência p95 ↑, CSAT estável, abandono na etapa ↑ | Cauda técnica expulsando uma minoria silenciosa. | Quem abandona não responde pesquisa: viés de sobrevivência. |
| Tudo verde no sintético, reclamações formais ↑ | Ponto cego: a jornada real divergiu da sintética ou está fora da cobertura. | Cobertura de observabilidade; funil real × sintético por etapa. |

## 7. Governança e anti-*gaming*

> Quando uma medida vira meta, ela deixa de ser uma boa medida — a menos que
> o desenho impeça o atalho.

Defesas embutidas:

1. **Pares obrigatórios.** Eficiência nunca anda sozinha: contenção ↔
   resolução + reincidência; velocidade ↔ reversão; esforço percebido ↔
   resolução efetiva.
2. **Denominador congelado e público.** Exclusões ("casos inelegíveis") são
   contadas e reportadas, não escondidas. Mudança de definição cria versão
   nova, vale daqui para frente e exige ponte de comparabilidade.
3. **Evidência, não declaração.** Resolução, sucesso e prontidão para agentes
   exigem evidência verificável (estado transacional, sonda, auditoria), não
   clique ou autodeclaração.
4. **Pesquisa protegida.** Amostragem definida pelo framework, não por quem é
   medido; proibido induzir nota; NPS/CSAT/CES nunca são meta individual de
   atendente — são da jornada/sistema.
5. **Auditoria amostral independente** de decisões, handoffs e classificações.
6. **Guardrail que piora invalida a comemoração.**
7. **Nenhuma meta sem linha de base.** Primeiro mede-se algumas semanas;
   depois promete-se número. SLO de 100% é proibido por desenho.

Papéis mínimos: um **dono do framework** (definições e versões), um **dono
por jornada** (metas e leitura) e revisão periódica enxuta (semanal para
operação, mensal para a jornada, trimestral para o próprio framework —
cadência proposta, a calibrar).

## 8. Limitações declaradas

- Este framework é uma **proposta**; volumes, chaves, taxonomias e qualidade
  de vínculo de qualquer organização real são desconhecidos até serem
  medidos. Toda afirmação de maturidade ("mensurável hoje" /
  "instrumentar") é hipótese a validar.
- **Evidência de resolução** varia por jornada e pode ser o item mais caro de
  instrumentar; sem ela, "resolução efetiva" degrada para "encerramento" e o
  framework perde o centro.
- **Viés de pesquisa** é estrutural: quem abandona ou está furioso responde
  menos (ou mais). Escores descrevem respondentes.
- **Correlação sintético × percepção** pode ser fraca onde o sofrimento real
  está fora do caminho sintético (autenticação, dado inconsistente,
  política). Resultado fraco também informa: indica onde a sonda não enxerga.
- KPIs de futuro *agent-to-agent* são desenho antecipado: definem o que
  instrumentar quando houver interação real, e não devem gerar número antes
  disso.
