# A voz no CXIF: canal de confiança e de exceção

> **Status:** proposta conceitual e desenho de validação — não é estudo
> empírico com dados de empresa nem apresenta resultados experimentais
> próprios. Dados de mercado citados são identificados quanto à natureza da
> fonte.

## A tese em uma frase

**Voz nas pontas humanas, dados estruturados no meio.**

A voz não volta a ser a mídia padrão única, nem merece ser tratada como
legado. Ela se consolida como:

1. **canal de confiança e de exceção** — dominante onde há emoção, urgência,
   complexidade ou baixa familiaridade digital;
2. **fonte de sinal emocional mensurável** — prosódia, pausas, interrupções e
   repetições informam esforço e frustração em tempo real;
3. **camada reaproveitável de transporte, identidade e escalação** — a
   infraestrutura existente (SIP/SBC, URA, gravação, biometria de voz, filas,
   discadores, chamadas dentro de mensageiros) já resolve problemas que
   continuam existindo nas bordas humanas do sistema.

Entre agentes, ao contrário, a voz é ineficiência: a interação
*Agent-to-Agent* demanda dados estruturados, tipados e auditáveis. Áudio é uma
forma cara e ambígua de transportar informação que já nasceu digital.

## Quatro perguntas

### 1. Qual é a importância da mídia voz no CXIF?

Quádrupla: canal de confiança e exceção (é onde a empresa prova, para um
humano em situação sensível, que merece confiança — ou a perde); fonte de
sinal emocional (complementa pesquisas amostrais com telemetria
comportamental da jornada); camada de identidade e escalação (biometria,
gravação auditável, filas com prioridade, transferência com contexto); e
superfície de teste sintético (clientes sintéticos que ligam, ouvem, falam,
interrompem e verificam o estado final).

Há duas pontas humanas numa jornada mediada por agentes: o cliente falando
com seu *Personal Agent* para delegar, aprovar ou corrigir; e o cliente
escalado para um humano da empresa, frequentemente por voz, precisando que o
contexto o acompanhe sem repetir tudo. Entre as pontas, agentes e sistemas
trocam dados estruturados.

### 2. Quanto a qualidade da voz faz diferença — e como medi-la?

Faz diferença decisiva, mas "qualidade de voz" precisa ser decomposta, sob
pena de virar opinião. Propomos uma dimensão transversal de qualidade de voz,
com indicadores em três famílias — temporais/conversacionais, de
inteligibilidade/compreensão e de percepção:

| Indicador | Definição operacional | Fonte primária | Armadilha principal |
|---|---|---|---|
| Latência de resposta (p50/p95) | Tempo entre o fim da fala do cliente e o início audível da resposta, **medido do lado do cliente** | Sintético de voz + logs de mídia | Medir no servidor subestima o que o cliente ouve; média esconde a cauda |
| Capacidade de interrupção (*barge-in*) | Interrupções do cliente detectadas e atendidas sem perda do novo pedido ÷ interrupções tentadas | Sintético com cenários de interrupção; auditoria | Detectar ruído como interrupção; ou nunca ser interrompido porque o cliente desistiu |
| Inteligibilidade / WER | Erros (substituição, deleção, inserção) ÷ palavras da transcrição de referência | Amostra transcrita e revisada; sintético com fala conhecida | WER baixo com erro na palavra crítica (valor, data, negação); reportar também erro em entidades críticas |
| Taxa de repetição ("não entendi") | Turnos em que o cliente repete/reformula ou o sistema pede repetição ÷ turnos | Logs conversacionais + auditoria | Reformulação pode ser mudança de intenção, não falha |
| Compreensão correta de intenção | Solicitações compreendidas na primeira tentativa ÷ amostra auditada | Auditoria amostral | Acurácia só nos casos que o sistema julgou compreender é circular |
| Naturalidade percebida | Avaliação humana da voz e da conversa (escala definida; MOS subjetivo quando aplicável) | Pesquisa de percepção; painel de escuta | Voz natural que decide errado empresta credibilidade ao erro; só reportar ao lado de resolução verificada e reversões |
| Qualidade de áudio estimada | MOS objetivo/estimado por modelo perceptivo ou de rede (ex.: POLQA/ITU-T P.863; modelo E/ITU-T G.107) | Sintético + telemetria de mídia | Modelo de planejamento não prevê opinião individual; áudio bom ≠ conversa boa |
| Sucesso sintético de voz ponta a ponta | Execuções sintéticas que completam a jornada de voz até o estado final esperado ÷ execuções | Sintético de voz | Jornada simplificada demais superestima a experiência real |
| Esforço e resultado percebidos | CES e CSAT do resultado após jornada de voz, com `n` e taxa de resposta | Pesquisa de percepção | Viés de quem responde; perguntar antes da confirmação mede esperança |
| Escalação bem-sucedida | Passagens para humano com contexto íntegro, sem repetição ÷ escalações | Logs + auditoria | Tratar escalação como fracasso e, assim, dificultá-la |

Duas regras de leitura:

- **Sintético e percepção medem coisas diferentes** e devem ser
  correlacionados, nunca substituídos. Um cliente sintético mede, a cada
  poucos minutos, se a jornada de voz está de pé e quanto demora a responder;
  só humanos dizem se confiaram e se o resultado satisfez.
- **Eficiência sempre em par com guardrail.** Latência menor obtida cortando o
  cliente e contenção maior obtida escondendo a opção de humano são melhorias
  aparentes que o desenho deve desmascarar.

A latência merece estatuto de indicador de primeira classe: a conversa humana
obedece a uma norma temporal estreita, com transições de turno em poucas
centenas de milissegundos (Stivers et al., 2009). Sistemas de voz artificiais
executam uma cadeia sequencial (reconhecimento → modelo → síntese) cuja
latência frequentemente ultrapassa um segundo. É essa pausa, mais que o
timbre sintético, que denuncia a máquina: o cliente interpreta o silêncio
como falha, repete o pedido, fala por cima ou abandona. Limiares e metas não
são propostos a priori: nascem de linha de base medida.

### 3. Os humanos preferirão voz a ponto de ela voltar a ser a mídia padrão?

Resposta proposta: **não na forma, sim na substância.** Nenhuma mídia única
domina todas as situações: texto vence onde importam registro, documento,
link, comparação assíncrona e discrição; voz vence onde importam emoção,
urgência, complexidade narrativa, acessibilidade e confiança. Pesquisas de
preferência de canal — em grande parte de fornecedores do setor, a ler com
cautela — convergem qualitativamente: o telefone permanece forte em casos
complexos e urgentes, e a maioria dos clientes exige caminho acessível para
um humano quando há IA no atendimento.

Não é retorno a um padrão único, e sim **especialização funcional das
mídias**: um futuro multimodal em que a voz é protagonista onde importa. Num
mundo em que demandas simples são resolvidas por agentes sem contato
perceptível, o que sobra para a voz humana é o que tem maior valor e maior
risco: a exceção, o conflito, a decisão que exige julgamento. A voz deixa de
ser o canal do volume e passa a ser o canal da confiança.

Consequência metrológica: indicadores de voz devem ser lidos com denominador
qualificado. Comparar CSAT de voz com CSAT de chat sem considerar que a voz
recebe os casos mais difíceis é erro de composição, não descoberta.

Multimodalidade, aqui, não é oferecer todos os canais: é a jornada mudar de
mídia sem perder estado — começa por mensagem, recebe uma ligação com
permissão, confirma por voz, recebe o protocolo por texto e avalia o
resultado com um toque. Cada transição é um ponto de medição e um ponto onde
esforço é criado ou eliminado.

### 4. Como reaproveitar a infraestrutura de voz existente?

Tese de arquitetura: **a infraestrutura de voz não é descartada pelo
atendimento *Agent-to-Agent*; ela é reposicionada.**

| Componente existente | Papel tradicional | Papel reaproveitado no CXIF |
|---|---|---|
| SIP / SBC / troncos | Sinalização e borda de telefonia IP | Ponte entre canais de voz e a plataforma de agentes; admissão, segurança e qualidade de mídia |
| URA | Menu e autoatendimento | Jornada de exceção e contingência; superfície de teste sintético; destino de escalação com contexto |
| Gravação e transcrição | Conformidade e qualidade amostral | Evidência auditável; calibração entre sinal sintético e percepção |
| Biometria de voz | Autenticação do cliente | Um fator de identidade nas pontas humanas, com cautelas de dado sensível |
| Filas e roteamento | Distribuição de chamadas | Priorização de exceções por risco, emoção e valor; garantia de caminho para humano |
| Discador / chamadas ativas | Campanhas e retorno | Retorno consentido e contextual (ex.: confirmar resultado), nunca disparo indiscriminado |
| Relatórios de qualidade (MOS, perda, *jitter*) | Diagnóstico de rede | Telemetria de mídia correlacionável à percepção por jornada e janela |

**Exemplo — chamadas de voz dentro de mensageiros** (ex.: WhatsApp Business
Calling API): mídia de voz nova entrando pela porta da infraestrutura antiga —
mesmo número das mensagens, mesma conversa escrita, mesma central, e
potencialmente o mesmo agente que responde por texto passando a ouvir e
falar. A jornada pode começar estruturada, escalar para voz quando emoção ou
complexidade pedem e terminar estruturada (protocolo, confirmação, pesquisa),
sem trocar de identidade nem de contexto. Detalhes técnicos e de cobrança
desse tipo de API mudam e devem ser confirmados na documentação oficial
vigente antes de qualquer desenho. Ponto de desenho permanente: **voz ativa
exige consentimento explícito e revogável**, não apenas capacidade técnica de
discar.

**Clientes sintéticos de voz — a infraestrutura ao contrário:** em vez de só
atender clientes, gerar clientes sintéticos que ligam, ouvem prompts, falam
ou teclas opções, interrompem, silenciam, usam sotaques e ruídos controlados
e verificam asserções por etapa. Desenho em
[`testes-sinteticos.md`](testes-sinteticos.md). Repetição importa: sucesso
médio esconde inconsistência, e métricas de confiabilidade em tentativas
repetidas (como o *pass^k* do τ-bench) revelam fragilidades que uma execução
bem-sucedida oculta.

**O que não reaproveitar:** menus profundos que escondem o caminho para
humano, discagem ativa sem consentimento, gravação sem finalidade declarada e
biometria como único fator. A pergunta para cada componente não é "ele ainda
funciona?", mas "ele aumenta resolução verificada, reduz esforço ou protege
confiança — medidos como acima?".

## Validação proposta (começar pequeno)

Prova de conceito enxuta numa única jornada de voz — alto volume ou alta
criticidade, caminho curto, inicialmente de leitura ou baixo efeito colateral,
com conta/identificadores de teste dedicados e sem dados pessoais reais nas
execuções sintéticas. Três fontes sobre a mesma jornada e janelas: execuções
sintéticas repetidas, telemetria real agregada e pesquisa de percepção
pós-jornada (com `n` e taxa de resposta). Duração da ordem de seis semanas
como proposta a calibrar. Hipóteses declaradas antes da coleta, para o teste
poder refutar a proposta:

- **H1 (latência e esforço):** maior latência p95 associa-se a mais repetição
  e pior CES, controlados motivo e complexidade.
- **H2 (interrupção e confiança):** maior sucesso de *barge-in* associa-se a
  menos abandono e mais confiança declarada, sem piora de resolução.
- **H3 (sintético como preditor):** degradações detectadas pelo cliente
  sintético antecedem ou acompanham degradações de percepção e recontato.
- **H4 (voz como exceção):** casos que escalam para voz humana têm maior
  complexidade e carga emocional, e sua satisfação depende mais de escalação
  com contexto do que de tempo de espera isolado.
- **H5 (naturalidade não basta):** naturalidade percebida, isolada, não
  prediz resolução verificada nem ausência de reversão.

Critério de sucesso da PoC não é meta de satisfação: é demonstrar que a
medição funciona — denominadores reconciliáveis, cobertura sintética
declarada, correlação estimável com incerteza e ao menos uma decisão
operacional tomada a partir do conjunto. Uma PoC que mede bem e refuta
H1–H5 é sucesso científico e fracasso apenas da hipótese.

## Riscos e cuidados

- **Voz é dado pessoal** e, para biometria ou inferência de características
  sensíveis, pode atrair o regime reforçado da LGPD para dados sensíveis; a
  lei também assegura revisão de decisões unicamente automatizadas (art. 20).
  Finalidade declarada e minimização são requisitos de desenho.
- **Inferência emocional** a partir da voz é probabilística e culturalmente
  modulada: medir como sinal, com método e incerteza — não ignorar, não
  fetichizar.
- **Quem a voz exclui:** sotaques, deficiências de fala, idade e ruído podem
  degradar reconhecimento e, com ele, acesso ao serviço. Indicadores de
  inteligibilidade/compreensão devem ser reportados também por recortes de
  acessibilidade e origem, quando cabível e lícito.
- **Voz sintética natural projeta expectativa** de compreensão e
  responsabilidade. Transparência sobre falar com um agente, caminho fácil
  para humano e capacidade de desfazer operações são componentes da
  experiência — e devem ser medidos.


## Referências

- Biilmann, M. *Introducing AX: why Agent Experience matters.* Netlify, 2025.
  <https://www.netlify.com/agent-experience/>
- Brasil. Lei nº 13.709/2018 (LGPD).
- Dixon, M.; Freeman, K.; Toman, N. *Stop trying to delight your customers.*
  Harvard Business Review, 2010.
- Gartner. Previsão de IA agêntica em atendimento, 05/03/2025. **[Previsão]**
- ITU-T P.800 (1996), P.800.1 (2016), P.863 (2011) e G.107 — qualidade de voz
  e MOS.
- Reichheld, F. F. *The one number you need to grow.* Harvard Business
  Review, 2003.
- Rosenberg, J. et al. SIP: RFC 3261, IETF, 2002.
- Scherer, K. R.; Bänziger, T. *Emotional expression in prosody.* Speech
  Prosody, 2004.
- Stivers, T. et al. *Universals and cultural variation in turn-taking in
  conversation.* PNAS, 2009.
- Yao, S. et al. *τ-bench.* arXiv:2406.12045, 2024.
