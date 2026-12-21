# Como criei um agente para encontrar atritos de UX no meu projeto pessoal

Durante a evolução do meu projeto pessoal, o **ClinicaCopy**, encontrei um desafio que vai além de implementar funcionalidades: melhorar a experiência do usuário e tornar as jornadas mais fluidas.

Como desenvolvedor, consigo investigar problemas técnicos e construir soluções. Mas minha formação e minha experiência não cobrem todas as competências de um especialista em design e produto. Além disso, faltava tempo para navegar por todas as páginas, percorrer os diferentes caminhos e organizar o que precisava melhorar.

Foi dessa necessidade que nasceu o **UX Audit Agent**.

## A dor: o produto cresce mais rápido do que a revisão das jornadas

Uma funcionalidade pode estar tecnicamente correta e ainda ser difícil de usar. Um botão pode funcionar, mas estar mal posicionado. Um formulário pode salvar os dados, mas não explicar um erro. Uma jornada pode ser concluída, mas exigir etapas que não ajudam o usuário.

Encontrar esses atritos exige olhar para o produto em uso: onde a pessoa começa, quais decisões precisa tomar, o que a interface comunica e onde o caminho fica confuso.

Minha pergunta foi: **e se um agente com instruções de design, produto e usabilidade pudesse fazer uma primeira exploração da aplicação e organizar os achados para mim?**

O objetivo era reduzir o trabalho de percorrer telas e reunir evidências, criando um ponto de partida para a revisão e a priorização das melhorias.

## O que construí

O UX Audit Agent é uma skill executada em um ambiente de agente, inicialmente o **Claude Code**, com o **Playwright MCP** como ferramenta de navegação.

Eu informo a URL da aplicação, o contexto do produto, a persona e as jornadas que quero avaliar. A partir disso, o agente explora as páginas acessíveis, interage com a interface, registra os caminhos percorridos e captura evidências dos problemas encontrados.

Ao final, a proposta é entregar um relatório que conecte cada atrito ao contexto em que ele apareceu: página, passos para reprodução, evidência, impacto, severidade e recomendação.

É uma implementação pequena. O núcleo do projeto é um arquivo `SKILL.md` com instruções de trabalho. O navegador e a execução do modelo vêm das ferramentas integradas ao harness.

## Como as peças se conectam

O **harness** é o ambiente que organiza a sessão do agente: carrega instruções, disponibiliza ferramentas, administra permissões e coordena as chamadas ao modelo. Nesta versão, esse papel é do Claude Code.

A **skill** define como conduzir a auditoria. Ela orienta o agente a assumir uma perspectiva de UX, UI, acessibilidade e qualidade; explorar a aplicação; simular jornadas de um usuário iniciante; avaliar desktop e mobile; e organizar os achados.

O **Playwright MCP** fornece as ações no navegador, como navegar, clicar, preencher campos, consultar a estrutura acessível da página e capturar screenshots. A análise dos achados e a redação do relatório ficam com o modelo. A ferramenta de navegador não decide sozinha o que é um problema de UX.

O fluxo fica assim:

```text
Contexto e escopo → skill de auditoria → exploração no navegador
                 → evidências e jornadas → relatório → revisão humana
```

A [documentação do Playwright MCP](https://github.com/microsoft/playwright-mcp) descreve as ferramentas e a configuração dessa integração. O mecanismo de instruções está documentado nas [skills do Claude Code](https://code.claude.com/docs/en/skills).

## Da observação a um achado útil

A skill orienta a análise pelas dez heurísticas de Nielsen e por aspectos de consistência visual e acessibilidade. Os problemas recebem uma severidade de 0 a 4, de uma observação sem problema até um problema crítico.

Mas uma nota sozinha diz pouco. Por isso, o relatório deve explicar como reproduzir o comportamento, quem ele pode afetar e qual melhoria faz sentido considerar.

Um exemplo **inteiramente fictício**: uma pesquisa sem resultados deixa a tela vazia, sem mensagem. O fato observável seria a ausência de feedback naquele estado. A possibilidade de o usuário pensar que o sistema travou seria uma hipótese, que ainda precisaria ser validada. Uma recomendação possível seria mostrar uma mensagem clara e uma ação para limpar a busca.

Essa separação entre observação e hipótese é parte das instruções do agente. Uma interpretação plausível não pode ser apresentada como pesquisa com usuários.

Os resultados ficam organizados em três pastas: `reports/`, para os relatórios; `screenshots/`, para evidências visuais; e `journeys/`, para registrar os caminhos percorridos e os bloqueios. São materiais locais, ignorados pelo Git por poderem conter dados da aplicação avaliada.

## O escopo faz diferença

Pedir apenas “avalie meu sistema” deixa muitas decisões abertas. Prefiro informar o perfil de usuário, as jornadas prioritárias, os tamanhos de tela e as operações permitidas.

Por exemplo: avaliar como uma recepcionista encontra um agendamento, em um ambiente de desenvolvimento com dados fictícios, sem alterar registros. Esse contexto dá uma direção mais clara para a exploração e para a leitura do relatório.

A cobertura também precisa ficar explícita. Uma tela que exige outro perfil de acesso, uma integração indisponível ou um estado que o agente não conseguiu reproduzir deve aparecer como uma limitação, sem ser tratada como parte avaliada.

## O que essa abordagem ainda exige de mim

O agente pode deixar de visitar caminhos, interpretar mal um comportamento ou sugerir uma mudança que não considera uma regra do negócio. Uma captura de tela não prova, por si só, que uma decisão de design é inadequada.

Por isso, continuo responsável por revisar os achados, conferir as evidências e decidir o que vale investigar ou implementar. A avaliação também não representa uma certificação de acessibilidade nem substitui testes com usuários reais.

O projeto ainda não traz um benchmark de precisão nem uma medida validada de economia de tempo. Seu valor proposto é organizar uma primeira investigação que eu teria de conduzir manualmente.

## Por que abrir o projeto

Outras pessoas podem encontrar a mesma dificuldade: construir um produto e precisar de apoio para enxergar os atritos nas jornadas, com tempo e recursos limitados.

Ao abrir o UX Audit Agent, quero permitir que mais pessoas usem a abordagem e proponham melhorias nas instruções, nos exemplos e na forma de registrar os resultados. As contribuições serão recebidas por pull requests e revisadas por mim antes de serem incorporadas.

A implementação inicial usa Claude Code. Como o fluxo está descrito em Markdown, ele pode servir de base para outros harnesses, desde que sejam adaptadas as ferramentas, as permissões e a descoberta das instruções. Essa portabilidade ainda precisa ser validada em cada ambiente; não há adaptadores prontos no projeto.

O projeto foi preparado com licença MIT, guia de contribuição e exemplos fictícios para facilitar esse primeiro contato.

**Repositório para baixar, usar ou contribuir:** [github.com/ERITONS/ux-audit-agent](https://github.com/ERITONS/ux-audit-agent).

<!-- Destino confirmado pelo mantenedor. Antes de publicar o artigo, confirmar que o repositório está público e que o fluxo de revisão está configurado. -->
