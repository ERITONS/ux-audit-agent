# Usar com o Codex

O Codex lê as skills do repositório em `.agents/skills/` e as instruções gerais
em [`AGENTS.md`](../AGENTS.md). As mesmas instruções servem ao Claude Code.

## 1. Configure o Playwright MCP

Este repositório inclui [`.codex/config.toml`](../.codex/config.toml) com o
servidor do Playwright MCP em modo `--isolated`. O Codex só aplica a
configuração do projeto quando a pasta está marcada como confiável; aceite a
confiança ao abrir o projeto pela primeira vez.

Se preferir registrar o servidor na configuração do seu usuário
(`~/.codex/config.toml`):

```sh
codex mcp add playwright -- npx -y @playwright/mcp@latest --isolated
codex mcp list
```

Registre o servidor em apenas um dos dois lugares para não duplicar as
ferramentas.

## 2. Inicie uma auditoria

Na raiz do projeto:

```sh
codex
```

Mencione a skill com `$` (ou escolha em `/skills`) e informe o escopo:

```text
$ux-audit

Avalie minha aplicação em http://localhost:3000.
Persona: uma recepcionista usando o sistema pela primeira vez.
Jornadas prioritárias: entrar, localizar um agendamento e consultar seus detalhes.
Escopo: somente navegação e consulta; não criar, alterar ou excluir registros.
Viewports: desktop 1440x900 e mobile 390x844.
Salve em reports/, screenshots/ e journeys/.
```

Depois da auditoria, gere o plano de evolução:

```text
$ux-evolution-plan

Use o relatório mais recente em reports/ e as jornadas em journeys/.
Depois, prepare a prévia das issues para o repositório minha-org/minha-app.
```

As issues só são criadas com o `gh` autenticado e após a sua confirmação da
prévia.

## Opcional: SaaSFrame MCP

Para que a auditoria e o plano de evolução busquem exemplos reais de telas e
fluxos de SaaS, conecte o SaaSFrame na configuração do seu usuário (exige
conta no SaaSFrame):

```sh
codex mcp add saasframe --url https://www.saasframe.io/api/mcp/pro
codex mcp login saasframe
```

As skills só enviam ao SaaSFrame buscas genéricas, nunca a URL ou os dados da
aplicação auditada. Veja as [regras de uso](../.agents/skills/ux-audit/references/padroes-saas/saasframe-mcp.md).

## Observações

- O sandbox e as aprovações do Codex podem pedir confirmação para iniciar o
  `npx`, escrever arquivos ou usar a rede. Revise cada pedido.
- O login com `.env` segue o [guia de login](login.md); a leitura do arquivo
  depende da sua autorização e das permissões do Codex.
- Registre no relatório o modelo, a versão do Codex e a do Playwright MCP.
- Referências: [skills no Codex](https://developers.openai.com/codex/skills)
  e [MCP no Codex](https://developers.openai.com/codex/mcp), consultadas em
  22/12/2026.
