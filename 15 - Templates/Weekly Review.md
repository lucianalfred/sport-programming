---
type: weekly-review
week:
date: {{date}}
days_trained:
problems_attempted:
problems_independent:
problems_with_help:
contests:
reviews_done:
upsolving_queue_size:
focus_next_week:
tags: [review/weekly]
---

# Weekly Review — {{title}}

## Números da semana
| Métrica | Valor | Meta |
|---|---|---|
| Dias treinados | | ≥ 5 |
| Problemas independentes | | |
| Problemas com ajuda | | |
| Re-solves feitos | | |
| Contests (oficial/virtual) | | ≥ 1 |
| Fila de upsolving | | ≤ 15 |

### Problemas desta semana (Dataview)
```dataview
TABLE WITHOUT ID file.link AS "Problema", difficulty_level AS "Nível", primary_topic AS "Tópico", status AS "Status"
WHERE type = "problem" AND date_started >= date(today) - dur(7 days) AND !contains(file.folder, "15 - Templates")
SORT date_started ASC
```

## O que funcionou

## O que não funcionou

## Erros repetidos
*(Ver [[Weakness Dashboard]].)*

## Progresso no tópico atual (Stage 1–6)

## Ajustes para a próxima semana
