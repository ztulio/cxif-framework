# Como contribuir com o CXIF

Obrigado pelo interesse. O CXIF é uma **proposta conceitual em formação**
(versão 0.1): um framework de medição do atendimento na era dos *Personal
Agents*. Nesta fase, **crítica fundamentada e contraexemplos valem mais que
concordância** — e valem mais que código.

Antes de participar, leia o [Código de Conduta](CODE_OF_CONDUCT.md).

## Onde cada conversa acontece

| Você quer… | Vá para… |
|---|---|
| Discutir um conceito, dimensão ou hipótese | GitHub Discussions (categorias em [`discussions/README.md`](discussions/README.md)) |
| Propor um KPI novo ou mudar um existente | Issue com o template **Proposta de KPI** |
| Apontar erro, ambiguidade ou fonte fraca num documento | Issue de discussão ou *pull request* pequeno |
| Relatar um teste do framework numa jornada real | Discussion na categoria de relatos (sem dados pessoais ou internos) |
| Sugerir texto novo (exemplo, glossário, tradução) | *Pull request* — ou Discussion antes, se for grande |

## Regras de ouro do projeto

Estas regras são o coração do framework; contribuições que as violam serão
pedidas para reformular:

1. **Resultado antes de automação.** Nenhuma proposta pode tratar contenção,
   *deflection* ou taxa de automação como sinônimo de qualidade.
2. **Todo número carrega denominador, janela e fonte de verificação.** KPI
   sem fórmula completa não entra no catálogo.
3. **Sintético ≠ percepção.** Não proponha substituir pesquisa com humanos
   por sonda sintética (nem o contrário) sem enfrentar essa distinção.
4. **Eficiência sempre em par com guardrail.** Se a sua métrica pode melhorar
   enquanto a experiência piora, diga qual guardrail denuncia isso.
5. **Sem dados inventados.** Exemplos usam números fictícios marcados como
   fictícios. Dados de mercado precisam de fonte e natureza declarada
   (evidência, dado de fornecedor, previsão, especulação).
6. **Sem dados pessoais ou internos.** Não inclua dados de clientes,
   gravações, transcrições reais, nomes de empresas/clientes ou informações
   internas da sua organização em issues, discussions ou PRs.

## Propondo ou alterando um KPI

Use o template [`.github/ISSUE_TEMPLATE/proposta-kpi.md`](.github/ISSUE_TEMPLATE/proposta-kpi.md).
Uma proposta completa traz:

- nome e dimensão do KPI;
- definição em uma frase e **fórmula com numerador e denominador explícitos**;
- janela de observação e frequência de reporte;
- fonte de dados e **fonte de verificação** (como sabemos que é verdade?);
- interpretação: o que sobe/desce significa — e as armadilhas conhecidas;
- **guardrail** que acompanha o KPI;
- maturidade: mensurável hoje, exige instrumentação ou depende de
  *agent-to-agent* real;
- se substitui ou altera um KPI existente: o que muda na série histórica.

Definições são versionadas: mudança de fórmula ou denominador cria versão
nova e vale daqui para frente — nunca reescreve o passado silenciosamente.

## Alterando documentos

- Prefira PRs pequenos e focados; mudanças grandes de conceito começam como
  Discussion.
- Mantenha o tom: direto, preciso, sem marketing. Marque incerteza onde ela
  existir ("proposta a calibrar", "hipótese", "fonte secundária").
- Cite fontes para definições consagradas e afirmações de mercado. Prefira
  fonte primária; quando usar secundária, declare.
- Português brasileiro é o idioma principal do projeto. Termos técnicos em
  inglês consagrados (KPI, AX, SLO) são bem-vindos, explicados na primeira
  ocorrência quando não forem óbvios.
- Não adicione arquivo `LICENSE` nem altere a nota de licença sem decisão do
  mantenedor — a licença está pendente (veja `LICENCA-NOTA.md`).

## Código (futuro)

Ainda não há código neste repositório. Quando houver (cenários sintéticos,
calculadoras, esquemas), as regras serão: exemplos executáveis e testados,
sem dependências desnecessárias, sem dados reais embutidos e com a licença de
código definida em `LICENCA-NOTA.md` após decisão do mantenedor.

## Revisão e decisão

O mantenedor revisa contribuições e decide sobre o catálogo e as definições,
buscando consenso na discussão. Discordância técnica bem argumentada é
bem-vinda e pode ficar registrada na própria issue/discussion, mesmo quando a
decisão for outra.

## Licença das contribuições

A licença do projeto ainda está **pendente de decisão** (veja
`LICENCA-NOTA.md`). Ao contribuir, você concorda que sua contribuição poderá
ser distribuída sob a licença que o mantenedor adotar para o projeto.
