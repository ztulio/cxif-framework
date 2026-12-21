# Testes sintéticos de jornadas e o cliente sintético

> **Status:** proposta conceitual e caminho incremental para discussão.
> Capacidades de ferramentas citadas são declaradas pelos fornecedores, sem
> validação independente e sem preços. Nenhum teste aqui descrito foi
> executado por este projeto.

## 1. O que é monitoramento sintético de jornada

Monitoramento sintético executa, de forma programada e controlada, uma
interação que imita a do cliente — ligar para o número, ouvir o menu, teclar
uma opção, mandar uma mensagem, chamar uma API — e verifica asserções sobre o
resultado. Ele detecta a quebra **antes** de o cliente real encontrá-la
(inclusive de madrugada) e detecta quebras que a telemetria interna não vê:
roteamento errado, prompt trocado, DTMF não reconhecido, menu que leva a um
beco sem saída.

Distinção clássica: **teste** valida antes de uma mudança ir ao ar
(regressão, carga); **monitoramento** roda continuamente depois, em produção,
e alerta em tempo real. Plataformas especializadas organizam o trabalho
nessas camadas; a lição para quem começa é de **modelo conceitual**, não de
escopo inicial — ninguém precisa virar uma plataforma completa de garantia de
experiência para começar.

A unidade de medição é a **jornada**, não o canal (ver
[`observabilidade.md`](observabilidade.md)). E o sinal sintético é
complementar à percepção, nunca substituto: sintético diz *se funciona e onde
quebra*; percepção diz *como o cliente viveu*.

## 2. Por canal

### Voz / URA

Canal mais maduro em testes sintéticos e bom candidato a primeira jornada. O
que se mede:

- **Conectividade e roteamento:** a chamada completa? Cai na URA/grupo certo?
  Tempo pós-discagem até o atendimento.
- **Prompts e navegação:** áudio esperado tocado (transcrição/ASR ou
  "impressão digital" acústica), DTMF reconhecido, destino esperado alcançado,
  transferências completam.
- **Qualidade de voz:** clareza do áudio, latência, *jitter*, perda de
  pacotes, apresentação do número chamador. Ver [`voz.md`](voz.md).
- **Origem realista:** roteamento e qualidade variam por operadora e rota;
  para começar, uma única origem bem escolhida já entrega valor.

Desenho genérico de jornada sintética de URA:

```text
1. Originar chamada (número de teste ou real, com acordo prévio)
2. Medir tempo até atender; validar saudação inicial
3. Enviar DTMF da opção-alvo (jornada de leitura, sem efeito colateral)
4. Validar prompt/resposta esperada (texto-chave ou fingerprint de áudio)
5. Medir tempo total e por etapa
6. Encerrar de forma limpa; registrar evidências e resultado por etapa
```

Critérios da primeira jornada: alto volume ou alta criticidade, caminho curto
e estável, **sem efeito colateral** (consulta, não transação), sem dados
pessoais reais (conta de teste dedicada) e um dono operacional que olhe os
alertas.

### Chat e mensageria

- **Chat (web/app):** jornada sintética via API do canal ou navegador
  automatizado — abrir sessão, enviar intenção conhecida, validar
  resposta/roteamento, medir tempo até primeira resposta e até resolução.
- **Mensageria (ex.: WhatsApp):** respeitar as regras da plataforma — número
  de teste ou número dedicado a testes, janela de atendimento, templates
  aprovados fora da janela, custo por mensagem. O sintético aqui é "cliente
  de teste manda mensagem → bot/agente responde → valida conteúdo e tempo",
  **nunca disparo para clientes reais**.

### APIs

O degrau mais barato e determinístico: testes em cadeia (autenticar →
consultar → validar contrato e latência), de dentro e de fora da rede. É
também a base do futuro *agent-to-agent*: quando o "cliente" for um
*Personal Agent*, sua jornada será, em grande parte, chamadas de API e
ferramentas — e o monitoramento já estará medindo exatamente isso. O
diferencial não está em reinventar o probe de API, e sim em amarrar o probe à
jornada de atendimento e ao modelo comum com a percepção.

### Três níveis de asserção

| Nível | Como valida | Custo/risco | Quando usar |
|---|---|---|---|
| 1. Determinístico | Status, tempo, DTMF reconhecido, texto-chave, contrato de API | Baixo; falso positivo raro | Sempre; é a base dos SLOs |
| 2. Semântico assistido | ASR + regras flexíveis, fingerprint de áudio, similaridade | Médio; sensível a mudança de prompt | Prompts que mudam com frequência |
| 3. Julgamento por LLM | LLM como juiz, com rubrica, sobre transcrição/trajetória | Mais alto; viés e variância do juiz | Qualidade conversacional, política, tom — nunca único sinal de disponibilidade |

Regra prática: **disponibilidade e SLO se medem no nível 1**; níveis 2 e 3 são
sinais de qualidade, com amostragem e calibração.

## 3. O cliente sintético *agent-to-agent*

Em vez de roteiro fixo de teclas/mensagens, um agente com LLM interpreta o
papel do cliente (ou do *Personal Agent* do cliente): tem objetivo, persona e
restrições, conversa em múltiplos turnos com o agente da empresa, usa
ferramentas quando aplicável, e o resultado é avaliado. É a evolução natural
do sintético quando o outro lado também é um agente — e um **ensaio do futuro
agent-to-agent**: mede-se a AX que um *Personal Agent* real experimentaria
(ver [`ax.md`](ax.md)).

Muda o objeto do teste: além de disponibilidade, testa-se **resultado** (o
estado final ficou correto?), **política** (o agente seguiu as regras?) e
**confiabilidade** (funciona toda vez, não só uma vez?). Referência
metodológica: o τ-bench, em que um usuário simulado conversa com o agente, a
nota compara o estado final do banco de dados com o esperado e a métrica
*pass^k* mede sucesso consistente em *k* tentativas — consistência é o
gargalo real, não capacidade numa tentativa.

Desenho mínimo:

```text
Cenário (versionado, como código/dado):
  objetivo, persona, dados de teste, política esperada, estado final esperado,
  efeitos permitidos/proibidos, limite de turnos/tempo/custo

Execução:
  cliente sintético (LLM + ferramentas limitadas)  <->  agente/canal da empresa
  tudo registrado como trace: turnos, chamadas de ferramenta, latências, custo

Avaliação (em camadas):
  1. Determinística: estado final == esperado? ações proibidas? prazos?
  2. Rubrica (juiz LLM calibrado): seguiu a política? comunicou o obrigatório?
  3. Humana (amostra): calibra o juiz e audita casos limítrofes

Métricas: taxa de sucesso (pass^1), confiabilidade (pass^k), turnos até
          resolver, intervenções humanas simuladas, custo por jornada
```

Cuidados com o juiz LLM: vieses conhecidos (posição, verbosidade,
autopreferência) e variância. Boas práticas: rubrica atômica e binária por
critério, juiz de família diferente da do agente avaliado e calibração contra
rótulos humanos numa amostra. Decisão final, quando existir, em métrica
determinística de estado final.

Começar pequeno aqui significa: **um cenário, em ambiente de homologação ou
conta de teste isolada, sob demanda/CI — não em produção contra clientes nem
com efeitos reais.**

## 4. Caminho incremental

Cada fase segue o ciclo do projeto: começar pequeno → testar na prática →
melhorar. Nenhuma fase exige a seguinte para entregar valor.

| Fase | O que entra | Saída mensurável |
|---|---|---|
| **0 — Modelo e linha de base** | Modelo comum de dimensões, dicionário de SLIs, uma jornada de leitura escolhida, dono de alerta combinado. | Documento de 1–2 páginas da jornada + SLI definido. |
| **1 — Uma jornada sintética ponta a ponta** | Executor que origina, navega, valida e guarda evidências; agendamento modesto; alerta só em falha repetida. | 2–4 semanas de linha de base; um incidente real ou simulado detectado com evidência. |
| **2 — SLO, error budget, burn rate** | SLO a partir da linha de base, janela de 28 dias, alertas em múltiplas janelas, relatório semanal curto. | Uma decisão real tomada com base no orçamento. |
| **3 — Segunda jornada/canal** | Mesmo padrão em chat ou API; traces com dimensões comuns. | Provar que o modelo generaliza sem virar coleção de scripts. |
| **4 — Correlação com percepção** | SLI sintético × CSAT/CES por jornada × janela, com `n` e incerteza; leituras de incidente. | Um caso documentado em que a correlação mudou uma priorização. |
| **5 — Cliente sintético A2A controlado** | Um cenário com estado final esperado, avaliação em camadas, *pass^1/pass^k*. | Suíte de regressão a cada mudança relevante do agente. |
| **6 — AX como produto (visão)** | Cenários representando *Personal Agents* reais; SLIs de AX por jornada. | Só aqui discutir monitoramento A2A contínuo em produção, com guardrails maduros. |


## 5. Riscos e mitigações

| Risco | Como aparece | Mitigação |
|---|---|---|
| Custo de chamadas/mensagens/tokens | Frequência × jornadas × origens multiplica custo | Uma jornada e frequência modesta; custo por execução visível; teto com alerta; preferir API/chat onde é mais barato |
| Detecção de robô / bloqueio anti-spam | Origem repetitiva filtrada por operadora/plataforma; regras contra chamadas abusivas em larga escala | Volume baixo e regular, chamadas completas, números identificados, acordo prévio; nunca simular cliente real sem autorização |
| Falsos positivos | ASR erra, prompt mudou legitimamente, rede oscila | Asserções determinísticas; confirmação por reexecução; versionar cenário com a mudança; publicar taxa de falso positivo |
| Falsos negativos (verde enganoso) | Sintético passa, cliente real falha (sotaque, aparelho, fila, política) | Declarar o escopo do sintético; complementar com telemetria real e percepção; variar persona/condições |
| Privacidade (LGPD) | Gravações/transcrições com dados pessoais; dados reais em teste | Dados e contas sintéticos; retenção curta e acesso restrito; conteúdo fora dos traces por padrão |
| Efeito colateral em produção | Sintético cria protocolo, ocupa fila, altera estado | Jornadas de leitura primeiro; tráfego de teste identificado; janela/frequência combinadas; *kill switch* |
| Viés do juiz LLM | Juiz aprova o que "soa bem", concorda consigo mesmo | Rubrica atômica, juiz de outra família, calibração humana, decisão em métrica determinística |
| Dependência de fornecedor | Probe/originação presos a um vendor | Modelo de jornada e dados próprios; executor substituível; evidências em formato aberto |
| Fadiga de alerta | Alerta demais → ninguém olha | Alertar por *burn rate*/evento significativo; revisar precisão/recall periodicamente |

Observação regulatória: limiares contra chamadas abusivas tratam de uso em
larga escala; um monitoramento bem desenhado — poucas chamadas, completas,
identificadas e autorizadas — está longe desse perfil. Ainda assim, validar o
desenho com as áreas jurídica/telecom antes de escalar. Isto é orientação de
pesquisa, não parecer jurídico.

## 6. Limitações

- Ferramentas citadas descrevem capacidades declaradas; nenhum teste prático
  foi feito e preços foram omitidos de propósito.
- Métodos de correlação são desenho recomendado, não resultado empírico.
- Convenções de telemetria para agentes mudam com frequência; conferir a
  versão adotada.
- O cenário regulatório de chamadas evolui; validar antes de escalar.
