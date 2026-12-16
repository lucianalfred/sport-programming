---
type: dashboard
tags: [academy/dashboard]
---

# 📚 Learning Dashboard

> Blocos 🔌 dependem do **Dataview**. Os 12 módulos (`type: curriculum-month`) estão em `02 - Curriculum/` — índice: [[Curriculum Overview]]. Notas de treino por tópico (`type: topic-training`) você cria com o template [[Topic-Based Training]].

**Navegação:** [[Main Dashboard]] · [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Methodology]]

## Progresso do currículo 🔌

```dataview
TABLE WITHOUT ID file.link AS "Módulo", month AS "Mês", quarter AS "Trimestre", status AS "Status", assessment_result AS "Assessment"
WHERE type = "curriculum-month" AND !contains(file.folder, "15 - Templates")
SORT month ASC
```

## Tópicos por status 🔌

```dataview
TABLE WITHOUT ID key AS "Status", length(rows) AS "Tópicos", rows.file.link AS "Notas"
WHERE type = "topic-training" AND !contains(file.folder, "15 - Templates")
GROUP BY status
```

## Maestria por tópico 🔌

```dataview
TABLE WITHOUT ID file.link AS "Tópico", curriculum_month AS "Mês", learning_stage AS "Stage", completed_problems AS "Feitos", independent_problems AS "Indep.", target_problems AS "Meta", mastery_percentage AS "Maestria %"
WHERE type = "topic-training" AND !contains(file.folder, "15 - Templates")
SORT curriculum_month ASC
```

## Assessments pendentes 🔌

```dataview
TABLE WITHOUT ID file.link AS "Assessment", assessment_scope AS "Escopo", date AS "Data", result AS "Resultado"
WHERE (type = "assessment" OR type = "diagnostic") AND !result AND !contains(file.folder, "15 - Templates")
SORT date ASC
```

## Materiais de estudo 🔌

```dataview
TABLE WITHOUT ID file.link AS "Recurso", resource_type AS "Tipo", learning_stage AS "Estágio", primary_for_topics AS "Primário para"
WHERE type = "resource" AND !contains(file.folder, "15 - Templates")
SORT file.name ASC
```

## Metas do mês (manual, sem plugin)
- [ ] 
