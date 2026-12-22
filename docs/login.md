# Login e configuração local

Para avaliar áreas autenticadas, use uma conta de teste com o perfil de acesso da jornada. O login no Claude Code ou no Codex autentica o cliente de IA; o login na aplicação avaliada é uma etapa separada.

## Opção 1: login manual

1. Inicie o Claude Code ou o Codex na raiz deste projeto, com Playwright MCP configurado conforme o [README](../README.md) ou o [guia do Codex](codex.md).
2. Peça ao agente para abrir a aplicação e aguardar o login.
3. Faça login na janela do navegador controlado pelo Playwright MCP.
4. Informe ao agente que pode continuar a auditoria.

O modo `--isolated` não usa a sessão do seu navegador pessoal. Ao fechar a sessão controlada pelo MCP, o estado de autenticação temporário é descartado; será necessário entrar novamente em outra sessão.

## Opção 2: login com credenciais do `.env`

Copie [`.env.example`](../.env.example) para `.env` na raiz do projeto. Se o `.env` já existir, preserve o arquivo e apenas confira as variáveis; não sobrescreva suas credenciais com o exemplo.

| Variável | Conteúdo |
| --- | --- |
| `AUDIT_URL` | URL da aplicação que será avaliada |
| `AUDIT_EMAIL` | E-mail da conta de teste |
| `AUDIT_PASSWORD` | Senha dessa conta |

Preencha os valores em um editor local. Se a senha contiver `#`, espaços ou caracteres especiais, envolva o valor em aspas e informe esse formato ao agente caso seja necessário. Não execute o `.env` como script de shell.

O projeto não possui um carregador automático de `.env` nem um script determinístico de login. A skill orienta o agente a usar esse arquivo **quando você solicitar**, desde que o harness permita ler arquivos locais e preencher o formulário pelo navegador.

Exemplo de solicitação no Claude Code (no Codex, troque `/ux-audit` por `$ux-audit`):

```text
/ux-audit

Use AUDIT_URL, AUDIT_EMAIL e AUDIT_PASSWORD do meu .env local para abrir
a aplicação e fazer login com a conta de teste. Autorizo a leitura dessas
três variáveis e o envio do formulário de login da aplicação indicada.
Não imprima os valores das credenciais nem os inclua nas saídas da auditoria.
Se precisar de MFA, CAPTCHA ou outro dado de autenticação, aguarde minha ação.
Depois do login, avalie a jornada de consulta de agendamentos em desktop
e mobile, sem criar, alterar ou excluir registros.
Registre os resultados em reports/, screenshots/ e journeys/.
```

O arquivo `.env` serve para manter a configuração fora do Git; isso não impede que o modelo ou as ferramentas do harness processem as credenciais durante o login assistido. Use uma conta de teste. Se preferir não fornecer a senha ao agente, escolha o login manual.

Se faltar alguma variável, o formulário não usar e-mail e senha ou houver falha de acesso, o agente deve informar o bloqueio e solicitar sua intervenção. MFA e CAPTCHA são concluídos manualmente. O sucesso do login e o acesso às páginas dependem da aplicação e das permissões da conta; não há garantia de compatibilidade com qualquer sistema de autenticação.

## O que fica fora do Git

O [`.gitignore`](../.gitignore) exclui `.env` e suas variantes locais, `auth.json`, arquivos de estado de autenticação previstos nas regras, `browser-profile/`, `.playwright-mcp/`, `.claude/settings.local.json`, `screenshots/`, `reports/` e `journeys/`.

Somente `.env.example`, com valores fictícios ou vazios, deve ser compartilhado como exemplo de configuração. O `.gitignore` não remove arquivos já versionados nem oculta dados que alguém colar em issues ou pull requests.
