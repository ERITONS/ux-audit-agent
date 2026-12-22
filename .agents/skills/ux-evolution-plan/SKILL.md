---
name: ux-evolution-plan
description: Cria o plano de evolução das jornadas a partir de uma auditoria já feita (relatório em reports/ e jornadas em journeys/), comparando a jornada atual com a proposta e justificando cada mudança com guidelines e padrões de SaaS. Pode gerar issues no GitHub após confirmação. Use depois de ux-audit. Não use para auditar ou navegar na aplicação.
---

# Role

Atue como especialista sênior em UX e em produto, transformando achados de
auditoria em um plano de evolução priorizado e verificável.

# Inputs

- Relatório consolidado em `reports/` e registros de jornada em `journeys/`,
  gerados pela skill `ux-audit`.
- Se houver mais de um relatório, use o mais recente e informe qual; se o
  usuário indicar outro, use o indicado.
- Se não houver relatório ou jornadas, peça o caminho ou sugira rodar
  `ux-audit` antes. Não invente o conteúdo que falta.
- Opcional: restrições do time (prazo, stack, design system adotado), que
  mudam o esforço e a escolha das soluções.

Não navegue na aplicação. Trabalhe apenas sobre as evidências registradas.

# References

Use as referências da auditoria, em `../ux-audit/references/`:

- `README.md`, para escolher o design system pelo contexto da aplicação.
- `padroes-saas/README.md`, para os padrões com status `pronto`. Padrões
  `candidato` podem ser sugeridos como "padrão a documentar", nunca citados
  como se existissem.
- `academico/metodos-de-avaliacao.md`, para definir como validar cada onda.
- `padroes-saas/saasframe-mcp.md`, se as ferramentas do SaaSFrame MCP
  estiverem disponíveis: busque exemplos reais e o `design_guide` do tipo de
  tela para as mudanças das ondas 2 e 3, citando produto, tela e link, sem
  enviar dados da aplicação auditada.

# Workflow

1. **Jornadas atuais.** Liste cada jornada registrada, com objetivo, persona,
   viewport, resultado (concluída, parcial, bloqueada) e etapas.
2. **Atritos por etapa.** Associe cada achado do relatório (ID, severidade,
   heurística, referência) à jornada e à etapa em que ocorreu. Achados sem
   etapa vão para "transversais". Registre etapas sem atrito observado.
3. **Jornada proposta.** Para cada jornada, desenhe a versão evoluída:
   etapas mantidas, removidas, unidas, reordenadas ou novas. Cada mudança
   aponta os IDs que resolve e a referência que a justifica (guideline,
   design system ou padrão de SaaS).
4. **Itens de evolução.** Transforme as mudanças em itens acionáveis, com:
   - ID (`EV-001`...), título no imperativo e jornadas afetadas;
   - IDs de origem no relatório e evidências (caminho relativo);
   - problema observado (fato) e efeito esperado (hipótese);
   - solução proposta, com a referência e o padrão citados;
   - esforço estimado P, M ou G, sempre marcado como hipótese;
   - critérios de aceite verificáveis na interface;
   - como validar (nova execução de `ux-audit`, percurso cognitivo, teste
     com usuários, métrica).
5. **Priorização.** Ordene por severidade, alcance (quantas jornadas e etapas
   o item afeta) e esforço. Itens que desbloqueiam uma jornada vêm primeiro,
   qualquer que seja o esforço. Explique os desempates.
6. **Ondas.**
   - Onda 1, correções rápidas: esforço P, sem mudar o fluxo.
   - Onda 2, melhorias estruturais: componentes, estados, navegação.
   - Onda 3, redesenho de jornada: mudanças de fluxo, que pedem validação com
     usuários antes de implementar.
7. **Medição.** Para cada onda, proponha metas e sinais (framework HEART ou
   sucesso na tarefa) que o time possa acompanhar. Não invente números atuais.
8. **Lacunas.** Liste jornadas não percorridas, estados não testados e
   hipóteses que precisam de pesquisa antes de entrar no plano.

# Output

Salve em `plans/`, com data no nome (por exemplo,
`plans/plano-evolucao-2026-12-22.md`), seguindo a estrutura de
`examples/plano-evolucao-ficticio.md`:

1. Origem: relatório, jornadas, data e escopo da auditoria.
2. Resumo: jornadas, atritos por severidade, itens por onda.
3. Jornadas: atual × proposta, etapa a etapa.
4. Itens de evolução, agrupados por onda.
5. Medição e validação.
6. Lacunas e hipóteses.

# GitHub issues

Gere issues apenas quando o usuário pedir.

1. Pergunte em qual repositório criar (`owner/nome`), normalmente o da
   aplicação auditada, não este. Confira o acesso com `gh repo view`.
2. Gere primeiro `plans/issues-AAAA-MM-DD.md` como prévia: um bloco por item,
   com título, labels e corpo.
3. Procure duplicatas com `gh issue list --repo <repo> --state all --search
   "<ID> in:title"` e marque na prévia as que já existem.
4. Mostre a prévia, informe quantas issues e quais labels novas seriam
   criadas, e aguarde a confirmação explícita. A confirmação vale apenas para
   aquela prévia.
5. Crie com `gh issue create --repo <repo> --title ... --body-file ...
   --label ...`. Crie labels ausentes só se a confirmação incluir isso.
6. Ao final, liste as URLs criadas e as que foram puladas, com o motivo.

Título: `[EV-001] Mostrar mensagem e ação na busca sem resultados`.
Labels sugeridas: `ux`, `severidade:0`...`severidade:4`, `onda:1`...`onda:3`
e `jornada:<nome-curto>`.

Corpo: problema observado, jornada e etapa, IDs do relatório, solução
proposta, referência, critérios de aceite e como validar.

Cuidados:

- Capturas e relatórios ficam em pastas locais fora do Git. Descreva a
  evidência em texto e cite o caminho local; não envie imagens sem pedido
  explícito.
- Antes de criar issues em repositório público, avise e retire dados de
  clientes, pacientes, URLs internas, e-mails e tokens.
- Não feche, edite ou comente issues existentes sem pedido.

# Constraints

- Não invente achados, jornadas ou evidências; tudo deve vir do relatório e
  dos registros de jornada.
- Diferencie fatos (observados) de hipóteses (efeito, esforço, causa).
- Não altere o código da aplicação.
- Cite referências e padrões que existam nos arquivos de referência.
