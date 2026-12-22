# UX Audit Agent

Um agente para explorar aplicações web, mapear jornadas e identificar atritos de experiência do usuário com evidências.

O projeto nasceu durante a evolução do **ClinicaCopy**, quando revisar todas as telas manualmente se tornou um gargalo. A proposta é apoiar quem desenvolve produtos e precisa de uma primeira avaliação de UX, UI, acessibilidade e usabilidade.

Hoje o agente é uma **skill em Markdown para Claude Code e Codex**, usando **Playwright MCP** para controlar o navegador. Não há servidor, pacote ou modelo próprio neste repositório. A qualidade da análise depende do modelo, das ferramentas disponíveis e do escopo informado.

## O que ele faz

- Explora as páginas acessíveis e registra as jornadas percorridas.
- Simula a experiência de um usuário iniciante em desktop e mobile.
- Captura evidências dos problemas observados.
- Avalia heurísticas de Nielsen, consistência visual e indícios de problemas de acessibilidade, com base em [referências](.agents/skills/ux-audit/references/README.md): WCAG 2.2, leis de UX, design systems (Apple HIG, Material 3, Carbon, Fluent 2, GOV.UK, Atlassian, Polaris), literatura acadêmica e um [catálogo de padrões de SaaS](.agents/skills/ux-audit/references/padroes-saas/README.md) em texto.
- Produz um relatório com reprodução, impacto, severidade e recomendações.
- Declara páginas bloqueadas, funcionalidades não testadas e hipóteses que precisam de validação.

A auditoria não garante cobertura de todas as telas ou estados. Ela apoia a revisão humana e não substitui pesquisa com usuários, um trabalho completo de design ou uma certificação de acessibilidade.

## Começar a usar

### Pré-requisitos

- Git e Node.js 20 ou superior, com `npx`.
- Claude Code ou Codex instalado e autenticado. O acesso ao modelo segue os custos e condições do provedor.
- Uma aplicação acessível pelo navegador e autorização para avaliá-la.
- Para áreas autenticadas, uma conta de teste com os perfis que deseja avaliar.

### 1. Obtenha o projeto

Faça um clone ou baixe o ZIP deste repositório e abra um terminal na pasta. Se estiver lendo uma cópia ainda não publicada, siga o [guia de publicação](docs/publicacao.md).

### 2. Configure o navegador

Os passos abaixo usam o Claude Code. Para o Codex, siga o [guia do Codex](docs/codex.md), que já traz a configuração do Playwright MCP em `.codex/config.toml`.

Na pasta do projeto, registre o Playwright MCP no Claude Code:

```sh
claude mcp add playwright -- npx -y @playwright/mcp@latest --isolated
claude mcp list
```

O modo `--isolated` usa uma sessão temporária. Faça o login no navegador controlado pelo agente quando necessário; essa sessão não herda o login do seu navegador pessoal. Se o cliente solicitar a instalação de um navegador, siga a orientação do Playwright MCP.

Para login manual ou login assistido com `AUDIT_URL`, `AUDIT_EMAIL` e `AUDIT_PASSWORD` em um `.env` local, consulte o [guia de login e configuração](docs/login.md). O arquivo [`.env.example`](.env.example) contém somente a estrutura de configuração; não sobrescreva um `.env` existente ao copiá-lo. A leitura das credenciais pelo agente depende da sua solicitação e das ferramentas do harness.

O comando usa a versão atual do servidor. Para reproduzir uma avaliação, registre a versão efetiva do MCP, o modelo e a versão da aplicação. Consulte a [documentação oficial do Playwright MCP](https://github.com/microsoft/playwright-mcp) para instalação e opções da plataforma.

Opcional: para buscar exemplos reais de telas e fluxos de SaaS durante a auditoria e o plano de evolução, conecte o [SaaSFrame MCP](.agents/skills/ux-audit/references/padroes-saas/saasframe-mcp.md), que exige conta própria:

```sh
claude mcp add --transport http saasframe https://www.saasframe.io/api/mcp/pro
```

Depois, autentique em `/mcp` dentro do Claude Code. As skills enviam ao SaaSFrame apenas buscas genéricas, nunca a URL ou os dados da aplicação avaliada.

### 3. Inicie uma auditoria

```sh
claude
```

No Claude Code, invoque a skill e forneça o escopo:

```text
/ux-audit

Avalie minha aplicação em http://localhost:3000.
Objetivo do produto: organizar agendamentos de uma clínica fictícia.
Persona: uma recepcionista usando o sistema pela primeira vez.
Jornadas prioritárias: entrar, localizar um agendamento e consultar seus detalhes.
Ambiente: desenvolvimento, com dados fictícios e conta de teste.
Escopo: somente navegação e consulta; não criar, alterar ou excluir registros.
Viewports: desktop 1440x900 e mobile 390x844.
Limite: 30 minutos; se não puder controlar o tempo, informe essa limitação.
Salve o relatório em reports/, as evidências em screenshots/ e as jornadas
em journeys/. Informe o que não foi testado e diferencie fatos de hipóteses.
```

As dimensões e o limite são exemplos configuráveis. O tempo e a cobertura não são impostos por um programa neste repositório: precisam ser acompanhados pelo harness ou pela pessoa que conduz a execução.

Se `/ux-audit` não aparecer, confirme que abriu o Claude Code na raiz do projeto e consulte a [documentação de skills do Claude Code](https://code.claude.com/docs/en/skills).

### 4. Revise os resultados

| Pasta | Conteúdo esperado |
| --- | --- |
| `reports/` | Relatório consolidado, impacto e recomendações |
| `screenshots/` | Capturas que sustentam os achados |
| `journeys/` | Caminhos percorridos, resultados e bloqueios |
| `plans/` | Plano de evolução e prévia das issues |

Essas pastas são locais e estão no `.gitignore`, pois podem conter dados da aplicação. As saídas são produzidas pelo agente durante a execução, não por um gerador determinístico.

Veja o [exemplo fictício de relatório](examples/relatorio-ficticio.md) e o [modelo de jornada](examples/jornada.md).

### 5. Planeje a evolução das jornadas

Com o relatório e as jornadas prontos, a skill `ux-evolution-plan` compara cada jornada atual com uma jornada proposta, justifica as mudanças com as referências e os padrões de SaaS e organiza os itens em ondas:

```text
/ux-evolution-plan

Use o relatório mais recente em reports/ e as jornadas em journeys/.
Depois, prepare a prévia das issues para o repositório minha-org/minha-app.
```

As issues são criadas com o [GitHub CLI](https://cli.github.com/) somente depois que você aprovar a prévia em `plans/`. Veja o [exemplo fictício de plano](examples/plano-evolucao-ficticio.md).

## Como funciona

```text
URL + persona + escopo
         ↓
Claude Code ou Codex carrega a skill ux-audit
         ↓
Playwright MCP: navegação, interação e capturas
         ↓
Análise das jornadas e evidências pelo modelo
         ↓
Relatório + screenshots + registro das jornadas
         ↓
ux-evolution-plan: jornada atual × proposta, guidelines e padrões
         ↓
Plano em ondas + issues (após confirmação)
         ↓
Revisão humana e priorização das melhorias
```

A skill define o papel do agente, o fluxo de investigação, a escala de severidade de 0 a 4 e os campos do relatório. O Playwright MCP fornece as ferramentas do navegador; o harness organiza a sessão, as permissões e as chamadas ao modelo e às ferramentas.

Leia o [artigo sobre a origem e o funcionamento do projeto](docs/artigo.md).

## Harness suportados

As instruções ficam em [`.agents/skills/`](.agents/skills/), pasta lida diretamente pelo Codex. Para o Claude Code, os arquivos em [`.claude/skills/`](.claude/skills/) apontam para os mesmos arquivos; altere sempre a versão em `.agents/skills/`. As regras gerais para agentes estão em [`AGENTS.md`](AGENTS.md).

| Harness | Invocação | Situação |
| --- | --- | --- |
| Claude Code | `/ux-audit`, `/ux-evolution-plan` | `ux-audit` usado em auditorias reais; `ux-evolution-plan` ainda sem validação em um caso real |
| Codex | `$ux-audit`, `$ux-evolution-plan` | Configuração documentada em [docs/codex.md](docs/codex.md); skills reconhecidas pelo Codex, auditoria completa ainda não validada |

Para outro ambiente, carregue o `SKILL.md` no mecanismo de instruções dele, disponibilize ferramentas equivalentes de navegação, captura e escrita de arquivos e confira as evidências em uma aplicação de teste. Este repositório não inclui adaptadores para outros harnesses.

## Contribuir

São bem-vindas melhorias na skill, documentação, exemplos fictícios e relatos reproduzíveis de limitações. Consulte [CONTRIBUTING.md](CONTRIBUTING.md) e o [código de conduta](CODE_OF_CONDUCT.md).

As contribuições são propostas por **fork + pull request** e revisadas por **[@ERITONS](https://github.com/ERITONS)**. O arquivo `CODEOWNERS` indica o responsável; a exigência técnica de aprovação depende de ativar as regras descritas no [guia de publicação](docs/publicacao.md).

## Licença

[MIT](LICENSE), com permissão para uso, modificação e distribuição, inclusive comercial, preservando o aviso da licença. Claude Code, Codex, os modelos e o Playwright MCP têm suas próprias licenças e condições.
