# Exemplo de jornada: contestação de cobrança duplicada

> ⚠️ **Exemplo 100% hipotético.** Empresa, cliente, valores, tempos e
> desfechos são inventados para ilustrar o framework. Não é um caso real, não
> usa dados de nenhuma organização e não demonstra resultado algum.

## O cenário

Uma cliente fictícia percebe uma cobrança duplicada de **R$ 250** (valor
fictício) no cartão. No modelo *agent-to-agent*, ela diz ao seu *Personal
Agent*: "Meu cartão apresentou uma cobrança duplicada. Resolva isso." — e só
quer ser chamada se uma decisão humana for necessária.

## A jornada, passo a passo

| # | Etapa | Quem age | O que acontece |
|---|---|---|---|
| 1 | Detecção | *Personal Agent* | Identifica a cobrança duplicada no histórico autorizado pela cliente. |
| 2 | Delegação | Cliente | Autoriza a contestação, com escopo: contestar aquela transação, sem outras operações. |
| 3 | Solicitação | *Personal Agent* → empresa | Apresenta a contestação pela interface estruturada da empresa, com evidências e o mandato de autorização. |
| 4 | Validação | Agente/sistema da empresa | Valida identidade, autorização, dados da transação e regras de contestação. |
| 5 | Processamento | Empresa | Consulta sistemas internos, registra o caso com protocolo e promete desfecho em prazo declarado. |
| 6 | Acompanhamento | *Personal Agent* | Recebe o protocolo e acompanha o estado sem envolver a cliente. |
| 7 | Desfecho | Empresa → *Personal Agent* | Comunica o resultado (neste exemplo hipotético: estorno lançado) com evidência. |
| 8 | Confirmação | Cliente | É notificada de que resolveu e confirma com um toque: "resolveu? sim". |

Variantes que o desenho precisa prever: negativa fundamentada (resultado
legítimo, ainda que desagradável), pedido de informação adicional, escalação
para humano com contexto, erro da empresa exigindo reversão e contestação da
decisão automatizada pela cliente.

## Como o CXIF mediria esta jornada

Definições operacionais (a fechar antes de medir qualquer jornada real):

- **Sucesso da jornada:** contestação registrada com protocolo **e** desfecho
  comunicado.
- **Resolução efetiva:** desfecho executado — estorno lançado ou negativa
  fundamentada comunicada — **sem recontato pelo mesmo motivo em 7 dias**
  (janela proposta, a calibrar).
- **Abandono:** desistência antes do registro do protocolo, por etapa.
- **Etapa crítica de latência:** tempo até a primeira resposta útil da empresa
  ao agente (e, na versão voz/URA da mesma jornada, tempo até
  atendimento/primeira resposta da URA).

Leitura pelas seis dimensões, com valores **meramente ilustrativos**:

| Dimensão | O que se observaria nesta jornada | Valor ilustrativo* |
|---|---|---|
| Outcome | Resolução efetiva com evidência; tempo até a resolução; reincidência em 7 dias | Resolvido; 2 dias até o estorno; sem recontato |
| Effort | Interações da cliente; intervenções humanas; repetições de informação; CES | 2 interações (delegar e confirmar); 0 repetições |
| AX | Sucesso da solicitação do agente sem intervenção indevida; compreensão correta; latência de resposta; erro acionável se algo falhar | Solicitação aceita de primeira |
| Trust | Operação correta e reversível; trilha auditável (quem pediu, com que mandato, o que foi executado); reversões | Trilha completa; nenhuma reversão |
| Loyalty | CSAT do **resultado** após o desfecho confirmado; NPS da jornada; confiança declarada | Perguntado só depois do estorno cair |
| Observabilidade | Jornada sintética equivalente executável ponta a ponta; disponibilidade e latência da etapa crítica | Sonda sintética completa a jornada de teste |

\* Valores inventados para mostrar *o que* seria medido. Não são metas nem
resultados.

## A mesma jornada hoje (humano + URA)

Antes do *agent-to-agent*, a mesma contestação acontece por telefone: a
cliente liga, navega na URA, talvez fale com um atendente, recebe protocolo e
aguarda o desfecho. É exatamente por isso que ela é uma boa jornada de prova
de conceito: tem início/fim claros, estado transacional verificável
(contestação aberta → analisada → estorno/negativa), promessa com prazo,
risco real de reincidência — e é o tipo de jornada que um *Personal Agent*
executaria no futuro. **Medir bem hoje o que o AX medirá amanhã.**

Na versão atual, somam-se indicadores de voz (latência de resposta,
interrupção, repetição, escalação com contexto — ver
[`../docs/voz.md`](../docs/voz.md)) e o sucesso sintético da jornada de URA
(ver [`../docs/testes-sinteticos.md`](../docs/testes-sinteticos.md)).

## O que este exemplo não prova

- Não prova que agentes resolverão contestações assim, nem em quanto tempo.
- Não prova que a empresa do exemplo exista ou opere dessa forma.
- Não substitui as definições operacionais que cada organização precisa fechar
  para a sua jornada real (evidência de resolução, janela de reincidência,
  taxonomia de motivo, momento da pesquisa).
