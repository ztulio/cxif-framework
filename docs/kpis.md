# Catálogo de KPIs do CXIF

> **Versão 0.1 — proposta para discussão e calibração.**
> Números de meta/limiar citados sem fonte são **propostas/hipóteses a
> calibrar** com linha de base real, não benchmarks de mercado. Nenhum
> benchmark externo de desempenho é adotado como meta neste documento.

## Convenções

- **Janela de reporte:** diária para observabilidade/operação, semanal para
  resultado/esforço, mensal/trimestral para relacionamento (proposta).
- **Percentis** (p50/p90/p95) em vez de médias para tempos: a média esconde a
  cauda, e é na cauda que mora o cliente insatisfeito.
- **Pesquisa sempre com `n` e taxa de resposta.** Recorte com `n` pequeno não
  gera conclusão (proposta inicial: `n < 30` não publica; 30–100 é
  indicativo — a calibrar).
- **Recortes padrão:** serviço × canal × jornada (versionada) × janela, mais
  motivo/intenção quando houver taxonomia.
- **Maturidade:** **Hoje** = mensurável com dados que percepção,
  observabilidade e transacional já produzem; **Instrumentar** = exige novo
  evento, chave ou taxonomia; **Futuro A2A** = depende de interações
  *agent-to-agent* reais.
- ⭐ = pertence ao núcleo de 12 KPIs.

## 1. Customer Outcome — o problema foi resolvido?

| KPI | Definição e fórmula | Armadilhas | Maturidade |
|---|---|---|---|
| **Taxa de resolução efetiva** ⭐ | Casos cujo objetivo foi de fato alcançado, com **evidência** (estado transacional final, confirmação do cliente ou auditoria) ÷ casos abertos/devidos na janela. | Status "fechado" clicado por atendente/bot ≠ resolvido. Sem evidência, vira métrica de encerramento. | Instrumentar |
| **Tempo até a resolução (TTR)** ⭐ | p50 e p90 de (resolução − abertura) dos casos resolvidos. | Excluir casos ainda abertos enviesa para baixo: reportar também % aberto além do prazo. Regra de "parar o relógio" precisa ser explícita. | Instrumentar |
| **Taxa de reincidência/recontato** ⭐ | Casos resolvidos com novo contato pelo mesmo motivo em 7 dias (e 30, quando couber) ÷ casos resolvidos. | Exige identidade pseudônima + taxonomia de motivo consistente entre canais; recontato por outro canal conta. Janela é hipótese a calibrar. | Instrumentar |
| **FCR qualificado** | Resolução efetiva no 1º contato, com evidência e sem recontato em 7 dias ÷ casos abertos. | FCR autodeclarado é inflável; se não der para qualificar, chamar de "FCR declarado" e nunca usar como meta isolada. | Instrumentar |
| **Cumprimento do resultado prometido** | Promessas com prazo (estorno, retorno, envio) cumpridas no prazo ÷ promessas vencidas. | Só mede o que foi registrado como promessa; registrar pouco "melhora" o KPI (guardrail: promessas por caso). | Instrumentar |
| **Taxa de conclusão de jornada (real)** | Jornadas reais concluídas com sucesso ÷ jornadas reais iniciadas. | Definir "iniciada" tarde demais (só quem autenticou) infla a taxa. | Instrumentar |

## 2. Customer Effort — quanto o cliente precisou fazer?

| KPI | Definição e fórmula | Armadilhas | Maturidade |
|---|---|---|---|
| **CES transacional** ⭐ | "[Empresa] facilitou a resolução do meu problema", escala 1–7 (CES 2.0); reportar **média e % de respostas 5–7**. | Misturar escalas/direções destrói a série. CES bom com resolução ruim = "foi fácil não resolver": ler com Outcome. | Hoje (padronizar escala) |
| **Interações por caso resolvido** ⭐ | Total de interações vinculadas ÷ casos com resolução efetiva. | Exige vincular interações ao caso; contar só o canal de origem subestima. Meta não é 1 a qualquer custo. | Instrumentar |
| **Intervenções humanas por resolução** | Intervenções humanas ÷ casos resolvidos (e % com zero intervenção). Hoje: transferências; amanhã: pedidos de aprovação ao cliente pelo agente. | Zero intervenção só é bom com resolução e confiança boas. Dificultar acesso ao humano "melhora" este KPI e piora todos os outros. | Instrumentar → Futuro A2A |
| **Repetição de informação** | Interações em que o cliente repetiu dado já fornecido ÷ interações auditadas/amostradas. | Detecção automática é difícil; começar por pergunta de pesquisa como proxy + auditoria. | Instrumentar (proxy: Hoje) |
| **Taxa de abandono de jornada** | Jornadas abandonadas ÷ iniciadas, **por etapa** do funil. | Abandono pode ser sucesso (achou a resposta) ou desistência; distinguir cruzando com recontato e CES. | Instrumentar |
| **Tempo ativo do cliente** | Tempo que o cliente gastou falando/digitando/esperando, por caso resolvido (mediana). No futuro A2A, tende a zero — e esse é o ponto. | Empurrar trabalho para depois ("aguarde o e-mail") não reduz esforço total. | Instrumentar |

## 3. Agent Experience (AX) — quão fácil é interagir sendo um agente?

Hoje o "agente" mensurável é o canal automatizado da própria empresa (URA,
chatbot, API). O desenho já nasce pronto para o *Personal Agent* externo: os
mesmos KPIs passam a ser medidos nas interações *agent-to-agent*.
Aprofundamento em [`ax.md`](ax.md).

> **Distinção obrigatória:** *deflection* = o contato nem virou demanda
> (denominador em parte inobservável); *containment* = a conversa ficou no
> canal automatizado sem humano; *resolution* = o problema acabou. Contida ≠
> resolvida; deflectida pode ser desistência. O CXIF **não usa deflection
> como KPI de sucesso** — no máximo como diagnóstico, ao lado de resolução e
> reincidência.

| KPI | Definição e fórmula | Armadilhas | Maturidade |
|---|---|---|---|
| **Taxa de sucesso automatizado qualificado** ⭐ | Casos automatizados com resolução efetiva e sem reincidência em 7 dias ÷ casos iniciados no canal automatizado. É contenção **filtrada por resultado**. | Denominador só com casos "elegíveis" definidos a posteriori infla o número; elegibilidade é definida antes, por jornada/intenção. | Instrumentar |
| **Taxa de contenção (diagnóstico, não meta)** | Conversas encerradas sem humano ÷ conversas iniciadas no canal. | Sobe quando o cliente desiste ou quando se esconde a opção de humano. Nunca reportar sozinha. | Hoje/Instrumentar |
| **Compreensão correta de intenção** | Solicitações compreendidas na primeira tentativa ÷ solicitações amostradas/auditadas. | Acurácia só nos casos que o sistema julgou compreender é circular; exige amostra auditada ou sinal de reformulação. | Instrumentar |
| **Latência de interação com o agente** | p50/p95 do tempo entre a requisição do agente/canal e a resposta útil da empresa. | Resposta rápida e errada é pior que lenta e certa; ler com erro e resolução. | Hoje/Instrumentar |
| **Taxa de erro agent-to-agent** | Requisições de agentes que falham por erro da empresa ÷ requisições válidas de agentes. | Separar erro legítimo do solicitante de erro da empresa; taxonomia de erros versionada e auditável. | Futuro A2A |
| **Cobertura de jornadas *agent-ready*** | Jornadas prioritárias expostas de forma estruturada e executável por agentes (contrato, autenticação delegada, idempotência, recibo) ÷ jornadas prioritárias. | Declarar "pronta" sem teste sintético executando a jornada é slide, não prontidão. | Instrumentar → Futuro A2A |
| **Handoff bem-sucedido** | Passagens para humano (ou pedido de decisão ao cliente) com contexto íntegro, sem repetição ÷ handoffs realizados (amostra auditada). | Handoff não é fracasso; handoff sem contexto é. Protege contra a meta burra de "zero humano". | Instrumentar |

## 4. Trust & Reliability — foi correto, seguro e reversível?

| KPI | Definição e fórmula | Armadilhas | Maturidade |
|---|---|---|---|
| **Taxa de reversão/correção de operações** ⭐ | Operações revertidas/corrigidas ÷ operações executadas. | Dificultar a reversão derruba o KPI e destrói confiança; ler com reclamações e tempo para corrigir. | Instrumentar |
| **Decisões corretas (auditoria)** | Decisões conformes à política e aos fatos ÷ decisões auditadas em amostra estratificada (incluindo negativas). | Separa "API excelente, decisão péssima" de experiência boa. Exige critério de auditoria escrito. | Instrumentar |
| **Incidentes de segurança/privacidade** | Incidentes confirmados por 100 mil operações, **mais contagem absoluta e severidade**. | Subnotificação é o pior cenário: KPI bom com cultura de esconder incidente. | Instrumentar |
| **Rastreabilidade ponta a ponta** | Casos reconstruíveis (quem pediu, com que autorização, o que foi executado, com que evidência) ÷ casos amostrados. | Sem rastreabilidade, os demais KPIs de confiança são opinião. | Instrumentar → Futuro A2A |
| **Tempo para corrigir** | p50/p90 de (correção completa − detecção do erro). | Registrar também quando o cliente reclamou; errar é inevitável, demorar a corrigir é escolha. | Instrumentar |
| **Confiança declarada** | Item de pesquisa dedicado: confiança para a empresa resolver/agir em nome do cliente (média e % *top-box*). | Comunicação boa eleva confiança declarada sem melhora operacional; triangular com Outcome/Trust objetivos. | Hoje (novo item) |

## 5. Relationship & Loyalty — o relacionamento sai mais forte?

| KPI | Definição e fórmula | Armadilhas | Maturidade |
|---|---|---|---|
| **NPS transacional (por jornada)** ⭐ | % promotores (9–10) − % detratores (0–6), pergunta 0–10, sempre com `n` e taxa de resposta. | Intenção declarada, não comportamento. Amostra enviesada; nunca meta individual de atendente. | Hoje |
| **CSAT do resultado** ⭐ | Satisfação com o **resultado** obtido (não com o atendente): respostas satisfeitas (*top-2*) ÷ respostas válidas. | Perguntar antes de o resultado se confirmar mede esperança, não resultado. Momento da coleta faz parte da definição. | Hoje (ajustar pergunta/momento) |
| **NPS relacional** | Probabilidade de recomendar a empresa, em amostra da base, sem vínculo com interação específica. | Move devagar; não atribuir variação a ação pontual sem evidência. População diferente do NPS transacional. | Hoje/Instrumentar |
| **Retenção / churn** | Clientes retidos ÷ clientes no início do período, idealmente segmentado por exposição a jornadas boas/ruins. | Muitas causas fora do atendimento; correlação exige desenho por coortes. | Instrumentar |
| **Reclamações formais por volume** | Reclamações registradas ÷ 10 mil clientes (ou operações). | Sinal tardio, mas duro. Facilitar/dificultar o canal move o KPI sem mover a experiência. | Instrumentar |
| **Preferência do Personal Agent** | Quando o agente pode escolher entre fornecedores legítimos, frequência com que escolhe esta empresa — e por quais critérios. | O KPI mais especulativo do catálogo: direção estratégica, não meta. "Otimizar para o agente" contra o cliente é o oposto do framework. | Futuro A2A |

## 6. Observabilidade — a jornada está de pé e executável?

Leitura SRE: cada indicador é um **SLI** (medida: eventos bons ÷ eventos
válidos), que pode ganhar um **SLO** (meta em janela) e um ***error budget***
(1 − SLO). SLO de 100% é proibido por desenho. Aprofundamento em
[`observabilidade.md`](observabilidade.md) e
[`testes-sinteticos.md`](testes-sinteticos.md).

| KPI | Definição e fórmula | Armadilhas | Maturidade |
|---|---|---|---|
| **Disponibilidade sintética da jornada** ⭐ | Sondas que conseguem alcançar a jornada/canal ÷ sondas executadas. | Mede "a porta está aberta", não "o problema foi resolvido". Declarar cobertura da sonda (origens, horários, frequência). | Hoje |
| **Sucesso sintético ponta a ponta** ⭐ | Execuções sintéticas que completam a jornada até o estado final esperado, com asserções por etapa ÷ execuções iniciadas. | Jornada sintética simplificada demais superestima a experiência real; versionar junto da jornada real. | Hoje/Instrumentar |
| **Latência p95 da etapa crítica** ⭐ | p95 (e p50) do tempo de resposta das etapas percebidas pelo cliente/agente. | Otimizar a etapa medida empurrando espera para a seguinte; medir também o tempo total. | Hoje |
| **Taxa de erro técnico da jornada** | Execuções que falham por erro técnico atribuível à empresa, por etapa e tipo ÷ execuções totais. | Erro de negócio legítimo (ex.: saldo insuficiente) não é erro técnico. | Hoje/Instrumentar |
| **MTTD / MTTR de incidentes de jornada** | Tempo para detectar e para restaurar uma jornada degradada. | Incidente só "existe" quando alguém declara; detecção sintética automática reduz o viés. | Instrumentar |
| **Consumo de *error budget*** | Falhas observadas ÷ falhas permitidas pelo SLO na janela móvel. | SLO frouxo nunca estoura; SLO apertado vira ruído. Calibrar com linha de base. | Instrumentar |
| **Cobertura de observabilidade** | Jornadas prioritárias com sonda ponta a ponta + alertas + dono nomeado ÷ jornadas prioritárias. | Cobertura nominal (sonda existe, ninguém olha o alerta) não é cobertura. | Hoje/Instrumentar |

## 7. O núcleo de 12 KPIs

Critério: cobrir as seis dimensões, misturar percepção real, funcionamento
sintético e fato transacional, e ser medível numa única jornada sem
plataforma nova.

| # | KPI núcleo | Dimensão | Por que está no núcleo |
|---|---|---|---|
| 1 | Taxa de resolução efetiva | Outcome | O resultado; sem ele, todo o resto é teatro. |
| 2 | Tempo até a resolução (p50/p90) | Outcome | Resultado também é prazo; a cauda importa. |
| 3 | Taxa de reincidência/recontato (7d) | Outcome | Detector de falsa resolução. |
| 4 | CES transacional (média + % 5–7) | Effort | Esforço percebido, comparável entre canais. |
| 5 | Interações por caso resolvido | Effort | Esforço objetivo, sem depender de pesquisa. |
| 6 | Sucesso automatizado qualificado | AX | Automação honesta: contenção filtrada por resultado. |
| 7 | Taxa de reversão/correção | Trust | "Resolveu errado" em número duro. |
| 8 | CSAT do resultado | Loyalty | Satisfação que sobrevive à ausência de atendente. |
| 9 | NPS transacional da jornada | Loyalty | Termômetro de relacionamento por jornada. |
| 10 | Disponibilidade sintética da jornada | Observabilidade | A porta está aberta? |
| 11 | Sucesso sintético ponta a ponta | Observabilidade | A jornada é executável até o fim? |
| 12 | Latência p95 da etapa crítica | Observabilidade | A experiência de quem teve azar (a cauda). |

**Guardrails desde o dia 1:** abandono por etapa, contenção como diagnóstico,
`n`/taxa de resposta de toda pesquisa e % de casos abertos além do prazo.
**Fora do núcleo, de propósito:** NPS relacional e churn (movem devagar),
auditoria de decisões e rastreabilidade (entram quando houver agente
executando operação), cobertura *agent-ready* e preferência do agente
(estratégicos/futuro), *error budget* formal (depois da linha de base).

## 8. O que acontece com os indicadores tradicionais

| Indicador clássico | Veredito no CXIF | Por quê |
|---|---|---|
| **TMA** | Rebaixar a diagnóstico operacional; nunca meta de qualidade. | Mede custo do mecanismo, não resultado. Substituído por TTR + tempo ativo do cliente. |
| **TME** | Manter como diagnóstico de canal, em percentil. | Espera é esforço real enquanto houver humano esperando. |
| **FCR** | Manter, **qualificado** (evidência + sem reincidência). | Autodeclarado é inflável. |
| **NPS** | Manter, dividido em transacional e relacional. | Termômetro útil, prova fraca. Nunca meta individual. |
| **CSAT** | Manter, migrando de atendente para **resultado**. | Sobrevive à ausência de atendente. |
| **CES** | **Promover** a KPI de primeira classe (escala fixa). | Esforço é o que o *Personal Agent* promete eliminar. |
| **Automação/contenção/deflection** | Rebaixar a diagnóstico com guardrails; proibido como meta isolada. | Sobem também quando o cliente desiste. |
| **Disponibilidade de canal** | Manter e elevar para disponibilidade/sucesso **da jornada**. | Canal no ar com jornada quebrada é 99,9% de *uptime* e cliente insatisfeito. |

## 9. Fontes das definições consagradas

- **NPS** — pergunta 0–10; promotores 9–10, neutros 7–8, detratores 0–6;
  NPS = % promotores − % detratores (−100 a +100). Origem: Fred
  Reichheld/Bain & Company.
- **CES** — origem CEB (hoje Gartner), *Harvard Business Review*, 2010
  ("Stop Trying to Delight Your Customers"); CES 2.0 usa a afirmação
  "[empresa] facilitou a resolução" em escala 1–7 de concordância.
- **Deflection × containment × resolution** — distinção publicada pela
  própria indústria de agentes de atendimento; ver também [`ax.md`](ax.md).
- **SLI/SLO/error budget** — tradição SRE (Google SRE Book/Workbook):
  <https://sre.google/workbook/implementing-slos/>

> As fontes embasam **definições e fórmulas**, não metas. Metas nascem de
> linha de base própria.
