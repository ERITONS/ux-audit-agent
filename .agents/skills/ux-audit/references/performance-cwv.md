# Desempenho percebido: Core Web Vitals

Fonte: Google, web.dev, "Web Vitals". <https://web.dev/articles/vitals>

Limites "bom", avaliados no percentil 75 de dados reais de campo:

- **LCP (Largest Contentful Paint):** até 2,5 s; acima de 4 s é ruim.
- **INP (Interaction to Next Paint):** até 200 ms; acima de 500 ms é ruim.
- **CLS (Cumulative Layout Shift):** até 0,1; acima de 0,25 é ruim.

## Limites da auditoria

- O agente mede em laboratório, numa única máquina e rede, muitas vezes em
  `localhost`. O resultado **não** é o p75 de campo; registre como indício e
  descreva o ambiente.
- O INP depende de interações reais; em laboratório, registre a demora
  observada após cliques e digitação.
- Quando possível, colete LCP e CLS com `PerformanceObserver` pelo navegador
  e anexe os valores ao achado.

## Como relacionar à jornada

- Espera sem retorno visual é achado de Nielsen #1, mesmo com tempo bom.
- Saltos de layout que movem o alvo do clique são achados de prevenção de
  erros (Nielsen #5) e de CLS.
- Respostas abaixo de cerca de 400 ms mantêm o fluxo de trabalho (limiar de
  Doherty; ver [leis de UX](leis-de-ux.md)).
