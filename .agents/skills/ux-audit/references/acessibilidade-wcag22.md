# Acessibilidade: critérios WCAG 2.2 verificáveis na auditoria

Fonte: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, Recomendação de
outubro de 2023 (atualizada em dezembro de 2024). <https://www.w3.org/TR/WCAG22/>
Apoio: WebAIM (<https://webaim.org/>), A11Y Project Checklist
(<https://www.a11yproject.com/checklist/>), padrões WAI-ARIA APG
(<https://www.w3.org/WAI/ARIA/apg/patterns/>).

A auditoria encontra **indícios**. Conformidade exige teste completo,
tecnologias assistivas e, de preferência, pessoas com deficiência. Cite o
número e o nível do critério.

## Percepção

- **1.1.1 Conteúdo não textual (A):** imagens informativas e ícones-botão têm
  nome acessível; imagens decorativas são ignoradas.
- **1.3.1 Informações e relações (A):** títulos, listas, tabelas e campos
  estão marcados na estrutura, não só no visual.
- **1.4.3 Contraste mínimo (AA):** 4,5:1 para texto normal; 3:1 para texto
  grande (cerca de 24 px, ou 18,66 px em negrito).
- **1.4.4 Redimensionar texto (AA):** o conteúdo funciona com zoom de 200%.
- **1.4.10 Reflow (AA):** sem rolagem horizontal em 320 px CSS de largura,
  exceto em tabelas, mapas e conteúdos que dependem de duas dimensões.
- **1.4.11 Contraste não textual (AA):** bordas de campos, ícones e
  indicadores de estado com 3:1.

## Operação

- **2.1.1 Teclado (A):** todas as funções são alcançáveis e acionáveis pelo
  teclado, sem armadilhas de foco (2.1.2).
- **2.4.3 Ordem do foco (A)** e **2.4.7 Foco visível (AA):** o foco segue a
  ordem de leitura e sempre aparece.
- **2.4.11 Foco não encoberto, mínimo (AA, novo na 2.2):** cabeçalhos fixos,
  banners de cookies e modais não escondem o elemento focado.
- **2.5.7 Movimentos de arrastar (AA, novo na 2.2):** arrastar tem alternativa
  com clique ou toque simples.
- **2.5.8 Tamanho do alvo, mínimo (AA, novo na 2.2):** alvos com ao menos
  24×24 px CSS ou espaçamento equivalente. 44×44 px é o nível AAA (2.5.5) e a
  recomendação de Apple; o Material recomenda 48×48 dp.
- **2.3.3 Animação a partir de interações (AAA):** respeitar
  `prefers-reduced-motion` quando a animação não for essencial.
- **2.4.2 Página com título (A):** o título da aba descreve a página.

## Compreensão

- **3.1.1 Idioma da página (A):** `lang` correto no documento.
- **3.2.6 Ajuda consistente (A, novo na 2.2):** ajuda e contato no mesmo lugar
  em todas as páginas.
- **3.3.1 Identificação de erro (A)** e **3.3.3 Sugestão de erro (AA):** o
  erro é descrito em texto e indica como corrigir.
- **3.3.2 Rótulos ou instruções (A):** campos têm rótulo persistente;
  placeholder não substitui rótulo.
- **3.3.7 Entrada redundante (A, novo na 2.2):** não pedir de novo o que já foi
  informado no mesmo processo.
- **3.3.8 Autenticação acessível, mínimo (AA, novo na 2.2):** login sem teste
  cognitivo; permitir colar a senha e usar gerenciador de senhas.

## Robustez

- **4.1.2 Nome, função e valor (A):** componentes customizados expõem papel e
  estado (por exemplo, `aria-expanded` em menus).
- **4.1.3 Mensagens de status (AA):** confirmações e contagens são anunciadas
  sem mover o foco (`role="status"` ou `aria-live`).

## Como verificar com o navegador

- Navegue com Tab, Shift+Tab, Enter, Espaço e Esc; registre onde o foco some.
- Use o snapshot de acessibilidade do Playwright MCP para conferir nomes e
  papéis.
- Para contraste, calcule a partir das cores computadas e registre os valores.
- Emule `prefers-reduced-motion` quando o harness permitir.
