---
type: dashboard
tags: [academy/dashboard]
---

# 🧩 Problem Solving Dashboard

> Blocos 🔌 dependem do **Dataview**. Alternativa nativa: [[Problem Database.base]] (views *By Topic*, *By Platform*, *Solved Independently*, *Needs Review*, *Upsolving Queue*, *Unsolved*).

**Navegação:** [[Main Dashboard]] · [[Weakness Dashboard]] · [[Vault Conventions#4. Status de problemas (`status`)]]

## Por status 🔌

```dataview
TABLE WITHOUT ID key AS "Status", length(rows) AS "Qtd"
WHERE type = "problem" AND !contains(file.folder, "15 - Templates")
GROUP BY status
SORT key ASC
```

## Distribuição por nível 🔌

```dataview
TABLE WITHOUT ID key AS "Nível", length(rows) AS "Total", length(filter(rows, (r) => r.status = "Solved Independently" OR r.status = "Mastered")) AS "Indep./Mastered"
WHERE type = "problem" AND !contains(file.folder, "15 - Templates")
GROUP BY difficulty_level
SORT key ASC
```

## Distribuição por plataforma 🔌

```dataview
TABLE WITHOUT ID key AS "Plataforma", length(rows) AS "Total", length(filter(rows, (r) => r.status != "Not Started")) AS "Tentados"
WHERE type = "problem" AND !contains(file.folder, "15 - Templates")
GROUP BY platform
```

## Distribuição por tópico 🔌

```dataview
TABLE WITHOUT ID key AS "Tópico", length(rows) AS "Total", length(filter(rows, (r) => r.status = "Solved Independently")) AS "Independentes", length(filter(rows, (r) => r.editorial_consulted)) AS "Pós-editorial"
WHERE type = "problem" AND !contains(file.folder, "15 - Templates")
GROUP BY primary_topic
SORT length(rows) DESC
```

## Precisam de re-solve 🔌

```dataview
TABLE WITHOUT ID file.link AS "Problema", status AS "Status", review_date AS "Revisar em", difficulty_level AS "Nível"
WHERE type = "problem" AND contains(list("Solved with Hint", "Solved After Editorial", "Needs Re-solving"), status) AND !contains(file.folder, "15 - Templates")
SORT review_date ASC
```

## Resolvidos independentemente (mais recentes) 🔌

```dataview
TABLE WITHOUT ID file.link AS "Problema", difficulty_level AS "Nível", rating AS "Rating", primary_topic AS "Tópico", date_solved AS "Data"
WHERE type = "problem" AND status = "Solved Independently" AND !contains(file.folder, "15 - Templates")
SORT date_solved DESC
LIMIT 20
```
