---
type: curriculum-quarter
quarter: Q3
title: "Q3 — Advanced"
status: Not Started
gate: G3
verified_on: 2026-12-16
tags: [curriculum, curriculum/q3]
---

# Q3 — Advanced (jul–set 2027)

**Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]] · [[Contest Dashboard]]

> Grafos avançados, árvores, estruturas de dados (Fenwick, Segment Tree), DP avançada e strings.
>
> **Pergunta que você deve conseguir responder no fim:** “Qual estrutura de dados torna esta query rápida?”

## 1. Módulos
| Mês | Módulo | Tópicos | Problemas | Deliverables |
|---|---|---|---|---|
| julho | [[2027-07 Advanced Graphs\|M07 · Advanced Graphs]] | Shortest Paths, Minimum Spanning Tree, SCC, Bridges and Articulation Points | 18 | Advanced Graph Set, Algorithm Comparison, Advanced Graph Contest |
| agosto | [[2027-08 Trees & Data Structures\|M08 · Trees & Data Structures]] | Tree Algorithms, LCA, Binary Lifting, Fenwick Tree, Segment Tree, Sparse Table, Trie, Euler Tour, HLD | 23 | DS Reference Library, Segment Tree, Fenwick Tree, Tree Challenges |
| setembro | [[2027-09 Advanced DP & Strings\|M09 · Advanced DP & Strings]] | Bitmask DP, Tree DP, Digit DP, DP Optimization, String Hashing, KMP, Z-Function, Suffix Array | 25 | Advanced DP Set, String Library, Q3 Assessment |

## 2. Progresso 🔌
```dataview
TABLE WITHOUT ID file.link AS "Módulo", month AS "Mês", status AS "Status", assessment_result AS "Assessment"
WHERE type = "curriculum-month" AND quarter = "Q3" AND !contains(file.folder, "15 - Templates")
SORT month ASC
```

```dataview
TABLE WITHOUT ID status AS "Status", length(rows) AS "Problemas"
WHERE type = "problem" AND contains(list("2027-07", "2027-08", "2027-09"), curriculum_month) AND !contains(file.folder, "15 - Templates")
GROUP BY status
```

## 3. Progression Gate G3
Q3 Assessment ≥ 70 · Segment Tree (com lazy) e Fenwick de memória em ≤ 25 min · ≥ 3 problemas L3 de árvore/estruturas independentes.

Se o gate não for cumprido, o próximo trimestre começa **em paralelo** com 30% do tempo em revisão (ver [[Annual Roadmap#5. Progression Gates (competência, não calendário)]]).

## 4. Contests abertos / próximos

> [!note] Calendário ainda não publicado
> Em 2026-12-16 nenhuma plataforma havia publicado contests para jul–set 2027. Codeforces e AtCoder anunciam com ~1–3 semanas de antecedência. **Não há datas inventadas aqui**: quando um contest for anunciado, crie a nota com o template [[Open Contest]] em `09 - Contests/Upcoming Contests/` e ele aparece na tabela abaixo.

### Todos os contests registrados neste trimestre 🔌
```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", plan_to_participate AS "Vou?"
WHERE type = "open-contest" AND start_time_utc >= date(2027-07-01) AND start_time_utc < date(2027-10-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

### Séries recorrentes para esta fase
| Série | Plataforma | Frequência típica | Meta nesta fase | Modo |
|---|---|---|---|---|
| AtCoder Beginner Contest (ABC) | AtCoder | Semanal, normalmente sábado 12:00 UTC | A–E | Official |
| Codeforces Div. 2 | Codeforces | Várias por mês | A–C | Official |
| Educational Codeforces Round | Codeforces | ≈ 2 por mês | A–D | Official |
| AtCoder Regular Contest (ARC) | AtCoder | Irregular; rated aprox. 800–2399 (confira em cada contest) | A–B (trilhas P3/P4) | Official |

> Frequências são padrões históricos, não promessas. Fonte de verdade: [Codeforces contests](https://codeforces.com/contests) · [AtCoder contests](https://atcoder.jp/contests/) · [clist.by](https://clist.by/).

## 5. Virtual contests da fase
| Mês | Contest | Plataforma | Objetivo |
|---|---|---|---|
| julho | [Codeforces Round 529 (Div. 3)](https://codeforces.com/contest/1095) | Codeforces | F é MST — Advanced Graph Contest. |
| julho | [Educational Codeforces Round 54 (Rated for Div. 2)](https://codeforces.com/contest/1076) | Codeforces | D é Dijkstra + árvore de caminhos mínimos. |
| julho | [Codeforces Round 677 (Div. 3)](https://codeforces.com/contest/1433) | Codeforces | G é all-pairs Dijkstra. |
| agosto | [Codeforces Round 629 (Div. 3)](https://codeforces.com/contest/1328) | Codeforces | E é LCA/árvore. |
| agosto | [Codeforces Round 527 (Div. 3)](https://codeforces.com/contest/1092) | Codeforces | F é rerooting (ponte para setembro). |
| agosto | Topic Contest: Range Queries | VJudge | 6 problemas CSES Range Queries ainda não abertos. |
| setembro | [Codeforces Round 527 (Div. 3)](https://codeforces.com/contest/1092) | Codeforces | F (Tree with Maximum Cost) — rerooting. |
| setembro | [Codeforces Round 578 (Div. 2)](https://codeforces.com/contest/1200) | Codeforces | E (Compress Words) — KMP/hashing. |
| setembro | [Educational DP Contest (M–Z)](https://atcoder.jp/contests/dp) | AtCoder | Coleção para fechar o Gate G2/G3 (≥ 12 resolvidos no total). |
