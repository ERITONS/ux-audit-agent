# Claude

- **Site:** <https://claude.ai>
- **Categoria:** IA, assistente e plataforma para desenvolvedores
- **Fontes consultadas:** página do produto no
  [SaaSFrame](https://www.saasframe.io/) (parte gratuita), consultada em
  2026-12-22, para a lista de telas e fluxos e a descrição geral do console,
  aqui resumidas com nossas palavras. Confira no produto antes de usar como
  evidência.
- **Redigido em:** 2026-12-22

## Sobre o produto

Assistente de IA com conversa, projetos e integrações, e um console para
desenvolvedores que acompanham uso, custos e requisições da API.

## Telas por categoria

- **Conversa:** nova conversa, conversa em andamento, conversas recentes,
  modal de busca.
- **Projetos:** painel de projetos, criação de projeto, detalhes do projeto.
- **Configurações:** geral, conta, privacidade, uso, recursos, conectores
  (lista, adicionar, detalhes).
- **Console para desenvolvedores:** uso da API, custo, logs, cobrança.
- **Outras:** onboarding do Claude Code, download, presente, controles de
  privacidade, tela de carregamento com skeleton.

## Fluxos

- **Criar um projeto:** painel de projetos → formulário de criação.

## Características observáveis

- Interface calma, com fundo claro de tom quente, muito espaço em branco e
  pouca cor; tipografia serifada em títulos e marca, sem serifa na interface.
- No console, barra lateral agrupando construção, análise e gestão; painéis
  principais com cartões de estatística, gráficos de barras e tabela de
  registros.
- Ações primárias em botão escuro de alto contraste; filtros discretos em
  menus suspensos.
- Carregamento com skeleton no lugar do conteúdo, o que evita tela em branco
  e saltos de layout.

## Padrões que exemplifica

- Skeleton de carregamento (candidato): nas listas e no console.
- Configurações por seções (candidato): seções separadas para conta,
  privacidade, uso, recursos e conectores.
- Uso e consumo e Painel com cartões de métricas (candidatos): telas de uso e
  custo da API.
- Logs e histórico de atividade (candidato): registro de requisições.
- Conectores e integrações (candidato): lista, adição e detalhe de conector.
- Busca rápida (candidato): modal de busca de conversas.
- [Estado vazio](../padroes/estado-vazio.md): projetos e listas sem itens.

## Cuidados ao usar como referência

É um produto de IA com público amplo e técnico. A estética minimalista
funciona com poucas ações por tela; em sistemas operacionais com muitos
dados por tela, como uma agenda de clínica, compare antes com Carbon ou
Fluent.
