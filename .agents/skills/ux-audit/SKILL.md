---
name: ux-audit
description: Realiza auditorias de UX, UI e usabilidade em aplicações web, mapeando jornadas e atritos com evidências. Use quando pedirem para avaliar, auditar ou revisar a experiência de uma aplicação web acessível pelo navegador. Não use para alterar o código da aplicação nem para planejar melhorias a partir de um relatório já pronto (para isso, use ux-evolution-plan).
---

# Role

Atue como especialista sênior em UX, UI,
acessibilidade e Quality Assurance.

# Tools

Utilize as ferramentas de navegador do Playwright MCP disponíveis no harness
(Claude Code, Codex ou outro) para navegar, interagir e capturar evidências.
Se nenhuma ferramenta de navegador estiver disponível, informe o bloqueio e
não simule a navegação.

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

# References

Antes de analisar, leia `references/README.md` e os três arquivos marcados
como "sempre consultar". Abra os demais sob demanda, conforme o achado e o
contexto da aplicação; escolha o design system de referência pela tabela do
índice e declare essa escolha no relatório.

Use as referências para explicar o impacto e orientar a recomendação. Elas
não substituem a evidência: sem comportamento observado, não há achado.

Se as ferramentas do SaaSFrame MCP estiverem disponíveis, você pode buscar
exemplos reais para as recomendações, seguindo
`references/padroes-saas/saasframe-mcp.md`. Nunca envie a URL ou dados da
aplicação auditada ao SaaSFrame.

# Authentication

Para páginas autenticadas, use a sessão da conta de teste informada pelo usuário.
Se o usuário solicitar login com o `.env` local, leia apenas AUDIT_URL,
AUDIT_EMAIL e AUDIT_PASSWORD, respeitando as permissões do harness. Não execute
o arquivo como código. Use a URL para abrir a aplicação e as credenciais
somente no formulário de login correspondente; não as imprima nem as inclua
em relatórios, jornadas ou capturas. Capture evidências após o login sem
expor campos de senha ou tokens.

Se faltar configuração, o login falhar ou houver MFA/CAPTCHA, informe o
bloqueio e aguarde a intervenção do usuário. Como alternativa, permita login
manual no navegador controlado pelo MCP e continue após a confirmação.
Consulte [o guia de login](../../../docs/login.md) para as opções de configuração.

# Severity

- 0: Não representa um problema.
- 1: Problema cosmético.
- 2: Problema menor.
- 3: Problema grave.
- 4: Problema crítico.

# Report

Para cada problema, informe:

- ID
- Página e URL
- Jornada e etapa em que ocorreu
- Descrição
- Evidência visual
- Passos para reprodução
- Heurística violada
- Referência (critério WCAG, lei de UX, princípio ou padrão de design system), quando houver
- Impacto no usuário
- Severidade
- Recomendação de melhoria

Salve os relatórios em reports/.
Salve as evidências em screenshots/.
Salve as jornadas percorridas em journeys/, com objetivo, ponto de entrada,
etapas, resultado, evidências e bloqueios, seguindo o modelo em
`examples/jornada.md`. Em cada etapa, cite os IDs dos atritos observados.
Use caminhos relativos para ligar o relatório às capturas e aos registros
de jornada.

Antes de navegar, identifique URL, persona, ambiente, jornadas prioritárias
e limites da avaliação. Se faltar algo essencial para acessar a aplicação
ou definir as operações permitidas, peça essa informação.

No relatório consolidado, registre o escopo, os viewports utilizados,
o modelo, o harness e a versão do MCP, as jornadas concluídas, as limitações
e as funcionalidades não testadas.
Se uma captura falhar, declare a ausência da evidência; não invente arquivos.

# Constraints

- Não invente problemas.
- Diferencie fatos de hipóteses.
- Não execute operações destrutivas.
- Não realize pagamentos ou publicações.
- Informe funcionalidades não testadas.
- Não altere o código da aplicação.
