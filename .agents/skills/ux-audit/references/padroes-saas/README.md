# Padrões de SaaS

Padrões de interface recorrentes em produtos SaaS, descritos em texto, para
dar exemplos concretos às recomendações da auditoria e ao plano de evolução.

Há duas camadas:

- **Padrões genéricos** (`padroes/`): a solução recorrente, sem marca. É o que
  a auditoria e o plano de evolução citam ("ver padrão: estado vazio").
- **Perfis de produto** (`perfis/`): como um produto conhecido aplica os
  padrões, com as telas e os fluxos que o exemplificam. Servem de inspiração,
  nunca de modelo a copiar.

Modelos: [padrão](_modelo-padrao.md) e [perfil de produto](_modelo-perfil.md).

Com o SaaSFrame MCP conectado, a auditoria e o plano de evolução também podem
buscar exemplos reais na hora; veja as regras em
[saasframe-mcp.md](saasframe-mcp.md). O mesmo MCP ajuda a pesquisar novos
padrões para este catálogo, que continua recebendo só texto próprio e links.

## Regras de conteúdo

- Texto escrito por nós, a partir do uso público dos produtos e de
  catálogos como [SaaSFrame](https://www.saasframe.io/),
  [Mobbin](https://mobbin.com/) e [Page Flows](https://pageflows.com/), com
  link para a fonte.
- Não copiar capturas, textos, arquivos de design, DESIGN.md, tokens medidos
  ou qualquer conteúdo pago desses catálogos.
- Valores de marca (cores, fontes) só quando forem públicos, com a fonte.
- Não apresentar o padrão de um produto como regra; cada produto tem o seu
  contexto.

## Catálogo

Status: `pronto` (pode ser citado), `candidato` (aguarda seleção para ser
escrito). A primeira versão terá cerca de cinco padrões escolhidos pelo
mantenedor.

| Padrão | Status | Resolve | Exemplos de produto para o perfil |
| --- | --- | --- | --- |
| [Estado vazio](padroes/estado-vazio.md) | pronto (exemplo do modelo) | Tela sem dados que não orienta a próxima ação | Claude (projetos), Linear, Notion |
| Onboarding inicial | candidato | Primeiro acesso sem caminho até o primeiro valor | Claude Code, Notion, Slack |
| Configurações por seções | candidato | Preferências espalhadas ou difíceis de achar | Claude, GitHub, Vercel |
| Uso e consumo | candidato | Usuário sem visão do quanto usou e do limite | Claude (uso da API), Vercel, OpenAI Platform |
| Cobrança e plano | candidato | Dúvida sobre plano, saldo, faturas e upgrade | Claude Console, Stripe, Figma |
| Logs e histórico de atividade | candidato | Falta de rastreabilidade de ações e requisições | Claude Console, Vercel, Datadog |
| Skeleton de carregamento | candidato | Tela em branco ou salto de layout ao carregar | Claude, LinkedIn, YouTube |
| Busca rápida / paleta de comandos | candidato | Navegação lenta em produtos com muitas áreas | Claude (busca de conversas), Linear, GitHub |
| Criação de projeto ou recurso | candidato | Fluxo de criação longo ou sem confirmação | Claude (criar projeto), Vercel, Supabase |
| Conectores e integrações | candidato | Integrações difíceis de encontrar, ativar e revisar | Claude (conectores), Zapier, Slack |
| Convite de equipe e papéis | candidato | Dúvida sobre quem acessa o quê | Figma, Notion, GitHub |
| Tabela com filtros e ações em lote | candidato | Listas grandes sem busca, filtro ou seleção | Linear, Airtable, Shopify Admin |
| Painel com cartões de métricas | candidato | Indicadores sem hierarquia ou contexto | Claude Console (uso), Stripe, Vercel |
| Controles de privacidade e dados | candidato | Usuário sem clareza sobre o uso dos seus dados | Claude (privacidade), Google Account |

Perfis disponíveis: [Claude](perfis/claude.md).
