# Criei um agente de IA para encontrar atritos de UX no meu próprio produto

*Como uma dificuldade na evolução do ClinicaCopy virou o UX Audit Agent: um projeto para explorar interfaces, mapear jornadas e organizar oportunidades de melhoria.*

Durante a evolução do meu projeto pessoal, o **ClinicaCopy**, cheguei a um ponto em que precisava olhar com mais atenção para a experiência de quem usava o sistema.

Além de implementar funcionalidades, eu precisava melhorar a fluidez das jornadas. Entender se os caminhos faziam sentido. Se a interface comunicava o que estava acontecendo. Se alguém que abrisse o produto pela primeira vez conseguiria encontrar o que precisava.

Como desenvolvedor, eu conseguia olhar para o código e investigar problemas técnicos. Mas não tinha a mesma experiência de um especialista em design e produto. E havia uma dificuldade bastante prática: faltava tempo para navegar por todas as páginas e mapear as jornadas manualmente.

Foi aí que surgiu uma pergunta:

> E se um agente com instruções de UX e produto pudesse explorar minha aplicação e organizar os pontos de atenção para eu revisar?

Essa pergunta deu origem ao **UX Audit Agent**.

## A dor: conhecer o código não significa enxergar toda a experiência

Quando construímos um produto, acumulamos um conhecimento que o usuário não tem.

Sabemos onde estão as funcionalidades, por que determinado campo existe e qual sequência de passos leva ao resultado esperado. Essa familiaridade pode dificultar a percepção de atritos que aparecem logo no primeiro uso.

Uma busca pode funcionar, mas deixar a pessoa sem orientação quando não encontra nada. Um formulário pode validar os dados corretamente, mas não explicar como corrigir um erro. Uma tela pode ficar organizada no desktop e exigir uma navegação difícil no celular.

São exemplos de situações em que verificar se a funcionalidade executa sua tarefa ainda deixa perguntas sobre a experiência.

Investigar essas perguntas exige trabalho: percorrer caminhos, observar estados, registrar evidências e transformar observações em algo que possa ser discutido e priorizado.

No meu caso, esse trabalho disputava tempo com o desenvolvimento do próprio produto.

## A ideia: delegar uma primeira exploração

Eu queria conseguir partir de um pedido como este:

> Acesse minha aplicação, percorra estas jornadas, observe onde existem atritos e me entregue um relatório com evidências e recomendações.

O UX Audit Agent organiza esse processo usando três peças principais: **Claude Code, uma skill de auditoria e Playwright MCP**.

O agente recebe o contexto, usa ferramentas para interagir com a aplicação e reúne os achados em arquivos que eu posso revisar depois.

A decisão sobre o que melhorar continua comigo. A proposta é chegar a essa decisão com uma investigação inicial organizada.

## Como o agente funciona

![Fluxo do UX Audit Agent: contexto e escopo entram no Claude Code, que usa uma skill de auditoria e interage com a aplicação pelo Playwright MCP. A exploração produz evidências e jornadas, que sustentam um relatório para revisão humana.](assets/fluxo-ux-audit-agent.png)

*Do contexto da aplicação à revisão humana: o modelo conduz a exploração usando as ferramentas do navegador e as instruções da skill.*

### 1. O contexto orienta a investigação

A URL é apenas o começo. Para uma avaliação útil, o agente também precisa saber quem usa o produto, o que essa pessoa quer fazer e quais caminhos devem receber atenção.

Uma orientação como “avalie a experiência de uma recepcionista que precisa localizar um agendamento” dá mais direção do que “avalie o sistema inteiro”.

O escopo também define o ambiente, os tamanhos de tela e as operações permitidas. Para uma primeira execução, faz sentido usar uma conta de teste e dados fictícios, com jornadas de consulta.

### 2. O Claude Code conduz a sessão

O projeto foi construído inicialmente para o **harness do Claude Code**.

Nesse contexto, harness é o ambiente que conecta o modelo às instruções e às ferramentas. Ele organiza a sessão, oferece acesso ao navegador e aos arquivos e aplica suas permissões de execução.

O modelo usa esse ambiente para decidir o próximo passo da exploração, interpretar o que encontra e escrever os resultados.

### 3. A skill define o método de trabalho

O núcleo do projeto é um arquivo chamado `SKILL.md`.

Ele orienta o agente a atuar com uma perspectiva de UX, UI, acessibilidade e qualidade. Define um fluxo que inclui mapear páginas, simular jornadas de um usuário iniciante, avaliar desktop e mobile e capturar evidências dos problemas observados.

A análise considera as dez heurísticas de Nielsen, a consistência visual e indícios de problemas de acessibilidade. O relatório deve diferenciar observações de hipóteses e declarar o que não foi testado.

Essa implementação é pequena por escolha: boa parte do comportamento está descrita nas instruções, enquanto a execução depende do modelo e das ferramentas disponíveis. O mecanismo de skills está descrito na [documentação do Claude Code](https://code.claude.com/docs/en/skills).

### 4. O Playwright MCP permite explorar a aplicação

O [Playwright MCP](https://github.com/microsoft/playwright-mcp) disponibiliza ferramentas para navegar, clicar, preencher campos, consultar a estrutura acessível das páginas e capturar screenshots.

É por essa integração que o agente interage com a aplicação. A cada etapa, o modelo pode usar o resultado das ferramentas para decidir o próximo caminho.

As capturas servem como evidência visual. Já a interpretação do comportamento e as recomendações são produzidas pelo modelo com base no contexto e nas instruções.

### 5. A exploração vira material para revisão

O projeto organiza as saídas em três pastas:

- **`journeys/`**: caminhos percorridos, etapas, resultados e bloqueios.
- **`screenshots/`**: capturas que sustentam os achados.
- **`reports/`**: relatório consolidado com problemas e recomendações.

Esses arquivos ficam fora do versionamento por padrão, porque podem conter informações da aplicação avaliada.

O resultado depende da execução do agente. Não há, neste repositório, um programa que garanta a visita a todas as telas ou gere sempre o mesmo relatório.

## O que considero um achado útil

Um relatório que apenas diga “melhore a usabilidade desta tela” deixa quase todo o trabalho de investigação para quem vai lê-lo.

Por isso, a skill pede que cada problema inclua página e URL, descrição, evidência visual, passos para reprodução, heurística relacionada, impacto, severidade e recomendação.

Considere este exemplo **fictício**, sem relação com um resultado medido no ClinicaCopy:

> **Problema:** uma busca sem resultados deixa a área de conteúdo vazia.
>
> **Reprodução:** abrir a lista de agendamentos e pesquisar um nome inexistente.
>
> **Observação:** não há mensagem explicando que nenhum resultado foi encontrado.
>
> **Impacto possível:** a pessoa pode ficar em dúvida se a pesquisa terminou ou se ocorreu uma falha.
>
> **Recomendação:** mostrar um estado vazio com uma mensagem clara e uma ação para limpar a busca.
>
> **Severidade sugerida:** 2, a revisar conforme o contexto do produto.

A ausência da mensagem seria uma observação verificável. A dúvida do usuário seria uma hipótese a validar.

Essa distinção ajuda a evitar que uma interpretação do modelo seja tratada como comportamento comprovado de pessoas reais.

## Casos de uso em que essa abordagem pode ajudar

### Revisar a primeira experiência em um SaaS

Um produto pode ganhar funcionalidades sem que alguém volte a percorrer a experiência de quem está chegando agora.

Um escopo possível é pedir ao agente que entre com uma conta de teste, encontre uma funcionalidade principal e registre os caminhos que conseguiu percorrer, os pontos confusos e os bloqueios. É uma forma de preparar uma revisão mais focada dessa jornada.

### Explorar jornadas em áreas autenticadas

Muitas tarefas importantes acontecem depois do login: localizar um registro, consultar um histórico ou acompanhar o estado de uma operação.

O projeto contempla login manual no navegador controlado pelo agente ou login assistido, quando solicitado, com `AUDIT_URL`, `AUDIT_EMAIL` e `AUDIT_PASSWORD` em um `.env` local. A segunda opção depende de o harness permitir ler o arquivo e preencher o formulário; não há um carregador automático de credenciais.

MFA e CAPTCHA exigem intervenção humana. As permissões da conta definem quais jornadas poderão ser exploradas, e o arquivo `.env` fica fora do Git. No login assistido, as credenciais ainda podem ser processadas pelo modelo e pelas ferramentas.

### Avaliar uma jornada em desktop e mobile

Uma mesma tarefa pode apresentar dificuldades diferentes conforme o espaço disponível na tela.

O agente pode ser orientado a percorrer o caminho em viewports definidos e registrar as diferenças observadas. Isso permite investigar, por exemplo, menus difíceis de descobrir, conteúdo cortado ou ações que ficam fora da área visível.

Essa avaliação cobre os tamanhos e estados efetivamente explorados. O comportamento em outros dispositivos ainda precisa ser conferido.

### Preparar uma revisão antes de uma entrega

Depois de alterar uma funcionalidade, é possível pedir uma nova exploração das jornadas afetadas e revisar os achados junto com os demais critérios de qualidade do produto.

Os relatórios podem servir de material para discussão com desenvolvimento, design e produto. O projeto ainda não inclui comparação automática entre auditorias nem uma suíte de regressão visual.

## Um exemplo de pedido para começar

Depois de configurar o Claude Code e o Playwright MCP conforme o README, uma execução pode começar com uma instrução como esta:

```text
/ux-audit

Avalie a aplicação em http://localhost:3000.

Contexto: sistema fictício de agendamentos.
Persona: recepcionista usando o produto pela primeira vez.
Jornada: entrar, localizar um agendamento e consultar seus detalhes.
Use a conta de teste; aguarde meu login manual no navegador.

Avalie desktop em 1440x900 e mobile em 390x844.
Não crie, altere ou exclua registros.

Registre as jornadas em journeys/, as evidências em screenshots/
e o relatório em reports/.
Informe o que não conseguiu testar e diferencie fatos de hipóteses.
```

O pedido define um objetivo e oferece critérios para conferir o resultado: a jornada foi percorrida? Os achados têm evidência? Os bloqueios foram declarados? As recomendações fazem sentido para aquele perfil?

## Os limites que precisam acompanhar o relatório

Um agente pode interpretar mal uma interface, deixar de visitar estados ou sugerir uma mudança que desconsidere regras do negócio.

Também existe uma diferença entre encontrar um possível problema e entender sua importância para o produto. Um comportamento estranho pode ter uma justificativa; uma pequena inconsistência pode afetar uma tarefa frequente. A nota de severidade precisa dessa leitura de contexto.

Por isso, a revisão humana faz parte do fluxo. As recomendações devem ser conferidas, discutidas e priorizadas. A análise não equivale a pesquisa com usuários nem a uma certificação de acessibilidade.

O projeto ainda não tem um benchmark publicado de precisão ou de economia de tempo. O que apresento aqui é a abordagem construída para uma necessidade do meu projeto, com espaço para validação e evolução.

## Por que transformar isso em open source

Imagino que outros desenvolvedores e pessoas que mantêm produtos pequenos encontrem dificuldades parecidas: precisam melhorar a experiência, mas têm pouco tempo para percorrer cada caminho e reunir os pontos de atenção.

Quero abrir essa abordagem para que outras pessoas possam usar, questionar e melhorar o método.

Há contribuições possíveis em várias frentes: tornar as instruções mais claras, melhorar o registro de evidências, criar exemplos fictícios, relatar limitações e validar adaptações para outros ambientes de agentes.

A base está em Markdown, o que facilita reutilizar as instruções. Ainda assim, a integração com outro harness exige ajustar ferramentas, permissões e acesso aos arquivos, além de validar o comportamento. A versão atual usa Claude Code; outros adaptadores ainda não estão prontos.

O projeto foi preparado com licença MIT, guia de contribuição e modelos de issues e pull requests. As propostas de mudança serão revisadas por mim antes de serem incorporadas.

**O UX Audit Agent nasceu de uma necessidade concreta no ClinicaCopy: encontrar tempo e método para olhar melhor para a experiência do produto que eu estava construindo.**

Se você também está nessa fase, quero conhecer seus casos de uso e os limites que encontrar ao experimentar a abordagem.

**Código e instruções de uso:** [github.com/ERITONS/ux-audit-agent](https://github.com/ERITONS/ux-audit-agent).
