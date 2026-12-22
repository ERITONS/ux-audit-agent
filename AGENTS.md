# Instruções para agentes

Este repositório contém skills em Markdown para auditar a experiência de
aplicações web. Não há código de aplicação para compilar ou testar.

## Skills

As skills ficam em `.agents/skills/`, lidas diretamente pelo Codex. O Claude
Code usa arquivos em `.claude/skills/` que apontam para as mesmas instruções.

- `ux-audit`: explora a aplicação com Playwright MCP, registra jornadas e
  atritos com evidências.

Ao editar uma skill, altere sempre o arquivo em `.agents/skills/`.

## Regras do projeto

- Documentação em português.
- Exemplos com dados inteiramente fictícios.
- Não versione `.env`, sessões de navegador, `reports/`, `screenshots/`
  ou `journeys/`; podem conter dados da aplicação avaliada.
- Nas referências, escreva resumos próprios com link para a fonte e data de
  consulta. Não copie textos, imagens, tokens ou capturas de terceiros.
- Diferencie comportamento disponível de propostas futuras.
