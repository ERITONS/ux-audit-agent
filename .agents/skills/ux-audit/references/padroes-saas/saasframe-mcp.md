# Consulta opcional ao SaaSFrame MCP

O [SaaSFrame](https://www.saasframe.io/) oferece um servidor MCP
(`https://www.saasframe.io/api/mcp/pro`) com telas, fluxos e seções de produtos
SaaS reais, guias por tipo de tela e estilos medidos. Ele exige conta e login
de quem executa; a conta gratuita tem cota diária pequena.

Use quando as ferramentas do SaaSFrame estiverem disponíveis no harness. Se
não estiverem, siga apenas com os padrões em texto deste diretório, sem
avisar como erro.

## Para que usar

- Encontrar exemplos reais da solução recomendada para um achado ou para uma
  etapa da jornada proposta (`search_screens`, `search_flows`,
  `search_sections`, `get_screen`, `get_saas`).
- Ler o método e os parâmetros de referência de um tipo de tela
  (`design_guide`, `list_patterns`, `list_categories`).

## Regras

- **Privacidade da aplicação auditada:** as buscas usam termos genéricos do
  padrão ("estado vazio em busca de tabela", "onboarding de SaaS B2B"). Nunca
  envie a URL, capturas, nomes, textos ou dados da aplicação avaliada. Não use
  `inspect_url`, `get_inspector_export` ou `remix` com a aplicação auditada.
- **Cota:** no máximo 5 chamadas por execução, salvo autorização do usuário.
  Priorize os achados de maior severidade. Se a cota acabar, informe e siga
  sem o SaaSFrame.
- **Sem ações na conta:** não use `save_to_collection`, `export_section` ou
  ferramentas que criem ou alterem coleções e exportações sem pedido
  explícito.
- **Como citar:** nos relatórios, planos e issues, registre o produto, a tela
  e o link do SaaSFrame, mais uma frase com nossas palavras sobre o que o
  exemplo mostra. Não copie a descrição, as capturas, os tokens medidos, o
  DESIGN.md ou o código retornados.
- **Exemplo não é prova:** a referência ilustra a solução; o problema continua
  dependendo da evidência observada na auditoria. Adapte a solução ao design
  system e à marca da aplicação; não reproduza o visual de outro produto.
- **Repositório público:** ao escrever ou atualizar padrões neste diretório,
  use o MCP só para pesquisa e registre aqui apenas texto próprio e links.
