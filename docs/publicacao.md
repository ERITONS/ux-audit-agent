# Publicar e receber contribuições

## Estado da preparação

Os arquivos deste repositório preparam o projeto para publicação. Eles não criam um repositório no GitHub nem ativam regras remotas automaticamente.

O destino confirmado pelo mantenedor é [ERITONS/ux-audit-agent](https://github.com/ERITONS/ux-audit-agent). O link já está em [artigo-medium.md](artigo-medium.md); confira que ele está acessível publicamente antes de divulgar.

## 1. Revise o conteúdo público

Confira os arquivos que serão incluídos no primeiro commit. O `.gitignore` exclui `.env`, configurações locais, sessões de navegador e resultados das auditorias. Exemplos públicos devem ter somente dados fictícios.

```sh
git status --short --untracked-files=all
```

Arquivos já versionados não deixam de ser publicados por estarem no `.gitignore`. Verifique também o histórico se estiver publicando uma cópia que já possui commits.

## 2. Crie e envie o repositório

No GitHub, crie um repositório público vazio, sem gerar README ou licença adicionais. Use a descrição:

> Agente de auditoria de UX e UI com Claude Code e Playwright MCP: jornadas, evidências e recomendações.

Se a pasta ainda não possui commits ou remoto, depois da revisão:

```sh
git add README.md LICENSE CONTRIBUTING.md CODE_OF_CONDUCT.md .gitignore .env.example .claude/skills/ux-audit/SKILL.md .github docs examples
git diff --cached --stat
git diff --cached
git commit -m "docs: prepare UX Audit Agent for open source"
git branch -M main
```

Adicione o remoto usando a URL que o GitHub mostrar. **O endereço abaixo é o destino confirmado e precisa existir antes do envio:**

```sh
git remote add origin https://github.com/ERITONS/ux-audit-agent.git
git push -u origin main
```

Se já houver um remoto, commits ou branches compartilhadas, adapte os comandos à situação; não substitua o histórico.

## 3. Exija sua aprovação

Após o primeiro envio, acesse **Settings → Rules → Rulesets** e importe [revisao-mantenedor.json](../.github/rulesets/revisao-mantenedor.json) pela opção de importar um ruleset. Confira a branch padrão e a ativação da regra.

O arquivo propõe:

- Pull request obrigatório e ao menos uma aprovação.
- Revisão do responsável definido no `CODEOWNERS`: `@ERITONS`.
- Invalidação de aprovações quando houver novos commits.
- Resolução das discussões antes do merge.
- Bloqueio de exclusão da branch e de force push.
- Exceção para administradores, exclusivamente por pull request, para permitir ao mantenedor incorporar seus próprios PRs.

O GitHub não permite aprovar o próprio PR. Por isso, a configuração permite aos administradores fazer o merge por bypass, mantendo o PR como registro da mudança. Esse privilégio também permite incorporar contribuições sem a aprovação formal: use-o somente quando necessário. Mantenha o papel de administrador restrito a quem deve controlar os merges. Contribuidores externos usam forks e não precisam desse acesso.

O `CODEOWNERS` precisa estar na branch de destino e a conta indicada deve ter acesso de escrita. Apenas ter esse arquivo não exige aprovação. Depois da configuração, confira o ruleset ativo e valide o bloqueio em um PR de outra conta antes de anunciar esse controle como funcionando.

Referências oficiais: [code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners), [regras disponíveis](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) e [criação e importação de rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository).

## 4. Apresente o projeto

Confirme que a licença e os modelos de contribuição aparecem no GitHub. Ative Issues se quiser receber relatos e sugestões. Use [o artigo](artigo-medium.md) como base para o blog e [o texto curto](divulgacao.md) para a divulgação, após preencher o link público real.
