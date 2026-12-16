---
type: dashboard
current_month: 2027-01
current_quarter: Q1 - Foundations
current_module: Diagnostic & C++ for CP
current_topic: Diagnostic Assessment
current_challenge:
placement:
cf_handle:
cf_rating:
ac_handle:
ac_rating:
next_training: Fazer B0 + B1 da Diagnostic Assessment
tags:
  - academy/dashboard
---

# 🏠 Main Dashboard

> [!info] Como usar
> **Os campos de estado ficam nas propriedades desta nota** (painel acima) — atualize-os manualmente no início de cada semana. Eles funcionam sem plugins.
> Blocos marcados com 🔌 dependem do plugin da comunidade **Dataview**. Sem ele, use [[Problem Database.base]] (Bases, nativo).

**Navegação:** [[Academy Guide]] · [[Annual Roadmap]] · [[Learning Methodology]] · [[Vault Conventions]]
**Dashboards:** [[Learning Dashboard]] · [[Contest Dashboard]] · [[Problem Solving Dashboard]] · [[Weakness Dashboard]]
**Agora:** [[Diagnostic Assessment]] → [[Initial Diagnostic Report]]

---

## 📍 Estado atual 🔌

| | |
|---|---|
| Mês | `= this.current_month` |
| Trimestre | `= this.current_quarter` |
| Módulo | `= this.current_module` |
| Tópico | `= this.current_topic` |
| Challenge | `= this.current_challenge` |
| Placement | `= this.placement` |
| Rating Codeforces | `= this.cf_rating` |
| Rating AtCoder | `= this.ac_rating` |
| **Próximo treino** | `= this.next_training` |

## 📊 Números gerais 🔌

```dataview
TABLE WITHOUT ID
  length(rows) AS "Problemas no DB",
  length(filter(rows, (r) => r.status != "Not Started")) AS "Tentados",
  length(filter(rows, (r) => r.status = "Solved Independently" OR (r.status = "Mastered" AND !r.hints_used AND !r.editorial_consulted))) AS "✅ Independentes",
  length(filter(rows, (r) => r.status = "Solved with Hint")) AS "Com hint",
  length(filter(rows, (r) => r.status = "Solved After Editorial")) AS "Pós-editorial",
  length(filter(rows, (r) => r.status = "Mastered")) AS "Mastered"
WHERE type = "problem" AND !contains(file.folder, "15 - Templates")
GROUP BY true
```

## 📅 Progresso semanal (últimos 7 dias) 🔌

```dataview
TABLE WITHOUT ID file.link AS "Dia", minutes_done AS "Min", problems_attempted AS "Tentados", problems_solved_independently AS "Indep.", reviews_done AS "Revisões"
WHERE type = "daily-review" AND date >= date(today) - dur(7 days)
SORT date ASC
```

## 🔁 Revisões pendentes (review_date ≤ hoje) 🔌

```dataview
TABLE WITHOUT ID file.link AS "Problema", status AS "Status", review_date AS "Revisar em", primary_topic AS "Tópico"
WHERE type = "problem" AND review_date AND review_date <= date(today) AND status != "Mastered" AND !contains(file.folder, "15 - Templates")
SORT review_date ASC
LIMIT 15
```

## 🧯 Tópicos mais fracos 🔌
*(Tópicos com mais problemas não resolvidos independentemente, entre os já tentados.)*

```dataview
TABLE WITHOUT ID key AS "Tópico", length(rows) AS "Problemas não-independentes"
WHERE type = "problem" AND contains(list("Attempting", "Solved with Hint", "Solved After Editorial", "Needs Re-solving"), status) AND !contains(file.folder, "15 - Templates")
GROUP BY primary_topic
SORT length(rows) DESC
LIMIT 5
```

## 🏁 Contests recentes 🔌

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", participation_mode AS "Modo", problems_solved AS "Resolvidos", rating_after AS "Rating", upsolving_status AS "Upsolving"
WHERE (type = "contest" OR type = "virtual-contest") AND !contains(file.folder, "15 - Templates")
SORT date DESC
LIMIT 5
```

## ✅ Checklist da semana (sem plugin)

- [ ] 5 dias de [[Daily Training]]
- [ ] 1 contest (oficial ou virtual) + post-contest analysis
- [ ] 1 sessão dedicada de upsolving
- [ ] 1 sessão mixed-topic de revisão
- [ ] [[Weekly Review]] no domingo
