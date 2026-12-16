---
type: curriculum-month
module: M07
month: 2027-07
quarter: Q3
status: Not Started
prerequisites: ["BFS", "DFS", "DSU"]
topics: ["Shortest Paths", "Minimum Spanning Tree", "SCC", "Bridges and Articulation Points"]
deliverables: ["Advanced Graph Set", "Algorithm Comparison", "Advanced Graph Contest"]
assessment_result:
problems_listed: 18
verified_on: 2026-12-16
tags: [curriculum, curriculum/q3]
---

# M07 · Advanced Graphs (julho 2027)

**Trimestre:** [[Q3 Overview|Q3 — Advanced]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q3 Overview]].

## 1. Learning Objectives
- [ ] Dijkstra (O(m log n)) com `priority_queue` e a checagem `if (d > dist[u]) continue`.
- [ ] Bellman-Ford para arestas negativas e detecção de ciclo negativo; Floyd-Warshall para all-pairs.
- [ ] MST com Kruskal (DSU) e Prim.
- [ ] SCC (Kosaraju ou Tarjan) e condensation graph (DAG de componentes).
- [ ] Bridges e articulation points com `tin`/`low`.
- [ ] Escrever a **Algorithm Comparison**: quando usar cada algoritmo de shortest path.

## 2. Main Topics & Subtopics
- **Shortest Paths**
    - Dijkstra
    - 0-1 BFS
    - Bellman-Ford + ciclo negativo
    - Floyd-Warshall
    - Estado estendido (Dijkstra em `(v, usado_cupom)`)
- **Minimum Spanning Tree**
    - Kruskal + DSU
    - Prim
    - Propriedade de corte/ciclo
- **SCC**
    - Kosaraju
    - Tarjan
    - Condensation + DP no DAG
- **Bridges and Articulation Points**
    - `tin`/`low`
    - Arestas paralelas

## 3. Prerequisites
- BFS
- DFS
- DSU
- Módulo anterior: [[2027-06 Graph Fundamentals]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| Shortest Paths | [CP-Algorithms — Dijkstra](https://cp-algorithms.com/graph/dijkstra.html) · [Bellman-Ford](https://cp-algorithms.com/graph/bellman_ford.html) · [Floyd-Warshall](https://cp-algorithms.com/graph/all-pair-shortest-path-floyd-warshall.html) · [USACO Guide — Shortest Paths](https://usaco.guide/gold/shortest-paths) |
| Minimum Spanning Tree | [CP-Algorithms — Kruskal + DSU](https://cp-algorithms.com/graph/mst_kruskal_with_dsu.html) · [Prim](https://cp-algorithms.com/graph/mst_prim.html) · [USACO Guide — MST](https://usaco.guide/gold/mst) |
| SCC | [CP-Algorithms — SCC](https://cp-algorithms.com/graph/strongly-connected-components.html) |
| Bridges / Articulation Points | [CP-Algorithms — Bridges](https://cp-algorithms.com/graph/bridge-searching.html) · [Cut points](https://cp-algorithms.com/graph/cutpoints.html) |
| Visão geral | [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — caps. 13, 15, 17 |

## 5. C++ Implementation Exercises
- [ ] Dijkstra com reconstrução do caminho (CF 20C — já está no DB: [[CF 20C - Dijkstra]]).
- [ ] Bellman-Ford que imprime o ciclo negativo (CSES 1197).
- [ ] Kruskal e Prim no mesmo grafo; comparar resultados e tempo.
- [ ] Kosaraju + condensation + DP de soma máxima no DAG (CSES 1686).
- [ ] Algorithm Comparison: tabela com complexidade, pesos negativos, all-pairs, quando usar.

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | CSES 1671 — Shortest Routes I | CSES | CSES Problem Set | — | L2 | Shortest Paths | [abrir](https://cses.fi/problemset/task/1671) |
| 2 | CSES 1675 — Road Reparation | CSES | CSES Problem Set | — | L2 | Minimum Spanning Tree | [abrir](https://cses.fi/problemset/task/1675) |
| 3 | CSES 1672 — Shortest Routes II | CSES | CSES Problem Set | — | L3 | Shortest Paths | [abrir](https://cses.fi/problemset/task/1672) |
| 4 | CSES 1673 — High Score | CSES | CSES Problem Set | — | L3 | Shortest Paths | [abrir](https://cses.fi/problemset/task/1673) |
| 5 | CSES 1195 — Flight Discount | CSES | CSES Problem Set | — | L3 | Shortest Paths | [abrir](https://cses.fi/problemset/task/1195) |
| 6 | CSES 1197 — Cycle Finding | CSES | CSES Problem Set | — | L3 | Shortest Paths | [abrir](https://cses.fi/problemset/task/1197) |
| 7 | CSES 1682 — Flight Routes Check | CSES | CSES Problem Set | — | L3 | SCC | [abrir](https://cses.fi/problemset/task/1682) |
| 8 | CSES 1683 — Planets and Kingdoms | CSES | CSES Problem Set | — | L3 | SCC | [abrir](https://cses.fi/problemset/task/1683) |
| 9 | CSES 2076 — Necessary Roads | CSES | CSES Problem Set | — | L3 | Bridges and Articulation Points | [abrir](https://cses.fi/problemset/task/2076) |
| 10 | CSES 2077 — Necessary Cities | CSES | CSES Problem Set | — | L3 | Bridges and Articulation Points | [abrir](https://cses.fi/problemset/task/2077) |
| 11 | CF 505B — Mr. Kitayuta's Colorful Graph | Codeforces | Codeforces Round 286 (Div. 2) | 1400 | L3 | DSU | [abrir](https://codeforces.com/problemset/problem/505/B) |
| 12 | CF 427C — Checkposts | Codeforces | Codeforces Round 244 (Div. 2) | 1700 | L3 | SCC | [abrir](https://codeforces.com/problemset/problem/427/C) |
| 13 | CSES 1686 — Coin Collector | CSES | CSES Problem Set | — | L4 | SCC | [abrir](https://cses.fi/problemset/task/1686) |
| 14 | CF 1076D — Edge Deletion | Codeforces | Educational Codeforces Round 54 (Rated for Div. 2) | 1800 | L4 | Shortest Paths | [abrir](https://codeforces.com/problemset/problem/1076/D) |
| 15 | CF 1095F — Make It Connected | Codeforces | Codeforces Round 529 (Div. 3) | 1900 | L4 | Minimum Spanning Tree | [abrir](https://codeforces.com/problemset/problem/1095/F) |
| 16 | CF 118E — Bertown roads | Codeforces | Codeforces Beta Round 89 (Div. 2) | 2000 | L4 | Bridges and Articulation Points | [abrir](https://codeforces.com/problemset/problem/118/E) |
| 17 | CF 449B — Jzzhu and Cities | Codeforces | Codeforces Round 257 (Div. 1) | 2000 | L4 | Shortest Paths | [abrir](https://codeforces.com/problemset/problem/449/B) |
| 18 | CF 1433G — Reducing Delivery Cost | Codeforces | Codeforces Round 677 (Div. 3) | 2100 | L4 | Shortest Paths | [abrir](https://codeforces.com/problemset/problem/1433/G) |

**Distribuição:** L2: 2 · L3: 10 · L4: 6 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Codeforces Round 529 (Div. 3) | Codeforces | 120 min | F é MST — Advanced Graph Contest. | [abrir](https://codeforces.com/contest/1095) |
| 2 | Educational Codeforces Round 54 (Rated for Div. 2) | Codeforces | 120 min | D é Dijkstra + árvore de caminhos mínimos. | [abrir](https://codeforces.com/contest/1076) |
| 3 | Codeforces Round 677 (Div. 3) | Codeforces | 120 min | G é all-pairs Dijkstra. | [abrir](https://codeforces.com/contest/1433) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q3 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-07-01) AND start_time_utc < date(2027-08-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Dijkstra + 0-1 BFS | CSES 1671/1195, CF 20C, 1076D |
| 2 | Bellman-Ford + Floyd | CSES 1672/1673/1197, CF 449B |
| 3 | MST | CSES 1675, CF 1095F, 505B; Kruskal × Prim |
| 4 | SCC + bridges | CSES 1682/1683/1686/2076/2077, CF 427C, 118E; virtual 1095 |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] Advanced Graph Set
- [ ] Algorithm Comparison
- [ ] Advanced Graph Contest

## 10. Monthly Assessment
- **Advanced Graph Contest:** virtual [Codeforces Round 529 (Div. 3)](https://codeforces.com/contest/1095) — meta ≥ 5.
- **Implementação:** Dijkstra + Kruskal de memória em ≤ 15 min.
- **Explicação:** Algorithm Comparison entregue.
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 12 problemas resolvidos, ≥ 50% independentes.
- [ ] Algorithm Comparison escrita.
- [ ] Dijkstra, Bellman-Ford, Kruskal, SCC na Code Library.

**Próximo módulo →** [[2027-08 Trees & Data Structures]]
