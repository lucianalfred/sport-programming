---
type: dashboard
tags: [academy/dashboard]
---

# 🧯 Weakness Dashboard

> Blocos 🔌 dependem do **Dataview**. Esta é a nota que define o que você treina a seguir: tópicos e erros que **se repetem** têm prioridade sobre conteúdo novo.

**Navegação:** [[Main Dashboard]] · [[Mistake Journal Entry]] · [[Learning Methodology#8. Revisão espaçada (Spaced Re-solving)]]

## Erros por categoria 🔌
*(Categorias com ≥ 3 ocorrências = fraqueza estrutural → criar exercício dirigido.)*

```dataview
TABLE WITHOUT ID key AS "Categoria", length(rows) AS "Ocorrências", rows.file.link AS "Entradas"
WHERE type = "mistake" AND !contains(file.folder, "15 - Templates")
GROUP BY mistake_category
SORT length(rows) DESC
```

## Erros repetidos 🔌

```dataview
TABLE WITHOUT ID file.link AS "Mistake", mistake_category AS "Categoria", problem AS "Problema", review_date AS "Revisar"
WHERE type = "mistake" AND repeated = true AND !contains(file.folder, "15 - Templates")
SORT date DESC
```

## Tópicos que exigem revisão 🔌
*(Problemas tentados e não resolvidos independentemente, por tópico.)*

```dataview
TABLE WITHOUT ID key AS "Tópico", length(rows) AS "Qtd", rows.file.link AS "Problemas"
WHERE type = "problem" AND contains(list("Attempting", "Solved with Hint", "Solved After Editorial", "Needs Re-solving"), status) AND !contains(file.folder, "15 - Templates")
GROUP BY primary_topic
SORT length(rows) DESC
```

## Problemas não resolvidos (tentados) 🔌

```dataview
TABLE WITHOUT ID file.link AS "Problema", difficulty_level AS "Nível", primary_topic AS "Tópico", attempts AS "Subm.", time_spent_min AS "Min"
WHERE type = "problem" AND status = "Attempting" AND !contains(file.folder, "15 - Templates")
SORT time_spent_min DESC
```

## Problemas de contest que falharam 🔌

```dataview
TABLE WITHOUT ID file.link AS "Problema", contest_name AS "Contest", status AS "Status", upsolving_required AS "Upsolve?"
WHERE type = "problem" AND virtual_contest = true AND status != "Solved Independently" AND status != "Mastered" AND !contains(file.folder, "15 - Templates")
```

## Conceitos a reforçar (manual)
| Conceito | Evidência | Plano | Prazo |
|---|---|---|---|
| | | | |
