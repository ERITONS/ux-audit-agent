# Instruções para agentes

Este repositório contém skills em Markdown para auditar a experiência de
aplicações web e planejar a evolução das jornadas. Não há código de aplicação para compilar ou testar.

## Skills

As skills ficam em `.agents/skills/`, lidas diretamente pelo Codex. O Claude
Code usa arquivos em `.claude/skills/` que apontam para as mesmas instruções.

- `ux-audit`: explora a aplicação com Playwright MCP, registra jornadas e
  atritos com evidências.
- `ux-evolution-plan`: lê relatórios e jornadas já gerados, compara a
  jornada atual com a proposta e monta o plano de evolução com base em
  guidelines e padrões de SaaS; gera issues no GitHub após confirmação.

Ao editar uma skill, altere sempre o arquivo em `.agents/skills/`.

## Regras do projeto

- Documentação em português.
- Exemplos com dados inteiramente fictícios.
- Não versione `.env`, sessões de navegador, `reports/`, `screenshots/`,
  `journeys/` ou `plans/`; podem conter dados da aplicação avaliada.
- Nas referências, escreva resumos próprios com link para a fonte e data de
  consulta. Não copie textos, imagens, tokens ou capturas de terceiros.
- Diferencie comportamento disponível de propostas futuras.
