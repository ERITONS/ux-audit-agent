# Exemplo fictício de plano de evolução

**Este documento é ilustrativo.** Deriva do [relatório fictício](relatorio-ficticio.md);
os achados UX-002 e UX-003 foram acrescentados aqui só para mostrar a
priorização e não fazem parte daquele relatório. Nada foi observado em um
produto real.

## 1. Origem

- Relatório: `reports/relatorio-ficticio.md` (Agenda Exemplo, `http://localhost:3000`).
- Jornadas: `journeys/J01-localizar-agendamento.md`.
- Persona: recepcionista no primeiro uso. Viewports: 1440×900 e 390×844.
- Design system de referência: IBM Carbon (sistema operacional com tabelas).

## 2. Resumo

- 1 jornada, concluída com atritos.
- 3 atritos: 0 de severidade 4, 1 de severidade 3, 2 de severidade 2.
- 3 itens de evolução: 2 na onda 1, 1 na onda 2.

## 3. Jornadas

### J01: localizar e consultar um agendamento

| Etapa | Jornada atual | Atritos | Jornada proposta | Justificativa |
| --- | --- | --- | --- | --- |
| 1 | Abrir a lista de agendamentos | — | Mantida | — |
| 2 | Buscar pelo nome; sem resultado, área em branco | UX-001 (2) | Busca sem resultado mostra mensagem e ação para limpar | Nielsen #1; padrão [estado vazio](../.agents/skills/ux-audit/references/padroes-saas/padroes/estado-vazio.md) |
| 3 | Rolar até achar a data, sem filtro | UX-002 (3) | Unida à etapa 2: filtro por data junto da busca | Hick-Hyman; Carbon, tabelas de dados |
| 4 | Abrir o detalhe; no mobile, o botão Voltar tem 20 px | UX-003 (2) | Mantida, com alvo de toque adequado | WCAG 2.5.8; Material, 48 dp |

Resultado esperado: de 4 para 3 etapas, sem área em branco e com saída clara
no mobile. Essa é uma hipótese a validar.

## 4. Itens de evolução

### Onda 1: correções rápidas

**EV-001: Mostrar mensagem e ação na busca sem resultados**

- Jornadas: J01, etapa 2. Origem: UX-001. Evidência: não anexada (exemplo).
- Fato: a busca sem resultados mostra a área vazia.
- Hipótese de efeito: menos dúvida se a busca falhou.
- Solução: título "Nenhum agendamento para '<termo>'", frase de orientação e
  botão "Limpar busca". Referência: padrão de estado vazio; Nielsen #1.
- Esforço: P (hipótese).
- Aceite: buscar um nome inexistente mostra o termo buscado, a orientação e
  o botão, e o leitor de tela anuncia a mensagem (WCAG 4.1.3).
- Validação: nova execução de `ux-audit` na J01.

**EV-002: Aumentar o alvo do botão Voltar no detalhe (mobile)**

- Jornadas: J01, etapa 4. Origem: UX-003.
- Solução: área de toque de pelo menos 44×44 px. Referência: WCAG 2.5.8
  (mínimo 24 px), Apple HIG e Material.
- Esforço: P (hipótese). Aceite: alvo medido ≥ 44×44 px em 390×844.

### Onda 2: melhorias estruturais

**EV-003: Adicionar filtro por data junto da busca**

- Jornadas: J01, etapas 2 e 3. Origem: UX-002.
- Solução: barra de ferramentas da tabela com busca e filtro de data, e
  filtros ativos visíveis. Referência: IBM Carbon, tabelas de dados;
  Hick-Hyman.
- Esforço: M (hipótese).
- Aceite: localizar um agendamento de uma data específica sem rolar a
  lista; filtros ativos visíveis e removíveis.
- Validação: percurso cognitivo da J01 e teste com 5 recepcionistas.

## 5. Medição e validação

- Onda 1: sucesso na tarefa da J01 em nova auditoria, sem achados de
  severidade ≥ 2 nas etapas 2 e 4.
- Onda 2 (HEART, sucesso na tarefa): meta de reduzir o tempo para localizar
  um agendamento; sinal: tempo entre abrir a lista e abrir o detalhe. Sem
  linha de base: medir antes de implementar.

## 6. Lacunas e hipóteses

- Jornadas de criar e remarcar agendamento não foram percorridas.
- Estado de erro de rede na busca não foi testado.
- O esforço estimado precisa ser confirmado pelo time de desenvolvimento.

## Prévia de issue (trecho de `plans/issues-AAAA-MM-DD.md`)

```text
Título: [EV-001] Mostrar mensagem e ação na busca sem resultados
Labels: ux, severidade:2, onda:1, jornada:localizar-agendamento
Duplicata: nenhuma encontrada

## Problema observado
Na J01, etapa 2, a busca sem resultados mostra a área vazia (UX-001).
Evidência: screenshots/ux-001-busca-vazia.png (local, não anexada).

## Solução proposta
Mensagem com o termo buscado, orientação e botão "Limpar busca".
Referência: Nielsen #1; padrão de estado vazio.

## Critérios de aceite
- [ ] Busca inexistente mostra o termo, a orientação e o botão.
- [ ] A mensagem é anunciada por leitor de tela.

## Como validar
Nova execução de ux-audit na jornada J01.
```
