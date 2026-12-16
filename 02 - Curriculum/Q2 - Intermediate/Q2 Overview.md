---
type: curriculum-quarter
quarter: Q2
title: "Q2 — Intermediate"
status: Not Started
gate: G2
verified_on: 2026-12-16
tags: [curriculum, curriculum/q2]
---

# Q2 — Intermediate (abr–jun 2027)

**Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]] · [[Contest Dashboard]]

> Greedy avançado, binary search on answer, Dynamic Programming e fundamentos de grafos.
>
> **Pergunta que você deve conseguir responder no fim:** “Qual é o estado da DP? / Isto é um grafo? Quais são os vértices e as arestas?”

## 1. Módulos
| Mês | Módulo | Tópicos | Problemas | Deliverables |
|---|---|---|---|---|
| abril | [[2027-04 Advanced Greedy & Binary Search\|M04 · Advanced Greedy & Binary Search]] | Greedy, Binary Search on Answer, Coordinate Compression, Sweep Line | 19 | Greedy Set, Binary Search on Answer Lab, Greedy Contest Assessment |
| maio | [[2027-05 DP Fundamentals\|M05 · DP Fundamentals]] | Dynamic Programming, Knapsack, LIS, LCS | 26 | DP Notebook, DP Pattern Collection, DP Set, AtCoder Educational DP Contest (A–L) |
| junho | [[2027-06 Graph Fundamentals\|M06 · Graph Fundamentals]] | Graph Traversal, BFS, DFS, Topological Sort, DSU, Shortest Paths | 17 | Graph Library, Traversal Challenges, Graph Virtual Contest, Q2 Assessment |

## 2. Progresso 🔌
```dataview
TABLE WITHOUT ID file.link AS "Módulo", month AS "Mês", status AS "Status", assessment_result AS "Assessment"
WHERE type = "curriculum-month" AND quarter = "Q2" AND !contains(file.folder, "15 - Templates")
SORT month ASC
```

```dataview
TABLE WITHOUT ID status AS "Status", length(rows) AS "Problemas"
WHERE type = "problem" AND contains(list("2027-04", "2027-05", "2027-06"), curriculum_month) AND !contains(file.folder, "15 - Templates")
GROUP BY status
```

## 3. Progression Gate G2
Q2 Assessment ≥ 70 · AtCoder Educational DP Contest: ≥ 12 problemas (A–Z) resolvidos, ≥ 8 independentes · BFS/DFS/DSU/topological sort de memória.

Se o gate não for cumprido, o próximo trimestre começa **em paralelo** com 30% do tempo em revisão (ver [[Annual Roadmap#5. Progression Gates (competência, não calendário)]]).

## 4. Contests abertos / próximos

> [!note] Calendário ainda não publicado
> Em 2026-12-16 nenhuma plataforma havia publicado contests para abr–jun 2027. Codeforces e AtCoder anunciam com ~1–3 semanas de antecedência. **Não há datas inventadas aqui**: quando um contest for anunciado, crie a nota com o template [[Open Contest]] em `09 - Contests/Upcoming Contests/` e ele aparece na tabela abaixo.

### Todos os contests registrados neste trimestre 🔌
```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", plan_to_participate AS "Vou?"
WHERE type = "open-contest" AND start_time_utc >= date(2027-04-01) AND start_time_utc < date(2027-07-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

### Séries recorrentes para esta fase
| Série | Plataforma | Frequência típica | Meta nesta fase | Modo |
|---|---|---|---|---|
| AtCoder Beginner Contest (ABC) | AtCoder | Semanal, normalmente sábado 12:00 UTC | A–D; E como stretch | Official |
| Codeforces Div. 3 | Codeforces | ≈ 2–4 por mês | A–E | Official |
| Educational Codeforces Round | Codeforces | ≈ 2 por mês | A–C | Official |
| Codeforces Div. 2 | Codeforces | Várias por mês | A–B (C stretch) | Official |

> Frequências são padrões históricos, não promessas. Fonte de verdade: [Codeforces contests](https://codeforces.com/contests) · [AtCoder contests](https://atcoder.jp/contests/) · [clist.by](https://clist.by/).

## 5. Virtual contests da fase
| Mês | Contest | Plataforma | Objetivo |
|---|---|---|---|
| abril | [Codeforces Round 506 (Div. 3)](https://codeforces.com/contest/1029) | Codeforces | Sweep line / intervalos (C) — foco do mês. |
| abril | [Codeforces Round 881 (Div. 3)](https://codeforces.com/contest/1843) | Codeforces | Binary search on answer (E). |
| abril | [Educational Codeforces Round 131 (Rated for Div. 2)](https://codeforces.com/contest/1701) | Codeforces | 1º Educational: formato ICPC com penalidade por hack. |
| maio | [Educational DP Contest (A–L)](https://atcoder.jp/contests/dp) | AtCoder | Não é cronometrado: é a coleção-guia do mês (e do Gate G2). |
| maio | Topic Contest: DP Classics | VJudge | 6 problemas CSES/CF da tabela ainda não abertos, 150 min. |
| maio | [Codeforces Round 479 (Div. 3)](https://codeforces.com/contest/977) | Codeforces | F (Consecutive Subsequence) é DP com map. |
| junho | [Codeforces Round 656 (Div. 3)](https://codeforces.com/contest/1385) | Codeforces | E é topological sort — Graph Virtual Contest. |
| junho | [Educational Codeforces Round 65 (Rated for Div. 2)](https://codeforces.com/contest/1167) | Codeforces | C é DSU. |
| junho | Topic Contest: Graph Traversal | VJudge | 6 problemas CSES Graph Algorithms ainda não abertos. |
