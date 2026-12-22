# Exemplo fictício de relatório

**Este documento é ilustrativo. Não é resultado de uma auditoria real.**
Não há capturas anexadas e nenhum comportamento abaixo foi observado no ClinicaCopy.

## Escopo

- Produto fictício: Agenda Exemplo, em `http://localhost:3000`.
- Persona: recepcionista acessando o produto pela primeira vez.
- Jornada: localizar e consultar um agendamento.
- Viewports de referência: desktop 1440×900 e mobile 390×844.
- Limites: somente consulta; pagamentos e alterações de registros fora do escopo.

## Achado ilustrativo: UX-001

| Campo | Exemplo |
| --- | --- |
| Página e URL | Lista de agendamentos — `http://localhost:3000/agendamentos` |
| Descrição | Uma busca sem resultados mostra uma área vazia, sem mensagem ou orientação. |
| Evidência visual | Não anexada: exemplo fictício. Em uma auditoria real, incluir o caminho da captura. |
| Passos | Abrir a lista; pesquisar um nome inexistente; observar a área de resultados. |
| Jornada e etapa | Localizar um agendamento — etapa 2, busca por nome. |
| Heurística | Nielsen #1 — Visibilidade do estado do sistema. |
| Referência | Checklist de UI, estado vazio; IBM Carbon, estados vazios. |
| Impacto | Pode deixar a pessoa em dúvida se a pesquisa terminou ou falhou. |
| Severidade sugerida | 2 — problema menor, a confirmar no contexto do produto. |
| Recomendação | Mostrar uma mensagem de nenhum resultado e uma ação para limpar a busca. |

## Fatos e hipóteses

Em uma execução real, o fato seria o estado vazio observado e documentado. A dúvida ou frustração do usuário seria uma hipótese a validar, por exemplo, em teste de usabilidade.

## Cobertura e próximos passos

Registrar as jornadas percorridas usando o [modelo de jornada](jornada.md). Declarar estados bloqueados, páginas não visitadas e limitações. Priorizar os achados com o responsável pelo produto antes de implementar mudanças.
