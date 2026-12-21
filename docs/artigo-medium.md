# Como criei um agente de auditoria de UX com Claude Code e Playwright MCP

*Um agente de IA identificou 23 problemas de UX no meu produto. Corrigi seis no dia seguinte. Na segunda rodada, ele encontrou uma regressão que eu mesmo tinha introduzido.*

O **ClinicaCopy** é um projeto pessoal: uma plataforma que gera e publica posts no Instagram para clínicas odontológicas. O dentista cria uma campanha, a IA prepara os posts e ele escolhe se quer aprovar cada um ou deixar a publicação automática.

Chegou um momento em que eu precisava olhar para a experiência de quem usava o produto. Como desenvolvedor, eu conseguia investigar problemas técnicos, mas não havia designer nem product owner no projeto. E faltava tempo para percorrer cada tela e mapear as jornadas manualmente.

Foi daí que veio a pergunta:

> E se um agente com instruções de UX e produto pudesse explorar minha aplicação e organizar os pontos de atenção para eu revisar?

Essa pergunta deu origem ao **UX Audit Agent**. Ele não substitui um designer ou um product owner: automatiza a parte mecânica do trabalho, que é percorrer telas, capturar evidências e organizar achados. Priorizar, validar e decidir continua com as pessoas. No meu caso, ele me deu um ponto de partida que eu não teria. Em uma equipe, o mesmo relatório serviria de material para quem decide.

## As peças

![Fluxo do UX Audit Agent: contexto e escopo entram no Claude Code, que usa uma skill de auditoria e interage com a aplicação pelo Playwright MCP. A exploração produz evidências e jornadas, que sustentam um relatório para revisão humana.](assets/fluxo-ux-audit-agent.png)

*Do contexto da aplicação à revisão humana.*

São três peças:

- **Claude Code** é o harness: o ambiente que conecta o modelo às instruções e às ferramentas, organiza a sessão e aplica as permissões.
- **Uma skill**, o arquivo `.claude/skills/ux-audit/SKILL.md`, define o método da auditoria.
- **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** dá ao agente as ferramentas do navegador: navegar, clicar, preencher, ler a árvore de acessibilidade da página e capturar screenshots.

O navegador executa; o modelo decide o próximo passo, interpreta o que vê e escreve o relatório. A ferramenta de navegador não decide sozinha o que é um problema de UX.

Não há servidor, pacote nem runtime próprio no repositório. A vantagem é aproveitar o que o harness já oferece (execução de ferramentas, permissões, gerenciamento de contexto) e concentrar o esforço no método. O custo é a dependência: o comportamento varia conforme o modelo, a versão do harness e as ferramentas disponíveis.

Por que não um script Playwright tradicional? Porque eles respondem a perguntas diferentes. Um teste automatizado verifica o que eu já sei que precisa funcionar, de forma repetível e barata. O agente explora e julga, o que permite encontrar problemas que eu não teria previsto em uma asserção, ao preço de ser menos previsível e de ter custo de inferência. Os dois se complementam.

## A skill por dentro

O núcleo do projeto tem cerca de 90 linhas de Markdown. Este é o método (versão do commit `005d36f`):

```markdown
# Workflow

1. Acesse a URL informada.
2. Identifique o propósito da aplicação.
3. Mapeie páginas e funcionalidades.
4. Simule jornadas de um usuário iniciante.
5. Avalie desktop e mobile.
6. Capture screenshots dos problemas.
7. Analise as 10 heurísticas de Nielsen.
8. Avalie consistência visual.
9. Identifique problemas de acessibilidade.
10. Gere um relatório consolidado.
```

E estas são as restrições:

```markdown
# Constraints

- Não invente problemas.
- Diferencie fatos de hipóteses.
- Não execute operações destrutivas.
- Não realize pagamentos ou publicações.
- Informe funcionalidades não testadas.
- Não altere o código da aplicação.
```

E este é o formato que cada achado precisa seguir, com o que o relatório deve declarar sobre a própria execução:

```markdown
# Report

Para cada problema, informe:

- ID
- Página e URL
- Descrição
- Evidência visual
- Passos para reprodução
- Heurística violada
- Impacto no usuário
- Severidade
- Recomendação de melhoria

No relatório consolidado, registre o escopo, os viewports utilizados,
as jornadas concluídas, as limitações e as funcionalidades não testadas.
Se uma captura falhar, declare a ausência da evidência; não invente arquivos.
```

Três dessas regras pesam mais do que o tamanho sugere:

- **"Diferencie fatos de hipóteses"** separa o que o agente viu do que ele imagina que o usuário vai sentir. "Não há mensagem quando a busca não encontra nada" é um fato. "O usuário vai achar que o sistema travou" é uma hipótese, que precisa de validação.
- **"Informe funcionalidades não testadas"** impede que uma tela que o agente não conseguiu abrir apareça como "sem problemas".
- **Passos para reprodução e evidência** transformam uma opinião em algo que eu consigo conferir em dois minutos.

A severidade segue a [escala de Jakob Nielsen](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/), de 0 (não é um problema) a 4 (crítico), adaptada para o português, e a análise usa as [dez heurísticas de usabilidade](https://www.nngroup.com/articles/ten-usability-heuristics/). A nota do modelo é um ponto de partida para a minha revisão, não uma medida objetiva.

Isso é só um prompt? Em certo sentido, sim. Mas o trabalho está em decidir o que o agente deve explorar, que evidências coletar, como separar fato de hipótese e como estruturar uma saída que uma pessoa consiga revisar. E instruções em linguagem natural não garantem execução determinística, então o resultado precisa de revisão.

## Como rodar, passo a passo

> **Antes de executar:** use um ambiente isolado, com dados fictícios e uma conta de teste com permissões mínimas. O agente clica, preenche e navega, e um clique aparentemente inofensivo pode gravar dados no servidor. Uma instrução de "somente leitura" orienta o agente, mas não impede isso. Mais adiante conto o que aconteceu comigo.

**1. Pré-requisitos.** Node.js 20 ou superior, o Claude Code instalado e autenticado, e uma aplicação que você tenha autorização para avaliar. De preferência, um ambiente de desenvolvimento ou homologação com uma conta de teste.

**2. Baixe o projeto.**

```sh
git clone https://github.com/ERITONS/ux-audit-agent.git
cd ux-audit-agent
```

A skill já vem no lugar certo: `.claude/skills/ux-audit/SKILL.md`. O Claude Code a encontra quando é aberto na raiz do projeto.

**3. Registre o navegador.**

```sh
claude mcp add playwright -- npx -y @playwright/mcp@latest --isolated
claude mcp list
```

O modo `--isolated` usa uma sessão de navegador temporária, sem os logins do seu navegador pessoal. Ele isola o navegador, não a aplicação: tudo o que o agente fizer na aplicação acontece de verdade. As duas execuções deste artigo usaram a versão 0.0.88 do `@playwright/mcp`; para reproduzir um resultado, fixe a versão no lugar de `@latest`.

**4. Abra o Claude Code e chame a skill.**

```sh
claude
```

Dentro dele, chame a skill com `/ux-audit` ou peça em texto que ela seja usada, como eu fiz. Este foi o pedido da primeira auditoria do ClinicaCopy (com a ortografia corrigida):

```text
Utilize a skill ux-audit para realizar uma auditoria completa de
https://clinicacopy.com.br.

Simule um dentista que não conhece a plataforma e deseja automatizar
suas publicações nas redes sociais. Avalie o módulo de configuração de
campanha: como criar uma campanha, como deixar a campanha no modo
automático e como usar a campanha no modo com aprovação manual.

Avalie a clareza da proposta de valor, navegação, confiança,
responsividade e facilidade de utilização.

Capture evidências visuais e gere um relatório HTML e Markdown com
recomendações priorizadas.

Não altere o código nem realize publicações reais.
```

Hoje vejo três coisas faltando nesse pedido: o ambiente, a conta a usar e a lista do que o agente **pode** fazer. A falta delas teve consequências, que conto adiante. Hoje eu acrescentaria algo como: "Ambiente: homologação, com conta de teste. Escopo: somente navegar e ler; não clique em nada que avance, salve ou confirme."

**5. Faça o login.** Para áreas autenticadas, há duas opções: entrar você mesmo na janela do navegador que o agente abre e avisar que ele pode continuar, ou pedir explicitamente que ele use uma conta de teste guardada em um `.env` local. MFA e CAPTCHA são sempre manuais.

**6. Acompanhe a execução.** Uma janela do Chromium abre e o agente navega sozinho. No terminal, ele narra o que está fazendo e o que encontra. Duas mensagens reais da primeira auditoria:

> Achado crítico: "Você tem 78 posts para revisar" logo acima de "Nenhuma revisão pendente nesta página" no filtro "Para revisar". Vou ver se "Carregar mais" revela os posts.

> Cliquei em "Continuar" e isso criou só um rascunho de proposta no servidor, sem ativar nada; vou registrar isso no relatório e não seguirei para a ativação.

O agente avalia a aplicação em dois tamanhos de janela, 1440×900 e 390×844. É um redimensionamento do viewport, não um teste em celular real. Acompanhando a janela, você percebe na hora se ele sai do escopo.

**7. Revise os resultados.** No fim, o relatório fica em `reports/` (Markdown e, se você pedir, HTML) e as capturas em `screenshots/`. As duas pastas estão no `.gitignore`.

![Topo do relatório HTML gerado pelo agente: título "Auditoria de UX — Clinicacopy", URL, persona, ambiente e conta; legenda de fato e hipótese; resumo executivo com 2 críticos, 8 graves, 10 menores e 3 cosméticos; os cinco principais problemas e os pontos positivos.](assets/relatorio-html-topo.png)

*O relatório HTML da primeira auditoria: escopo, resumo por severidade, os principais problemas e também os pontos positivos.*

## O que o agente encontrou

A primeira execução levou 9 min 47 s, gerou 22 capturas e um relatório com 23 problemas: 2 críticos, 8 graves, 10 menores e 3 cosméticos. Este é o achado mais grave, como saiu no relatório (resumido):

```markdown
### UX-01 — Dois controles de automação contraditórios · Severidade 4
- Página: Detalhe da campanha
- Descrição (fato): o card do topo tem o switch "Publicação automática"
  (desligado, "Cada post espera a sua aprovação antes de sair"). Logo
  abaixo, o seletor "Publicação" oferece "Manual", "No horário, após
  minha aprovação" e "Automática, sem revisão humana". Ao selecionar
  "Automática", o switch continua desligado e o texto continua dizendo
  que cada post espera aprovação.
- Reprodução: abrir uma campanha → em "Publicação", escolher
  "Automática, sem revisão humana" → observar o switch e a legenda.
- Heurística: H4 Consistência e padrões; H1 Visibilidade do status.
- Impacto: o dentista não sabe se o conteúdo vai ao ar sem revisão.
- Recomendação: um único controle de "Modo de publicação", com um selo
  do modo atual no cabeçalho da campanha.
```

É o tipo de problema que quem construiu a tela tem dificuldade de enxergar: quem conhece a lógica interna dos dois controles se acostuma com a inconsistência, que pode confundir quem chega pela primeira vez.

Repare na linha "Impacto": ela afirma o que o dentista sente, o que é uma hipótese, e não um fato observado. Mesmo com a regra "diferencie fatos de hipóteses" na skill, o agente escorregou aqui.

O outro crítico era a fila de aprovação: a página dizia "Voce tem 78 posts para revisar" e, logo abaixo, "Nenhuma revisao pendente nesta pagina". Os posts só apareciam depois de clicar em "Carregar mais". (A falta de acentos é da própria interface, e virou outro achado do relatório.)

Revisei os 23 achados e concordei com todos. Vinte eram fatos observados; três o próprio agente marcou como hipóteses, e duas delas ainda dependem de uma decisão de produto. No dia seguinte, trabalhei a partir do relatório: corrigi 6 problemas, incluindo os dois críticos, e outros 7 receberam correções parciais.

### A segunda rodada

Depois das correções, pedi uma nova execução. Escolhi o modo somente leitura, e o agente comparou o estado da aplicação com o relatório anterior. Ela levou 5 min 10 s e chegou aos mesmos números: 6 problemas corrigidos, 7 parcialmente corrigidos e 6 que persistiam. Quatro itens ficaram sem verificação porque exigiriam alterar a conta.

E encontrou 3 problemas novos, um deles criado pela minha própria correção. Com isso, o agente também serve para pegar os efeitos colaterais de uma mudança, e pode entrar no ciclo de desenvolvimento como uma etapa recorrente.

![Antes e depois do UX-01: em cima, o switch de publicação automática desligado enquanto o seletor marca "Automática, sem revisão humana"; embaixo, um controle único "Como esta campanha publica", com o selo "Manual" e nenhuma das duas opções marcada.](assets/ux01-antes-depois.png)

*Os dois controles contraditórios viraram um só. A correção, porém, deixou as campanhas antigas no modo "Manual", que não é nenhuma das duas novas opções, e por isso nada aparece marcado. A reauditoria apontou isso como regressão (N-02).*

![Antes e depois da fila de revisão: em cima, "Voce tem 78 posts para revisar" acima de "Nenhuma revisao pendente nesta pagina"; embaixo, abas com contagem, como "Para revisar 77".](assets/ux02-antes-depois.png)

*A fila parecia vazia com 78 posts pendentes; agora as abas mostram a contagem e os posts aparecem direto. (A contagem caiu de 78 para 77 entre as rodadas.) A mesma tela revelou uma contradição nova: a aba "Agendados" mostra 0, e o painel inicial mostra 10.*

![Painel inicial em 20/12: o bloco "O que precisa de você" diz "797 posts precisam de atenção", enquanto o card "Precisa de atenção" mais abaixo mostra 1 e o card "Agendados" mostra 10.](assets/n01-contagens-contraditorias.png)

*O painel inicial depois das correções: "797 posts precisam de atenção" no topo e "Precisa de atenção: 1" no card de baixo. A reauditoria registrou essa contradição como um problema novo (N-01).*

Em números:

- **Tempo de execução:** 9 min 47 s na auditoria e 5 min 10 s na reauditoria.
- **Capturas:** 22 na auditoria e 13 na reauditoria.
- **Achados:** 23 na auditoria e 3 novos na reauditoria. Concordei com todos.
- **Custo estimado:** US$ 3,85 na reauditoria. O custo da primeira auditoria não foi medido.

O custo é a estimativa equivalente à API que o `/cost` do Claude Code mostrou, com o modelo `claude-opus-5-5`. Como uso assinatura, é uma referência de consumo, não um valor cobrado. A reauditoria rodou na mesma conversa da primeira, então o valor inclui reprocessar o histórico anterior. Foram cerca de 6 milhões de tokens lidos do cache e 28 mil de saída, somados ao longo de 26 chamadas ao modelo. Não é uma janela de contexto de 6 milhões: cada chamada reenvia o contexto acumulado, incluindo o conteúdo das páginas, e o cache é o que mantém o custo baixo. Ainda não comparei com uma reauditoria em sessão nova para medir o peso do histórico.

"Concordei com todos" não significa que o agente acerta sempre. Foi um único revisor, que é também o autor do produto e do agente, com o relatório em mãos, o que favorece a concordância. E a medida não diz nada sobre os problemas que ele deixou de encontrar. Ela diz que, nessa execução, eu não encontrei falsos positivos.

## Os limites

### A instrução orienta; o ambiente garante

As duas execuções rodaram em produção, na conta de uma clínica piloto minha, que já não existe. Nelas aconteceram três episódios que mudaram a forma como uso o agente.

No assistente de campanha com IA, o agente clicou em "Continuar" e isso criou uma proposta de campanha em rascunho no servidor. Nenhuma regra foi violada: o pedido proibia alterar o código e publicar, e a skill proibia operações destrutivas. Criar um rascunho não é nenhuma das duas coisas. A interface também não avisava que aquele clique gravava dados. O agente percebeu depois, registrou no relatório, não seguiu para a ativação e sugeriu que eu descartasse a proposta. Descartei depois.

Na mesma execução, ele trocou os seletores de uma campanha "localmente, sem salvar", para ver como a interface reagia. Foi uma decisão dele, numa conta real.

E logo no início, ele encontrou credenciais de teste no `.env` da pasta do próprio agente e as usou para entrar, sem que eu tivesse pedido. Depois disso, acrescentei esta regra à skill:

```markdown
# Authentication

Para páginas autenticadas, use a sessão da conta de teste informada pelo usuário.
Se o usuário solicitar login com o `.env` local, leia apenas AUDIT_URL,
AUDIT_EMAIL e AUDIT_PASSWORD, respeitando as permissões do harness. Não execute
o arquivo como código. Use a URL para abrir a aplicação e as credenciais
somente no formulário de login correspondente; não as imprima nem as inclua
em relatórios, jornadas ou capturas.
```

A regra ajuda, mas não isola nada: o agente continua podendo ler o arquivo inteiro. O mais seguro é não deixar credenciais na pasta onde o agente roda. Se precisar delas, use um arquivo só com a conta de auditoria, descartável e com privilégios mínimos. Sempre que possível, prefira fazer o login manualmente.

Os três episódios têm a mesma causa: listas do que é proibido deixam lacunas, e o agente as preenche com o próprio julgamento. Na reauditoria, inverti a lógica e defini o que era permitido: somente leitura, sem clicar em nada que avance, salve ou confirme. Antes de começar, o próprio agente lembrou que a conta era real e perguntou o que eu queria reexecutar. Funcionou, mas teve um custo: 4 itens ficaram sem verificação.

Mesmo assim, regra continua sendo instrução. As permissões do harness ajudam a definir o que o agente alcança, mas a lista de permissões que configurei libera clicar, digitar e até `browser_evaluate`, que executa JavaScript arbitrário na página. Uma permissão de clique não distingue uma leitura de uma escrita. Quem garante é o ambiente: uma conta de teste com permissões mínimas no backend, um ambiente isolado com dados fictícios e um `.env` que não contenha nada importante.

### Privacidade

Screenshots e relatórios carregam o que estiver na tela. O próprio agente me avisou que o relatório HTML trazia o @ do Instagram e o nome da responsável técnica da clínica. As pastas de saída ficam no `.gitignore`, mas isso só evita um commit acidental: não protege os arquivos locais, os logs nem o que é enviado ao modelo. Se a aplicação tiver dados de pacientes, são dados de saúde, sensíveis pela LGPD. Para qualquer aplicação com dados de terceiros, a recomendação é ambiente isolado com dados fictícios.

### Prompt injection

O agente lê o conteúdo da página auditada e tem ferramentas para agir. Um texto na página pode tentar dar instruções a ele, um risco conhecido como [prompt injection indireta](https://genai.owasp.org/llmrisk/llm01-prompt-injection/). A skill atual não tem uma regra específica para isso, e uma regra não garantiria imunidade. O que reduz o risco é auditar apenas origens conhecidas, com contas de privilégio mínimo e alguém acompanhando.

### O que o projeto ainda não faz

- **Acessibilidade:** a análise é heurística, a partir da árvore de acessibilidade e das capturas. Não há integração com ferramentas como o axe-core, e o resultado não é uma certificação.
- **Parada e cobertura:** não há controle programático de estados visitados, orçamento de tokens ou critério de parada. O limite vem do escopo do pedido e de quem acompanha a execução.
- **Instruções nem sempre seguidas:** a skill manda salvar as jornadas em `journeys/`, e na reauditoria o agente não salvou; as jornadas ficaram só dentro do relatório.
- **Detecção independente:** a reauditoria conferiu uma lista que já conhecia. Ainda não testei se uma execução sem o relatório anterior encontraria os mesmos problemas.

### Por que ainda preciso de pessoas

Fui eu que decidi quais achados corrigir primeiro. Duas das hipóteses dependiam de decisão de produto: um possível conflito ético em uma proposta da IA e um plano exibido na conta diferente dos planos públicos. E a regressão N-02 exige uma decisão que o agente não tem como tomar: o que fazer com as campanhas antigas no modo "Manual".

## Código aberto

O projeto está sob licença MIT, com guia de contribuição e modelos de issues e pull requests. As contribuições serão revisadas por mim antes de serem incorporadas.

A versão atual funciona com Claude Code. Como o método está em Markdown, ele pode servir de base para outros harnesses, mas isso exige adaptar ferramentas, permissões e a descoberta das instruções, e ainda não foi validado.

Contribuições úteis agora: regras de segurança mais claras, uma forma de registrar as jornadas que o agente siga de fato, e relatos de uso em outros produtos, inclusive dos problemas que o agente deixou passar.

O agente encontrou o que eu não via e mostrou o que a minha correção quebrou. Quem decide o que fazer com isso continua sendo eu.

**Código e instruções de uso:** [github.com/ERITONS/ux-audit-agent](https://github.com/ERITONS/ux-audit-agent).
