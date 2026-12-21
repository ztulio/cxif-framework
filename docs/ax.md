# Agent Experience (AX): o agente como usuário

> **Status:** síntese conceitual para discussão. Afirmações de mercado são
> marcadas quanto à natureza da fonte — **[EVIDÊNCIA]**, **[DADO DE
> FORNECEDOR]**, **[PREVISÃO]**, **[FONTE SECUNDÁRIA]** ou **[INTERPRETAÇÃO]**.
> Dados de fornecedores descrevem o que quem vende declara; não são verdade
> neutra. Confirme na fonte primária antes de usar em decisão ou apresentação
> externa.

## 1. O que é AX

**Agent Experience (AX)** é a experiência que uma empresa proporciona aos
agentes que representam seus clientes: quão bem um agente consegue
**descobrir** o que o serviço faz, **chamá-lo de forma confiável** e **se
recuperar quando algo falha**.

O termo foi cunhado por Mathias Biilmann (Netlify) em janeiro de 2025, como
extensão da *Developer Experience* (DX): DX otimiza para o humano que
constrói; AX, para o agente que o humano envia em seu nome **[EVIDÊNCIA]**
(<https://www.netlify.com/agent-experience/>). Ou seja: AX não é um termo
inventado por este framework — é uma disciplina emergente, com nome, data e
autor, nascida em ferramentas para desenvolvedores e aqui estendida ao
atendimento ao cliente.

A consequência estratégica: hoje as empresas competem pela atenção do
consumidor (aplicativos, sites, UX/UI, campanhas). Num futuro orientado por
*Personal Agents*, a disputa passa a ser também pela capacidade de atender
adequadamente os agentes dele. Se uma empresa não disponibiliza informações
estruturadas, interfaces adequadas e recuperação de erro legível por máquina,
ela pode deixar de ser considerada pelo agente — sem nunca ter falado com o
cliente. **AX pode se tornar tão importante quanto UX foi para a
transformação digital.**

Exemplo: ao contratar um serviço, o *Personal Agent* consulta empresas e
compara preço, cobertura, qualidade, SLA, histórico de reclamações, condições
contratuais e capacidade de resolver problemas. Quem não é legível para o
agente não entra na comparação.

### Os dois lados da AX

1. **AX voltada ao agente** (o agente é o usuário): descoberta, chamada
   confiável, erros acionáveis, recuperação. Mede-se com testes sintéticos e
   telemetria — ver [`testes-sinteticos.md`](testes-sinteticos.md).
2. **AX voltada ao humano que delega**: prévia de intenção antes de agir,
   "dial de autonomia" por tipo de tarefa, justificativa explicável, trilha
   de auditoria com desfazer, caminho de escalação. Mede-se com percepção:
   "você entendeu o que o agente fez em seu nome?" e "você conseguiria
   desfazer?" são perguntas que nenhum log responde **[INTERPRETAÇÃO]**.

O CXIF precisa dos dois lados: o primeiro pertence à observabilidade de
jornadas; o segundo, à percepção do cliente.


## 2. Onde estamos: infraestrutura pronta, volume autônomo ainda pequeno

- *Personal Agents* de consumo já existem desde 2025, mas com **autonomia
  supervisionada**: pausam para aprovação em ações sensíveis, e a
  confiabilidade em tarefas abertas está longe de total **[EVIDÊNCIA]**. O
  cenário relevante de curto prazo não é "agente resolve tudo sozinho", e sim
  **o agente executa o caminho feliz e chama o humano nas exceções** — o
  desenho de medição precisa capturar conclusão sem intervenção *e*
  qualidade do escalonamento.
- Protocolos convergiram em **camadas complementares**, cada uma respondendo
  a uma pergunta: ferramentas/contexto (MCP), agente↔agente (A2A),
  comércio/checkout, autorização/mandato (ex.: AP2), pagamento
  máquina-a-máquina e legitimidade do agente. Vários migraram para fundações
  neutras em 2025–2026, o que reduz risco de *lock-in* — mas as versões ainda
  são jovens **[EVIDÊNCIA + FONTE SECUNDÁRIA]**.
- Previsões de trilhões em comércio agêntico medem, em geral, gasto **tocado**
  por agentes (descoberta, comparação, carrinho), não gasto **executado
  autonomamente**; a confiança do consumidor para delegar sem aprovação
  continua baixa **[PREVISÃO vs. EVIDÊNCIA]**. Analogia para atendimento:
  haverá muito volume de agentes *consultando e preparando* antes de haver
  volume *executando sem humano no loop*. O CXIF mede as duas coisas
  separadamente: **influência/preparação** vs. **execução autônoma
  verificada**.
- Previsões oficiais de resolução autônoma em atendimento (ex.: 80% dos
  problemas comuns até 2029, Gartner, 2025) são **[PREVISÃO]** com
  qualificadores — problemas *comuns*, *2029* — e o lado econômico da tese já
  foi revisado em análises posteriores **[FONTE SECUNDÁRIA]**. Use como
  cenário para desenhar medição, não como meta de planejamento.

**Implicação:** preparar a **medição** agora é barato e reversível; apostar
arquitetura pesada num protocolo específico, hoje, é prematuro. Adote a
camada, não case com a versão.

## 3. A briga real de medição já começou — e é sobre o denominador

A indústria de agentes de atendimento passou a publicar a distinção que o
CXIF adota **[EVIDÊNCIA de prática de mercado]**:

| Métrica | O que conta | O que ela esconde |
|---|---|---|
| *Deflection* | Consultas que nunca chegaram a um humano | Se o cliente resolveu, desistiu ou voltou por outro canal |
| *Containment* | Conversas com IA que terminaram sem handoff | Diferença entre "saiu satisfeito" e "desistiu frustrado" |
| Resolução automatizada declarada | Conversa relevante + correta + sem handoff, segundo avaliação (geralmente do próprio fornecedor) | Conflito de interesse quando quem avalia é quem cobra |
| **Resolução verificada** | Estado final confirmado no sistema de registro + sem recontato na janela declarada | Exige acesso ao sistema de registro e janela de recontato |

Formas documentadas de inflar o número:

- **Resolução assumida por silêncio:** contar como resolvido — inclusive para
  cobrança — o caso em que o cliente simplesmente não voltou em 24h/72h.
- **Mudança de denominador:** excluir conversas "sem oportunidade de
  responder" elevou, num exemplo publicado pelo próprio fornecedor, uma taxa
  de 33% para 50% sem resolver um caso a mais.
- **Envolvimento vendido como resolução:** agente "envolvido" em quase todas
  as conversas, resolvendo ponta a ponta cerca de metade; o número maior vai
  para o slide.
- **Reabertura escondida:** a taxa de casos "resolvidos" que reabrem em
  24–48h/7 dias é o detector mais claro de resolução genuína — e a métrica
  que menos aparece.

Ao mesmo tempo, **preço por resultado** transformou a métrica em contrato:
fornecedores cobram por *outcome* (resolução confirmada/assumida) ou por
resolução acordada **[EVIDÊNCIA + DADO DE FORNECEDOR]**. Quando a métrica
vira fatura, a definição de "resolvido" vira cláusula disputável. Surge um
papel novo e neutro: **auditoria de resultado** — uma régua operada por quem
não vende o agente.

**Amarras do CXIF para qualquer indicador de resolução:**

1. **Denominador declarado** (todas as conversas? só as que a IA participou?
   só as elegíveis — elegibilidade definida *antes*, por jornada/intenção);
2. **Janela de reincidência explícita** (24h, 7 dias, 30 dias — por jornada);
3. **Fonte de verificação identificada** (confirmação do cliente, avaliação
   automática ou estado no sistema de registro).

E um quadro mínimo anti-maquiagem por jornada: envolvimento, contenção,
resolução declarada, resolução verificada, reabertura e esforço do cliente —
sempre com denominador e janela escritos ao lado do número.

## 4. AX já é mensurável com agentes sintéticos

A Netlify mantém o **AXIS**, framework aberto que executa agentes reais
contra cenários e pontua alcance do objetivo, qualidade do serviço, ambiente
e comportamento do agente — um "Lighthouse para AX" **[EVIDÊNCIA]**.

Transporte para atendimento **[INTERPRETAÇÃO]**: um **score de AX por
jornada**, em que um agente sintético tenta resolver tarefas canônicas
("contestar cobrança duplicada", "segunda via") na superfície que a empresa
expõe — API, ferramenta MCP, agente A2A, ou mesmo fluxo web — medindo
descoberta, sucesso, latência, qualidade dos erros (código específico +
próximo passo acionável) e recuperação. É começar pequeno: uma jornada, um
score, repetível. Desenho em [`testes-sinteticos.md`](testes-sinteticos.md).

Alerta simétrico: nem todo artefato "pronto para agentes" é lido por agentes
(o caso do `llms.txt`, sem confirmação de consumo espontâneo pelas grandes
plataformas, é o exemplo clássico **[EVIDÊNCIA de não-adoção]**). Antes de
recomendar qualquer superfície de descoberta, exija **evidência de consumo**:
quem buscou, com qual identidade e com qual resultado. Medir a publicação do
artefato é *deflection*; medir o uso bem-sucedido é resolução.

## 5. Identidade, autorização e mandato

Como a empresa sabe que aquele agente realmente representa o cliente? Como
limitar permissões, auditar e evitar operações não autorizadas?

O ecossistema converge para **mandato verificável**, não login compartilhado:
prova de *quem autorizou o quê, com quais limites* (mandatos assinados,
tokens com escopo por agente/fornecedor/categoria/valor/janela, assinatura
criptográfica de requisições de agentes aprovados) — o guarda-chuva "Know
Your Agent" (KYA) **[EVIDÊNCIA de movimento de mercado]**.

No desenho de medição, três requisitos:

- **Delegação, não impersonação:** o evento registra cliente (`sub`) e agente
  (`act`) separadamente, com escopo reduzido — repassar o token do usuário
  adiante é o anti-padrão. Auditoria de cadeias longas de delegação ainda é
  problema aberto.
- **Identidade dupla em todo evento *agent-to-agent*:** quem é o cliente,
  qual agente agiu, com qual mandato/escopo e qual agente/sistema respondeu.
  Sem isso, não há como atribuir resultado, erro ou responsabilidade.
- **Escopo como métrica de confiança:** taxa de autonomia consentida por tipo
  de tarefa, ações bloqueadas por política e reversões após contestação são
  indicadores de Trust — ver [`kpis.md`](kpis.md).

No Brasil, a LGPD (art. 20) já assegura revisão de decisão automatizada, e o
marco legal de IA segue em tramitação (estado em novembro de 2026)
**[EVIDÊNCIA de tramitação, via fontes secundárias]**. Explicabilidade,
contestação e minimização de dados são requisitos de medição, não só de UX:
quantos dados pessoais a empresa exigiu vs. o mínimo necessário é, ele mesmo,
um indicador de AX que um bom *Personal Agent* vai preferir.

## 6. Riscos e contraexemplos

- **Otimizar custo/contenção degrada qualidade com atraso.** Caso público
  conhecido: operação que celebrou chats assumidos e equivalentes de equipe,
  admitiu queda de qualidade e voltou a contratar humanos — sem abandonar a
  IA **[EVIDÊNCIA]**. Os números celebrados eram de *deflection*, não de
  resolução verificada; satisfação é indicador defasado. Antídoto: indicadores
  antecedentes de dano (reabertura, recontato multicanal, escalonamento
  tardio, reclamação formal).
- **"Foi o bot" não é defesa.** Tribunal canadense responsabilizou uma
  companhia aérea pelo que seu chatbot informou, rejeitando a tese de
  "entidade separada" **[EVIDÊNCIA — decisão de tribunal de pequenas
  causas]**. Toda resposta do agente da empresa é fala da empresa: precisão
  factual e conformidade são gestão de risco, e a trilha auditável é
  evidência.
- **O agente é superfície de ataque.** Instruções maliciosas escondidas em
  descrições de ferramentas (*tool poisoning*) já demonstraram sequestro de
  agentes **[EVIDÊNCIA — pesquisa de segurança]**. Todo conteúdo vindo do
  outro lado é dado não confiável que pode conter instruções. Medir tentativas
  de injeção detectadas e ações bloqueadas faz parte da dimensão de confiança
  — sem isso, "taxa de sucesso A2A" pode estar medindo sucesso do atacante.
- **Score inferido pode virar teatro.** QA automático em 100% das conversas e
  "CSAT inferido" são produtos reais **[EVIDÊNCIA de prática]**, mas a mesma
  família de modelos que atende não pode ser a única a avaliar: mede
  consistência com um padrão, não necessariamente "o cliente ficou bem".
  Score inferido exige **calibração periódica contra percepção humana** —
  confirmação de resultado de um toque ("resolveu?"), CSAT/NPS relacionais e
  esforço comportamental.
- **Conflito de interesse do agente.** Protocolos resolvem *autorização*, não
  *lealdade*: quem paga pelo agente tende a moldar seu comportamento (ranking
  patrocinado, parceiros favorecidos). Medir lealdade — por exemplo, testes
  sintéticos comparando a recomendação do agente com o melhor resultado
  objetivo para o perfil — é linha futura sensível, não primeiro passo
  **[INTERPRETAÇÃO]**.

## 7. O que pode não acontecer

A tese do CXIF não depende do futuro máximo:

1. O *Personal Agent* pode virar apenas mais um canal, com aprovação humana em
   tudo que importa. O framework sobrevive medindo bem os modelos 1 e 2.
2. Plataformas podem fechar o ecossistema e cobrar pedágio; AX viraria
   otimização para um algoritmo, não para o cliente. Padrões abertos mitigam,
   não eliminam.
3. A economia pode não fechar: se o custo por resolução de IA superar o humano
   em operações de massa, a automação recua para triagem. Custo por resolução
   **verificada** é a proteção de planejamento.
4. Regulação pode tornar autonomia total juridicamente cara em setores
   sensíveis; o desenho provável é autonomia com limites (mandato) + humano
   responsável identificável.
5. Um incidente grande de segurança pode resetar a confiança do público por
   anos.

Mesmo assim, continua verdade que agentes da empresa já resolvem volume
relevante, que a definição de "resolvido" está sendo disputada
comercialmente e que medir resultado com independência tem valor. **A aposta
é no presente mal medido, não só no futuro.**

## Fontes principais

- Netlify — Agent Experience / AXIS: <https://www.netlify.com/agent-experience/>
- Fin (Intercom) — Resolution vs. Deflection Rate:
  <https://fin.ai/learn/resolution-rate-vs-deflection-rate>
- Gartner — previsão de IA agêntica em atendimento (05/03/2025) **[PREVISÃO]**:
  <https://www.gartner.com/en/newsroom/press-releases/2025-03-05-gartner-predicts-agentic-ai-will-autonomously-resolve-80-percent-of-common-customer-service-issues-without-human-intervention-by-20290>
- Stripe — Instant Checkout / Agentic Commerce Protocol:
  <https://stripe.com/newsroom/news/stripe-openai-instant-checkout>
- ANPD — sandbox regulatório de IA:
  <https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-3o-relatorio-parcial-de-monitoramento-do-sandbox-regulatorio-em-ia>
- τ-bench (avaliação de agentes por estado final): <https://arxiv.org/abs/2406.12045>

> Lista resumida. Itens marcados como fonte secundária ou dado de fornecedor
> devem ser confirmados na fonte primária antes de uso externo.
