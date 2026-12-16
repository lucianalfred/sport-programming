---
type: curriculum-month
module: M08
month: 2027-08
quarter: Q3
status: Not Started
prerequisites: ["DFS", "Prefix Sums", "Coordinate Compression"]
topics: ["Tree Algorithms", "LCA", "Binary Lifting", "Fenwick Tree", "Segment Tree", "Sparse Table", "Trie", "Euler Tour", "HLD"]
deliverables: ["DS Reference Library", "Segment Tree", "Fenwick Tree", "Tree Challenges"]
assessment_result:
problems_listed: 23
verified_on: 2026-12-16
tags: [curriculum, curriculum/q3]
---

# M08 · Trees & Data Structures (agosto 2027)

**Trimestre:** [[Q3 Overview|Q3 — Advanced]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q3 Overview]].

## 1. Learning Objectives
- [ ] Diâmetro, tamanhos de subárvore, distâncias em árvore.
- [ ] Binary lifting: k-ésimo ancestral e LCA em O(log n).
- [ ] Fenwick Tree (point update / range query e range update / point query).
- [ ] Segment Tree com lazy propagation — de memória em ≤ 25 min (Gate G3).
- [ ] Sparse Table para RMQ estático; Trie para XOR máximo.
- [ ] Euler tour para transformar subárvore em intervalo. Introdução a HLD.

## 2. Main Topics & Subtopics
- **Tree Algorithms**
    - Diâmetro (2 BFS/DFS)
    - Subtree sizes
    - Rerooting (prévia de setembro)
- **LCA / Binary Lifting**
    - `up[k][v]`
    - LCA + distância entre vértices
- **Fenwick Tree**
    - `add`/`sum`
    - Range update com dois Fenwicks
    - Contagem de inversões
- **Segment Tree**
    - Soma/min/max
    - Lazy propagation (add/assign)
    - Merge customizado (Xenia, brackets)
- **Sparse Table**
    - RMQ O(1) estático
    - Operações idempotentes
- **Trie**
    - Trie binária para XOR máximo
    - Inserção/remoção com contadores
- **Euler Tour / HLD**
    - `tin`/`tout` e subárvore como intervalo
    - HLD: introdução, path queries

## 3. Prerequisites
- DFS
- Prefix Sums
- Coordinate Compression
- Módulo anterior: [[2027-07 Advanced Graphs]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| Fenwick Tree | [CP-Algorithms — Fenwick](https://cp-algorithms.com/data_structures/fenwick.html) · [USACO Guide — PURS](https://usaco.guide/gold/PURS) |
| Segment Tree | [CP-Algorithms — Segment Tree](https://cp-algorithms.com/data_structures/segment_tree.html) · [Codeforces EDU — Segment Tree](https://codeforces.com/edu/courses) |
| Sparse Table | [CP-Algorithms — Sparse Table](https://cp-algorithms.com/data_structures/sparse-table.html) |
| LCA / Binary Lifting | [CP-Algorithms — LCA (binary lifting)](https://cp-algorithms.com/graph/lca_binary_lifting.html) · [USACO Guide — Binary Jumping](https://usaco.guide/plat/binary-jump) |
| Euler Tour | [USACO Guide — Euler Tour Technique](https://usaco.guide/gold/tree-euler) |
| HLD | [CP-Algorithms — HLD](https://cp-algorithms.com/graph/hld.html) |
| Trie | [CP-Algorithms — Aho-Corasick (seção de Trie)](https://cp-algorithms.com/string/aho_corasick.html) |
| Visão geral | [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — caps. 9, 14, 18 |

## 5. C++ Implementation Exercises
- [ ] Fenwick + stress test contra soma ingênua.
- [ ] Segment Tree com lazy (range add + range sum) — cronometrar de memória até ≤ 25 min.
- [ ] Sparse Table RMQ; comparar com Segment Tree em 10⁶ queries.
- [ ] Binary lifting: k-ésimo ancestral + LCA + distância.
- [ ] Euler tour + Fenwick: soma de subárvore com updates (CSES 1137).
- [ ] DS Reference Library: uma nota por estrutura com interface, complexidade e armadilhas.

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | CSES 1646 — Static Range Sum Queries | CSES | CSES Problem Set | — | L1 | Prefix Sums | [abrir](https://cses.fi/problemset/task/1646) |
| 2 | CSES 1131 — Tree Diameter | CSES | CSES Problem Set | — | L2 | Tree Algorithms | [abrir](https://cses.fi/problemset/task/1131) |
| 3 | CSES 1674 — Subordinates | CSES | CSES Problem Set | — | L2 | Tree Algorithms | [abrir](https://cses.fi/problemset/task/1674) |
| 4 | CSES 1647 — Static Range Minimum Queries | CSES | CSES Problem Set | — | L2 | Sparse Table | [abrir](https://cses.fi/problemset/task/1647) |
| 5 | CSES 1648 — Dynamic Range Sum Queries | CSES | CSES Problem Set | — | L2 | Fenwick Tree | [abrir](https://cses.fi/problemset/task/1648) |
| 6 | CSES 1649 — Dynamic Range Minimum Queries | CSES | CSES Problem Set | — | L2 | Segment Tree | [abrir](https://cses.fi/problemset/task/1649) |
| 7 | CSES 1132 — Tree Distances I | CSES | CSES Problem Set | — | L3 | Tree Algorithms | [abrir](https://cses.fi/problemset/task/1132) |
| 8 | CSES 1687 — Company Queries I | CSES | CSES Problem Set | — | L3 | Binary Lifting | [abrir](https://cses.fi/problemset/task/1687) |
| 9 | CSES 1688 — Company Queries II | CSES | CSES Problem Set | — | L3 | LCA | [abrir](https://cses.fi/problemset/task/1688) |
| 10 | CSES 1135 — Distance Queries | CSES | CSES Problem Set | — | L3 | LCA | [abrir](https://cses.fi/problemset/task/1135) |
| 11 | CSES 1651 — Range Update Queries | CSES | CSES Problem Set | — | L3 | Fenwick Tree | [abrir](https://cses.fi/problemset/task/1651) |
| 12 | CSES 1137 — Subtree Queries | CSES | CSES Problem Set | — | L3 | Euler Tour | [abrir](https://cses.fi/problemset/task/1137) |
| 13 | CF 339D — Xenia and Bit Operations | Codeforces | Codeforces Round 197 (Div. 2) | 1700 | L3 | Segment Tree | [abrir](https://codeforces.com/problemset/problem/339/D) |
| 14 | CSES 1735 — Range Updates and Sums | CSES | CSES Problem Set | — | L4 | Segment Tree | [abrir](https://cses.fi/problemset/task/1735) |
| 15 | CSES 1138 — Path Queries | CSES | CSES Problem Set | — | L4 | Euler Tour | [abrir](https://cses.fi/problemset/task/1138) |
| 16 | AC abc185_f — Range Xor Query | AtCoder | ABC 185 | est. 1053 | L4 | Fenwick Tree | [abrir](https://atcoder.jp/contests/abc185/tasks/abc185_f) |
| 17 | CF 61E — Enemy is weak | Codeforces | Codeforces Beta Round 57 (Div. 2) | 1900 | L4 | Fenwick Tree | [abrir](https://codeforces.com/problemset/problem/61/E) |
| 18 | CF 706D — Vasiliy's Multiset | Codeforces | Codeforces Round 367 (Div. 2) | 1800 | L4 | Trie | [abrir](https://codeforces.com/problemset/problem/706/D) |
| 19 | CF 1328E — Tree Queries | Codeforces | Codeforces Round 629 (Div. 3) | 1900 | L4 | LCA | [abrir](https://codeforces.com/problemset/problem/1328/E) |
| 20 | CF 380C — Sereja and Brackets | Codeforces | Codeforces Round 223 (Div. 1) | 2000 | L4 | Segment Tree | [abrir](https://codeforces.com/problemset/problem/380/C) |
| 21 | CF 609E — Minimum spanning tree for each edge | Codeforces | Educational Codeforces Round 3 | 2100 | L4 | LCA | [abrir](https://codeforces.com/problemset/problem/609/E) |
| 22 | CF 620E — New Year Tree | Codeforces | Educational Codeforces Round 6 | 2100 | L4 | Segment Tree | [abrir](https://codeforces.com/problemset/problem/620/E) |
| 23 | CF 52C — Circular RMQ | Codeforces | Codeforces Testing Round 1 | 2200 | L4 | Segment Tree | [abrir](https://codeforces.com/problemset/problem/52/C) |

**Distribuição:** L1: 1 · L2: 5 · L3: 7 · L4: 10 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Codeforces Round 629 (Div. 3) | Codeforces | 120 min | E é LCA/árvore. | [abrir](https://codeforces.com/contest/1328) |
| 2 | Codeforces Round 527 (Div. 3) | Codeforces | 120 min | F é rerooting (ponte para setembro). | [abrir](https://codeforces.com/contest/1092) |
| 3 | Topic Contest: Range Queries | VJudge | 150 min | 6 problemas CSES Range Queries ainda não abertos. | [criar no VJudge](https://vjudge.net/contest) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q3 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-08-01) AND start_time_utc < date(2027-09-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Árvores + binary lifting | CSES 1131/1674/1132/1687/1688/1135, CF 1328E |
| 2 | Fenwick + Sparse Table | CSES 1647/1648/1651, AtCoder abc185_f, CF 61E |
| 3 | Segment Tree + lazy | CSES 1649/1735, CF 339D, 380C, 52C |
| 4 | Euler tour + Trie + HLD intro | CSES 1137/1138, CF 706D, 620E, 609E; virtual 1328 |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] DS Reference Library
- [ ] Segment Tree
- [ ] Fenwick Tree
- [ ] Tree Challenges

## 10. Monthly Assessment
- **Prova prática:** virtual VJudge de 150 min com 4 problemas inéditos de range queries/árvores.
- **Implementação cronometrada:** Segment Tree com lazy ≤ 25 min, Fenwick ≤ 5 min (requisito do Gate G3).
- **Explicação:** por que Sparse Table não suporta update e Fenwick não faz min arbitrário.
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 14 problemas resolvidos, ≥ 50% independentes.
- [ ] DS Reference Library completa.
- [ ] Segment Tree/Fenwick dentro do tempo-alvo.

**Próximo módulo →** [[2027-09 Advanced DP & Strings]]
