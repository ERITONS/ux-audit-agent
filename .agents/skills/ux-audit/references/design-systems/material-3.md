# Material Design 3

Fonte: <https://m3.material.io/>

**Quando usar:** web responsiva e mobile, especialmente com usuários de
Android ou produtos do ecossistema Google.

## Pontos úteis na auditoria

- **Layout adaptativo:** classes de largura de janela (compacta abaixo de
  600 dp, média de 600 a 839, expandida de 840 a 1199, e grande e
  extragrande acima disso). Avalie se a navegação muda de forma adequada
  (barra inferior, trilho lateral, gaveta).
- **Alvos de toque:** 48×48 dp, mesmo quando o ícone é menor.
- **Estados:** camadas de estado sobre o componente para hover, foco,
  pressionado e arrastado, com opacidades padronizadas. Útil para checar se
  os estados existem e são consistentes.
- **Espaçamento:** grade de 4 dp e componentes alinhados a ela.
- **Tipografia e cor:** papéis nomeados (display, headline, title, body,
  label; primary, surface, on-surface...) e pares de contraste garantidos
  entre cor e "on-cor".
- **Componentes de feedback:** snackbar para confirmações breves com ação de
  desfazer; diálogos só para decisões que bloqueiam a tarefa; indicadores de
  progresso determinados quando o tempo é conhecido.
- **Movimento:** transições curtas que explicam a mudança de contexto, com
  respeito à preferência de movimento reduzido.
