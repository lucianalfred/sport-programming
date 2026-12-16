---
type: dashboard
tags: [academy/dashboard]
---

# 🏁 Contest Dashboard

> Blocos 🔌 dependem do **Dataview**. Status de contests futuros **envelhece**: confira sempre `verified_on` e a página oficial antes de agir. O sistema completo de contests (calendário, descoberta, histórico) é a **Fase 5**.

**Navegação:** [[Main Dashboard]] · [[Contest Report]] · [[Virtual Contest]] · [[Open Contest]]
**Calendários oficiais:** [Codeforces](https://codeforces.com/contests) · [AtCoder](https://atcoder.jp/contests/) · [VJudge](https://vjudge.net/contest)

## Próximos / ao vivo 🔌

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", registration_status AS "Inscrição", verified_on AS "Verificado em"
WHERE type = "open-contest" AND contains(list("UPCOMING", "OPEN", "LIVE", "UNCONFIRMED"), contest_status) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## Histórico de contests 🔌

```dataview
TABLE WITHOUT ID file.link AS "Contest", date AS "Data", platform AS "Plataforma", participation_mode AS "Modo", problems_solved AS "Resolvidos", problems_attempted AS "Tentados", rank AS "Rank", post_contest_analysis AS "Análise feita?"
WHERE (type = "contest" OR type = "virtual-contest") AND !contains(file.folder, "15 - Templates")
SORT date DESC
```

## Progressão de rating (apenas oficiais) 🔌

```dataview
TABLE WITHOUT ID date AS "Data", platform AS "Plataforma", file.link AS "Contest", rating_before AS "Antes", rating_after AS "Depois", (rating_after - rating_before) AS "Δ"
WHERE type = "contest" AND participation_mode = "Official" AND rating_after AND !contains(file.folder, "15 - Templates")
SORT date ASC
```

## Virtual contests 🔌

```dataview
TABLE WITHOUT ID file.link AS "Virtual", date AS "Data", topic AS "Tópico", problems_solved AS "Resolvidos", problems_total AS "Total", upsolving_status AS "Upsolving"
WHERE type = "virtual-contest" AND !contains(file.folder, "15 - Templates")
SORT date DESC
```

## Fila de upsolving 🔌

```dataview
TABLE WITHOUT ID file.link AS "Contest", date AS "Data", upsolving_status AS "Upsolving", post_contest_analysis AS "Análise"
WHERE (type = "contest" OR type = "virtual-contest") AND (upsolving_status != "Done" OR !post_contest_analysis) AND !contains(file.folder, "15 - Templates")
SORT date ASC
```

> Lembrete: um contest **não está completo** até `post_contest_analysis: true` e `upsolving_status: Done`.
