# Referências da auditoria

Resumos próprios, redigidos em 22/12/2026, para orientar a análise e
justificar recomendações. Não substituem as fontes: confira a versão atual
antes de citar números ou critérios em um relatório.

## Sempre consultar

- [Heurísticas de Nielsen](heuristicas-nielsen.md): base da classificação dos achados.
- [Acessibilidade (WCAG 2.2)](acessibilidade-wcag22.md): indícios verificáveis no navegador.
- [Checklist de UI](checklist-ui.md): hierarquia, espaçamento, estados e navegação.

## Consultar conforme o achado

- [Leis de UX](leis-de-ux.md): quando o atrito envolve escolha, alvo, memória ou espera.
- [Core Web Vitals](performance-cwv.md): quando houver lentidão perceptível ou mudança de layout.
- [Base acadêmica](academico/): para fundamentar a recomendação ou desempatar critérios.
- [Padrões de SaaS](padroes-saas/README.md): exemplos de solução para a recomendação; cite só padrões com status `pronto`.

## Design systems: escolher pelo contexto da aplicação

| Contexto | Referência principal | Complementar |
| --- | --- | --- |
| Web corporativa, dados densos, tabelas | [IBM Carbon](design-systems/ibm-carbon.md) | [Fluent 2](design-systems/fluent-2.md) |
| Produtividade e colaboração | [Fluent 2](design-systems/fluent-2.md) | [Atlassian](design-systems/atlassian.md) |
| SaaS e painéis administrativos | [Atlassian](design-systems/atlassian.md) | [Polaris](design-systems/shopify-polaris.md) |
| Comércio e back-office de loja | [Polaris](design-systems/shopify-polaris.md) | [Carbon](design-systems/ibm-carbon.md) |
| Formulários e serviços para o público | [GOV.UK](design-systems/gov-uk.md) | WCAG 2.2 |
| Mobile e web responsiva | [Material 3](design-systems/material-3.md) | [Apple HIG](design-systems/apple-hig.md) |
| App web voltado a usuários de iPhone/Mac | [Apple HIG](design-systems/apple-hig.md) | [Material 3](design-systems/material-3.md) |

## Como citar no relatório

Preencha o campo **Referência** com a fonte e o item específico, por exemplo:
"Nielsen #1 — Visibilidade do estado do sistema", "WCAG 2.2 — 1.4.3
Contraste (mínimo), AA" ou "GOV.UK — padrão de resumo de erros".

Regras:

- A regra de um design system é uma convenção daquele sistema, não um erro
  universal. Use-a como exemplo de solução, não como prova do problema.
- O problema precisa de evidência observada; a referência explica por que
  importa e como resolver.
- Sem verificação adequada, registre a conformidade WCAG como indício.
