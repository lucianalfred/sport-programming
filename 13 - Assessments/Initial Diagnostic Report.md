---
type: diagnostic
status: Not Started
date_completed:
placement:
score_b1_theory:
score_b2:
score_b3:
score_b4:
score_b5:
cf_virtual_contest:
cf_virtual_solved:
ac_virtual_contest:
ac_virtual_solved:
cf_handle:
cf_rating_initial:
ac_handle:
ac_rating_initial:
weekday_minutes_available: 90
tags: [academy/diagnostic, academy/deliverable]
---

# Initial Diagnostic Report

> Deliverable de janeiro. Preencha **depois** de concluir a [[Diagnostic Assessment]]. Este relatório é o **ponto de comparação** do [[Annual Assessment|relatório final de dezembro de 2027]] — escreva com honestidade, inclusive o que deu errado.

## 1. Perfil
- Experiência com C++:
- Plataformas e ratings (handle · rating · nº aprox. de problemas):
  - Codeforces:
  - AtCoder:
  - VJudge:
  - LeetCode:
- Contests oficiais já feitos:
- Tópicos que acredito dominar:
- Tópicos que sei que não domino:
- Disponibilidade real (dias úteis / sábado / domingo):

## 2. Resultados por bloco

| Bloco | Pontos | Máx. | Observações |
|---|---|---|---|
| B1 Teoria | | 10 | |
| B2 Implementação | | 6 | |
| B3 Fundamentos | | 7 | |
| B4 Intermediário | | 7 | |
| B5 Avançado | | 3 | |
| B6-CF virtual | | — | contest / rank virtual: |
| B6-AC virtual | | — | contest: |

### Problemas do diagnóstico (preenchido automaticamente — requer Dataview)

```dataview
TABLE WITHOUT ID
  file.link AS "Problema",
  diagnostic_block AS "Bloco",
  difficulty_level AS "Nível",
  primary_topic AS "Tópico",
  status AS "Status",
  time_spent_min AS "Min",
  attempts AS "Subm."
WHERE type = "problem" AND collection = "Diagnostic" AND !contains(file.folder, "15 - Templates")
SORT diagnostic_block ASC, difficulty_level ASC
```

> Sem Dataview: abra a view **Diagnostic** em [[Problem Database.base]] (Bases, plugin nativo) ou consulte as tabelas da [[Diagnostic Assessment]].

### Taxa de resolução por tópico (Dataview)

```dataview
TABLE WITHOUT ID
  key AS "Tópico",
  length(rows) AS "Problemas",
  length(filter(rows, (r) => r.status = "Solved Independently")) AS "Independentes"
WHERE type = "problem" AND collection = "Diagnostic" AND !contains(file.folder, "15 - Templates")
GROUP BY primary_topic
SORT key ASC
```

## 3. Placement

- **Placement:** `P_` (regra aplicada: …)
- Justificativa (2–3 frases):

## 4. Pontos fortes (com evidência)
*(Ex.: "Prefix Sums — resolvi CF 313B e CF 466C sem WA, em 18 e 35 min.")*

1.
2.
3.

## 5. Tópicos que exigem revisão (com evidência)

| Tópico | Evidência (problema + o que aconteceu) | Ação |
|---|---|---|
| | | |

## 6. Padrões de erro observados
*(Use as categorias de [[Vault Conventions#6. Categorias de erro (`mistake_category`)]]. Ex.: "2 × Integer Overflow, 1 × Boundary Condition".)*

## 7. Desempenho em contest
- Gestão de tempo (onde perdi tempo?):
- Ordem de ataque dos problemas:
- Erros de submissão (penalidades):

## 8. Ajustes ao plano
- Faixa de dificuldade inicial: L_ → L_
- Velocidade do Q1 (ver regras de placement):
- Volume semanal alvo (problemas independentes/semana):
- Contests: oficial a cada ___ semanas; virtual ___ por semana.

## 9. Upsolving do diagnóstico
- [ ] Todos os problemas não resolvidos foram upsolvados
- [ ] Mistakes relevantes registrados em `10 - Mistake Journal/`
- [ ] `review_date` definido para todos os problemas com ajuda
