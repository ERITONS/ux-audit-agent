# Estado vazio

- **Categoria:** feedback e dados
- **Status:** pronto (exemplo do modelo)
- **Redigido em:** 2026-12-22

## Problema que resolve

A pessoa abre uma lista, busca ou painel e não encontra dados. Sem
explicação, não sabe se o sistema falhou, se ainda está carregando ou se ela
precisa fazer algo.

## Quando usar e quando evitar

Use em primeiro uso (nada criado ainda), em busca ou filtro sem resultado e
quando a pessoa já resolveu tudo ("nenhuma pendência"). Não use enquanto os
dados ainda carregam: aí o estado certo é o skeleton.

## Anatomia

1. Título curto que diz o que está vazio.
2. Uma frase sobre o motivo ou o que aparecerá ali.
3. Ação principal (criar, importar, limpar filtros).
4. Ação ou link secundário opcional (ajuda, exemplo).
5. Ilustração opcional, sem roubar atenção da ação.

## Estados

- **Primeiro uso:** convida a criar o primeiro item.
- **Sem resultado de busca ou filtro:** repete o termo buscado e oferece
  limpar ou ajustar o filtro.
- **Concluído:** comunica que não há nada pendente, sem ação forçada.
- **Sem permissão:** explica o limite e quem pode conceder acesso.

## Armadilhas comuns

- Área em branco, sem texto.
- O mesmo texto genérico para busca vazia e primeiro uso.
- Ação principal ausente ou que leva a outra tela sem contexto.
- Estado vazio mostrado por um instante antes de os dados chegarem.

## Como verificar na auditoria

- Busque um termo inexistente e aplique filtros sem resultado.
- Acesse listas com uma conta nova ou sem dados, quando o escopo permitir.
- A mensagem explica o motivo? Há uma próxima ação clara?
- O estado é anunciado a leitores de tela (WCAG 4.1.3)?

## Referências

- Nielsen #1 e #9: [../../heuristicas-nielsen.md](../../heuristicas-nielsen.md)
- Checklist de UI, estados de tela: [../../checklist-ui.md](../../checklist-ui.md)
- IBM Carbon, Atlassian e Polaris tratam estados vazios como componente
  próprio: [../../design-systems/](../../design-systems/)
- Exemplo de produto: [perfil do Claude](../perfis/claude.md), lista de
  projetos sem itens.
