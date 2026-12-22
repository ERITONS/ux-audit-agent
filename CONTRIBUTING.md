# Como contribuir

Obrigado pelo interesse no UX Audit Agent. Você pode contribuir com documentação, melhorias nas instruções de auditoria, exemplos fictícios ou relatos de problemas reproduzíveis.

## Fluxo de contribuição

1. Para mudanças maiores, abra uma issue explicando a dor e o resultado esperado antes de implementar.
2. Faça um fork e crie uma branch a partir da branch padrão do repositório.
3. Faça uma mudança com escopo claro e atualize a documentação afetada.
4. Confira os itens de validação abaixo.
5. Abra um pull request para a branch padrão, usando o modelo disponível.
6. Aguarde a revisão de [@ERITONS](https://github.com/ERITONS) e responda aos comentários.

Não é necessário receber acesso de escrita para contribuir. O mantenedor decide quais propostas serão incorporadas e pode pedir ajustes ou recusar mudanças que não se alinhem ao projeto. Não há prazo garantido de revisão.

## O que validar

Para alterações na documentação, revise os links, os comandos e a clareza dos exemplos. O projeto ainda não tem uma suíte automatizada de testes.

Para alterações no comportamento da skill, execute uma avaliação em ambiente de teste e descreva no PR:

- Aplicação ou cenário fictício usado, modelo, harness e versão do MCP.
- Instrução fornecida e comportamento esperado.
- Resultado observado, jornadas cobertas e limitações.
- Se as recomendações correspondem a evidências reais e reproduzíveis.

Não publique capturas, relatórios ou sessões de aplicações privadas. Se não conseguiu executar a validação, declare isso no PR para que o revisor saiba o que falta conferir.

## Convenções

- Mantenha a documentação principal em português; traduções são bem-vindas.
- Preserve o nome `ux-audit` e explique mudanças de compatibilidade.
- Edite as skills em `.agents/skills/`; os arquivos em `.claude/skills/` só apontam para elas.
- Diferencie comportamento já disponível de propostas futuras.
- Prefira exemplos pequenos com dados inteiramente fictícios.
- Não inclua credenciais, `.env`, cookies, perfis de navegador ou dados de clientes.

## Revisão e licença

O [CODEOWNERS](.github/CODEOWNERS) indica @ERITONS como responsável por todos os arquivos. A aprovação obrigatória é aplicada pelas regras do GitHub, quando ativadas pelo mantenedor; o arquivo sozinho não bloqueia merges.

Ao enviar uma contribuição, você concorda em disponibilizá-la sob a [licença MIT do projeto](LICENSE) e declara ter direito de compartilhá-la. A participação segue o [código de conduta](CODE_OF_CONDUCT.md).
