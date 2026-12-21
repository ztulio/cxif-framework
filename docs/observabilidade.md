# CX Observability: correlacionar funcionamento, fato e percepção

> **Status:** proposta conceitual para discussão. Valores de SLO citados são
> ilustrativos; meta boa nasce de linha de base medida. Capacidades de
> ferramentas citadas são declaradas pelos fornecedores, sem validação
> independente e sem preços.

## 1. A ideia

Duas dimensões costumam ser analisadas separadamente:

- **Observabilidade técnica:** disponibilidade de APIs e canais, latência,
  erros, filas, processamento, infraestrutura.
- **Indicadores de experiência:** NPS, CSAT, CES, reclamações, abandono.

**Customer Experience Observability (CX Observability)** acompanha a jornada
completa, relacionando eventos técnicos com resultados efetivos para o
cliente. A mudança de perspectiva é sair do monitoramento de sistemas e
canais para o **monitoramento de resultados**: quantos clientes tiveram o
problema efetivamente resolvido? Quantas jornadas falharam por
indisponibilidade técnica? Qual o impacto de uma falha de API na satisfação?
Quais problemas exigiram intervenção humana?

Isso aproxima o atendimento de conceitos de SRE, observabilidade,
monitoramento sintético e gestão de SLA — sem confundir os sinais:

```text
  SINAL SINTÉTICO               SINAL REAL (produção)         PERCEPÇÃO
  - jornada executou?           - volumes, erros, filas       - NPS/CSAT/CES
  - onde quebrou?               - abandono, recontato         - confirmação
  - em quanto tempo?            - resolução, reincidência     - comentários
              \                         |                         /
               +---- modelo comum: serviço × canal × jornada × janela ----+
                                          |
                              CX Intelligence / Analytics
                        (correlação, impacto estimado, priorização)
```

- O **sintético** diz *se funciona e onde quebra* (observabilidade de
  jornadas, testes sintéticos — ver [`testes-sinteticos.md`](testes-sinteticos.md)).
- O **real/transacional** diz *o que aconteceu* (resolução, reincidência,
  reversão).
- A **percepção** diz *como o cliente viveu* (satisfação, esforço,
  confiança).


## 2. A unidade certa é a jornada, não o canal

Um SLI de jornada — "a ligação completou, ouviu o menu esperado, navegou até
a opção X e obteve a informação Y dentro de Z segundos" — vale mais que "URA
no ar". Canal disponível com jornada quebrada é o cenário clássico: aplicativo
24h, URA perfeita, chatbot com 99,9% de disponibilidade, APIs rápidas, 95% de
automação — e clientes insatisfeitos porque os problemas não se resolvem.
**Isso é bom atendimento? Não.**

## 3. SRE aplicado a jornadas: SLI, SLO, error budget

Da tradição SRE (Google SRE Workbook):

- **SLI** (*Service Level Indicator*): medida quantitativa, recomendada como
  **razão entre eventos bons e eventos válidos**.
- **SLO** (*Service Level Objective*): meta interna para o SLI numa janela.
- **Error budget**: quanto de "ruim" o SLO permite (1 − SLO), com política
  explícita do que acontece quando o orçamento acaba — pausar mudança
  arriscada na jornada, priorizar confiabilidade, escalar a fornecedor com
  evidências.
- **Alertas por taxa de queima (*burn rate*)** em múltiplas janelas, mirando
  eventos significativos — não falha isolada, para não nascer com fadiga de
  alerta.

Exemplos de formato (**valores ilustrativos, não recomendações**):

| Jornada | SLI (bons / válidos) | SLO ilustrativo |
|---|---|---|
| Ligação → URA → opção de consulta | Jornadas sintéticas que completam as etapas no tempo-alvo / execuções válidas | 99% em 28 dias |
| Chat: primeira resposta útil | Sessões sintéticas com resposta no tempo-alvo e roteamento correto / total | 98% em 28 dias |
| API de consulta (base agent-to-agent) | Chamadas com sucesso e latência abaixo do limiar / total | 99,9% em 28 dias |
| Cliente sintético (avaliação de agente) | Cenários com estado final correto / execuções do cenário | Meta de qualidade, não de disponibilidade |

Cuidados específicos:

- **SLO só depois de linha de base**, abaixo de 100% e alcançável com esforço
  conhecido. SLO de 100% é inalcançável e paralisante.
- **Execução inválida ≠ falha do serviço.** Falha do próprio probe (rede de
  origem, reconhecedor de voz fora do ar) é classificada à parte e excluída
  do denominador — senão o SLO mede o monitoramento, não a jornada. A taxa de
  execuções inválidas é um SLI do próprio monitoramento.
- **Frequência define resolução.** Uma execução a cada 5 minutos são ~288/dia
  por jornada: detecta queima relevante em horas, não minutos. Frequência
  maior custa mais (chamadas/mensagens/tokens) — decisão de orçamento, não só
  técnica. Custo por execução é métrica de primeira classe, com teto.
- **SLO sintético ≠ SLO do cliente real.** O sintético amostra um caminho; o
  cliente real tem cauda longa (aparelho, rede, sotaque, pressa). Reportar os
  dois lado a lado, sem fundir os números.

## 4. Correlação entre sinal técnico e percepção

Percepção é multicausal (preço, política, fila, contexto) e defasada.
Correlação sintético × percepção serve para **priorizar e estimar impacto**,
não para provar causalidade sozinha. Desenhos que fortalecem a leitura:

1. **Janela de incidente:** comparar CSAT/CES/abandono/recontato em janelas
   com falha detectada pelo sintético vs. janelas equivalentes sem falha
   (mesmo canal, dia da semana, faixa de horário).
2. **Expostos × não expostos:** clientes cuja jornada passou pela
   rota/menu/API degradada vs. os demais, no mesmo período.
3. **Antes/depois com controle:** ao corrigir uma causa, medir a variação na
   jornada afetada e numa jornada controle (lógica de diferença-em-diferenças,
   mesmo que informal).
4. **Dose-resposta:** degradações maiores tendem a produzir quedas maiores; se
   a relação é monotônica, a hipótese ganha força.

Pré-requisitos práticos (o trabalho invisível):

- **Modelo comum de dimensões** — serviço, canal, jornada (versionada), etapa,
  janela — com os mesmos valores em todos os sinais. Sem isso, correlação é
  artesanato. Detalhes em [`framework.md`](framework.md).
- **Chave de ligação quando possível:** a pesquisa de percepção carrega o
  protocolo/jornada; quando não for possível, agrega-se por jornada × janela,
  aceitando leitura ecológica mais fraca.
- **Volume mínimo e incerteza:** NPS/CSAT por jornada × hora costuma ser
  ruidoso; janelas maiores, intervalos de confiança, supressão de amostras
  pequenas e `n` sempre ao lado do número.
- **Defasagem (*lag*):** alinhar pela data da jornada, não pela data da
  resposta da pesquisa.

Perguntas que a correlação deve responder:

- Quantas jornadas falharam por degradação técnica — e qual o CSAT/CES dessas
  vs. das saudáveis?
- Qual falha, se corrigida, tende a render mais percepção (impacto estimado =
  volume exposto × delta de satisfação/esforço)?
- Sintético "verde" e percepção caindo? O problema provavelmente é política,
  produto ou fila — esse desencontro é um achado valioso, não erro do
  monitoramento.
- Percepção estável e sintético degradando? Risco silencioso; corrigir antes
  de virar reclamação.

## 5. Traces de jornadas entre agentes e sistemas

Uma jornada entre agentes, APIs e sistemas precisa de identificador de
correlação ponta a ponta. O OpenTelemetry padroniza *traces*, métricas e logs
com propagação de contexto; para IA/agentes, existem convenções semânticas
`gen_ai.*` (invocação de agente, chamadas de modelo, execução de ferramentas,
MCP) — ainda em desenvolvimento, com mudanças frequentes. Implicação: adotar
nomes e estrutura, **fixar versão** e esperar renomeações; a semântica de
negócio (o que é resolução, reabertura, escalonamento) é definida pelo
framework, não pelo padrão de telemetria.

```text
trace: jornada_agent_to_agent_contestacao
├─ span: invoke_agent cliente_sintetico
│   ├─ span: chat (modelo, tokens, latência)
│   └─ span: execute_tool consultar_transacao
├─ span: invoke_agent agente_empresa (remoto)
│   ├─ span: execute_tool validar_autorizacao
│   └─ span: execute_tool registrar_contestacao
└─ span: verificar_estado_final      (esperado × obtido)
```

Regras práticas:

- **Conteúdo fora por padrão:** prompts/transcrições podem conter dados
  sensíveis; registrar metadados e referências (hash, ponteiro para evidência
  com retenção controlada). Captura de conteúdo é *opt-in*.
- **Amostragem inteligente:** guardar 100% das falhas e amostra dos sucessos.
- **Evidência anexável:** cada execução guarda áudio/transcrição/log com
  retenção definida e acesso restrito — é o que transforma alerta em
  diagnóstico e em prova para fornecedor/operadora.
- **Identidade da jornada:** todo sinal carrega as dimensões do modelo comum.
  *Trace* sem dimensão de jornada é só telemetria.
- **Identidade dupla no A2A:** cliente, agente que agiu, mandato/escopo e
  quem respondeu — requisito para atribuir resultado e responsabilidade.

## 6. Arquitetura mínima (conceitual)

```text
                 ┌─────────────────────────────┐
                 │  Definições de jornada       │  (versionadas: etapas,
                 │  (cenários como código/dado) │   asserções, SLI, dono)
                 └──────────────┬──────────────┘
                                │
   Agendador ──► Executor(es) ──┼─► Voz/URA (originação, DTMF, ASR)
                 (probe)        ├─► Chat/mensageria (número de teste)
                                └─► API (contrato, latência)
                                │
                 Resultado por etapa + evidências
                                │
                 ┌──────────────▼──────────────┐
                 │  Execuções e traces          │  (série temporal +
                 │                              │   evidência com retenção)
                 └──────────────┬──────────────┘
                                │
              SLI/SLO/error budget ──► alertas (burn rate) ──► operação
                                │
              Modelo comum (serviço×canal×jornada×janela)
                                │
                        Percepção do cliente ──► correlação CXIF
```

Princípios de desenho:

- **Cenário como dado versionado**, não script solto.
- **Executor registra fatos; avaliação aplica asserções** — permite reavaliar
  execuções antigas com regra nova.
- **Idempotência e isolamento:** conta de teste dedicada, jornadas de leitura
  primeiro, nenhum efeito em cliente real, *kill switch*.
- **Falha do probe é sinal próprio:** *heartbeat* do executor e SLI de
  execuções inválidas, para nunca confundir "monitor caiu" com "jornada
  caiu".

## 7. Limitações

- Ferramentas e práticas de mercado citadas descrevem capacidades declaradas;
  não houve teste prático nem verificação de preços.
- Parte da literatura de correlação técnica × percepção é de fornecedores ou
  guias genéricos; os métodos propostos são desenho recomendado, não resultado
  empírico.
- Convenções de telemetria para agentes estão em desenvolvimento; conferir
  nomes de atributos na versão adotada.
