---
type: curriculum-month
module: M06
month: 2027-06
quarter: Q2
status: Not Started
prerequisites: ["Recursion", "C++ STL"]
topics: ["Graph Traversal", "BFS", "DFS", "Topological Sort", "DSU", "Shortest Paths"]
deliverables: ["Graph Library", "Traversal Challenges", "Graph Virtual Contest", "Q2 Assessment"]
assessment_result:
problems_listed: 17
verified_on: 2026-12-16
tags: [curriculum, curriculum/q2]
---

# M06 · Graph Fundamentals (junho 2027)

**Trimestre:** [[Q2 Overview|Q2 — Intermediate]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q2 Overview]].

## 1. Learning Objectives
- [ ] Modelar o problema como grafo: o que são vértices e arestas?
- [ ] Implementar BFS (distâncias em grafo não ponderado, grid) e DFS (componentes, ciclos) de memória.
- [ ] Checar bipartição e encontrar ciclos com reconstrução.
- [ ] Topological sort (Kahn e DFS) e detectar ciclo em DAG.
- [ ] DSU com path compression + union by size.
- [ ] Passar no **Gate G2** (ver [[Q2 Overview]]).

## 2. Main Topics & Subtopics
- **Representação**
    - Lista de adjacência vs matriz
    - Grids como grafos (4/8 vizinhos)
- **BFS**
    - Distância mínima não ponderada
    - Multi-source BFS
    - Reconstrução do caminho com `parent`
- **DFS**
    - Componentes conexas
    - Detecção de ciclos (cores)
    - Bipartição
- **Topological Sort**
    - Kahn (in-degree)
    - DFS pós-ordem
    - DP em DAG
- **DSU**
    - Path compression + union by size
    - Contagem de componentes online
- **Shortest Paths**
    - Prévia: Dijkstra com `priority_queue` (aprofundado em julho)

## 3. Prerequisites
- Recursion
- C++ STL
- Módulo anterior: [[2027-05 DP Fundamentals]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| BFS / DFS | [CP-Algorithms — BFS](https://cp-algorithms.com/graph/breadth-first-search.html) · [DFS](https://cp-algorithms.com/graph/depth-first-search.html) · [USACO Guide — Flood Fill](https://usaco.guide/silver/flood-fill) |
| Ciclos / Bipartição | [CP-Algorithms — Finding cycle](https://cp-algorithms.com/graph/finding-cycle.html) · [Bipartite check](https://cp-algorithms.com/graph/bipartite-check.html) |
| Topological Sort | [CP-Algorithms — Topological Sort](https://cp-algorithms.com/graph/topological-sort.html) · [USACO Guide — Topological Sort](https://usaco.guide/gold/toposort) |
| DSU | [CP-Algorithms — DSU](https://cp-algorithms.com/data_structures/disjoint_set_union.html) · [USACO Guide — DSU](https://usaco.guide/gold/dsu) |
| Intuição | [[Entendendo Algoritmos - Um Guia Ilustrado Para Programadores e Outros Curiosos - Autor (Aditya Y. Bhargava).pdf\|Entendendo Algoritmos]] — caps. 6 (BFS) e 7 (Dijkstra) · [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — caps. 11–12 |

## 5. C++ Implementation Exercises
- [ ] Graph Library: BFS, DFS iterativa e recursiva, DSU, Kahn — todos testados em CSES.
- [ ] BFS em grid com reconstrução do caminho (CSES 1193).
- [ ] Detectar e imprimir um ciclo em grafo não direcionado e em direcionado.
- [ ] DSU: comparar com e sem path compression em 10⁶ operações.

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | CF 115A — Party | Codeforces | Codeforces Beta Round 87 (Div. 1 Only) | 900 | L1 | DFS | [abrir](https://codeforces.com/problemset/problem/115/A) |
| 2 | CSES 1192 — Counting Rooms | CSES | CSES Problem Set | — | L2 | DFS | [abrir](https://cses.fi/problemset/task/1192) |
| 3 | CSES 1666 — Building Roads | CSES | CSES Problem Set | — | L2 | DFS | [abrir](https://cses.fi/problemset/task/1666) |
| 4 | CSES 1667 — Message Route | CSES | CSES Problem Set | — | L2 | BFS | [abrir](https://cses.fi/problemset/task/1667) |
| 5 | CSES 1668 — Building Teams | CSES | CSES Problem Set | — | L2 | DFS | [abrir](https://cses.fi/problemset/task/1668) |
| 6 | CSES 1679 — Course Schedule | CSES | CSES Problem Set | — | L2 | Topological Sort | [abrir](https://cses.fi/problemset/task/1679) |
| 7 | CF 862B — Mahmoud and Ehab and the bipartiteness | Codeforces | Codeforces Round 435 (Div. 2) | 1300 | L2 | DFS | [abrir](https://codeforces.com/problemset/problem/862/B) |
| 8 | CSES 1193 — Labyrinth | CSES | CSES Problem Set | — | L3 | BFS | [abrir](https://cses.fi/problemset/task/1193) |
| 9 | CSES 1669 — Round Trip | CSES | CSES Problem Set | — | L3 | DFS | [abrir](https://cses.fi/problemset/task/1669) |
| 10 | CSES 1676 — Road Construction | CSES | CSES Problem Set | — | L3 | DSU | [abrir](https://cses.fi/problemset/task/1676) |
| 11 | CF 1167C — News Distribution | Codeforces | Educational Codeforces Round 65 (Rated for Div. 2) | 1400 | L3 | DSU | [abrir](https://codeforces.com/problemset/problem/1167/C) |
| 12 | CF 277A — Learning Languages | Codeforces | Codeforces Round 170 (Div. 1) | 1400 | L3 | DSU | [abrir](https://codeforces.com/problemset/problem/277/A) |
| 13 | CF 580C — Kefa and Park | Codeforces | Codeforces Round 321 (Div. 2) | 1500 | L3 | DFS | [abrir](https://codeforces.com/problemset/problem/580/C) |
| 14 | CF 510C — Fox And Names | Codeforces | Codeforces Round 290 (Div. 2) | 1600 | L3 | Topological Sort | [abrir](https://codeforces.com/problemset/problem/510/C) |
| 15 | CF 1365D — Solve The Maze | Codeforces | Codeforces Round 648 (Div. 2) | 1700 | L3 | BFS | [abrir](https://codeforces.com/problemset/problem/1365/D) |
| 16 | CF 25D — Roads not only in Berland | Codeforces | Codeforces Beta Round 25 (Div. 2 Only) | 1900 | L4 | DSU | [abrir](https://codeforces.com/problemset/problem/25/D) |
| 17 | CF 1385E — Directing Edges | Codeforces | Codeforces Round 656 (Div. 3) | 2000 | L4 | Topological Sort | [abrir](https://codeforces.com/problemset/problem/1385/E) |

**Distribuição:** L1: 1 · L2: 6 · L3: 8 · L4: 2 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Codeforces Round 656 (Div. 3) | Codeforces | 135 min | E é topological sort — Graph Virtual Contest. | [abrir](https://codeforces.com/contest/1385) |
| 2 | Educational Codeforces Round 65 (Rated for Div. 2) | Codeforces | 120 min | C é DSU. | [abrir](https://codeforces.com/contest/1167) |
| 3 | Topic Contest: Graph Traversal | VJudge | 150 min | 6 problemas CSES Graph Algorithms ainda não abertos. | [criar no VJudge](https://vjudge.net/contest) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q2 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-06-01) AND start_time_utc < date(2027-07-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Representação + DFS | CSES 1192/1666, CF 115A, 580C |
| 2 | BFS + bipartição | CSES 1667/1193/1668, CF 862B, 1365D |
| 3 | Ciclos + topo sort + DSU | CSES 1669/1679/1676, CF 1167C, 510C, 277A |
| 4 | Revisão do trimestre | Re-solve Q2; virtual 1385 |
| 5 | Q2 Assessment | [[Quarterly Assessment]] + decisão do Gate G2 |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] Graph Library
- [ ] Traversal Challenges
- [ ] Graph Virtual Contest
- [ ] Q2 Assessment

## 10. Monthly Assessment
- **Q2 Assessment** ([[Quarterly Assessment]]): virtual de 150 min com 5 problemas inéditos (greedy/BS on answer, DP, grafos).
- **Implementação de memória:** BFS, DFS, DSU e topological sort, ≤ 20 min no total.
- **Gate G2:** ver [[Q2 Overview]].
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 12 problemas resolvidos, ≥ 55% independentes.
- [ ] Graph Library em `12 - Code Library`.
- [ ] Q2 Assessment ≥ 70/100.

**Próximo módulo →** [[2027-07 Advanced Graphs]]
