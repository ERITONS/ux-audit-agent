# Checklist de UI

Síntese própria de práticas recorrentes nos design systems citados em
[README.md](README.md). Use para avaliar a consistência visual e os estados
de cada etapa da jornada.

## Hierarquia e layout

- Uma ação principal por tela ou seção, visualmente dominante.
- Escala de espaçamento consistente (base de 4 ou 8 px); elementos
  relacionados mais próximos entre si do que de outros grupos.
- Texto de leitura a partir de 16 px, linhas de 45 a 75 caracteres e
  entrelinha próxima de 1,5.
- Poucos tamanhos e pesos tipográficos, com papéis claros (título, seção,
  corpo, legenda).
- Mesma cor, raio, sombra e altura para componentes equivalentes.

## Navegação

- Localização atual indicada (item ativo, breadcrumb, título).
- Rótulos descritivos; ícones sem texto apenas quando forem convencionais.
- Ações importantes visíveis sem abrir menus.
- Voltar do navegador e URLs preservam o estado esperado (filtros, aba).

## Estados de componente

- Hover, foco, ativo, selecionado e desabilitado distinguíveis; foco nunca
  removido.
- Controle desabilitado explica por quê, ou é substituído por mensagem.

## Estados de tela

- **Carregando:** skeleton ou indicador onde o conteúdo vai aparecer; nada de
  tela em branco.
- **Vazio:** explica o que aparecerá ali e oferece a próxima ação.
- **Erro:** diz o que falhou e como seguir; preserva o que foi digitado.
- **Sucesso:** confirma a ação e o resultado, perto de onde ela ocorreu.
- **Parcial ou sem permissão:** informa o limite em vez de esconder dados
  sem aviso.

## Formulários

- Rótulo acima do campo, sempre visível.
- Validação na saída do campo ou no envio, com mensagem junto ao campo e
  resumo no topo quando houver vários erros.
- Campos obrigatórios ou opcionais sinalizados de forma consistente.
- Tipo de teclado e `autocomplete` adequados no mobile.

## Ações destrutivas

- Confirmação proporcional ao risco, ou desfazer logo após a ação.
- Texto do botão descreve a ação ("Excluir agendamento"), não "OK".

## Responsividade

- Conteúdo principal e ação primária acessíveis em 390 px de largura.
- Tabelas com estratégia mobile (colunas prioritárias, cartões ou rolagem
  sinalizada).
- Alvos de toque confortáveis e sem sobreposição.
