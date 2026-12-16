---
type: curriculum-month
module: M11
month: 2027-11
quarter: Q4
status: Not Started
prerequisites: ["Shortest Paths", "Segment Tree", "Dynamic Programming"]
topics: ["Network Flow", "DP Optimization", "Convex Hull Trick", "Offline Queries", "Mo's Algorithm", "Divide and Conquer"]
deliverables: ["Advanced Portfolio", "Advanced Challenges", "Advanced Virtual Contest"]
assessment_result:
problems_listed: 15
verified_on: 2026-12-16
tags: [curriculum, curriculum/q4]
---

# M11 · Advanced Techniques (novembro 2027)

**Trimestre:** [[Q4 Overview|Q4 — Competitive Mastery]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q4 Overview]].

## 1. Learning Objectives
- [ ] Max flow (Dinic / Edmonds-Karp), min cut com reconstrução, bipartite matching.
- [ ] Divide and Conquer DP optimization (`opt` monotônico).
- [ ] Convex Hull Trick (Li Chao ou deque) para transições `min(m·x + b)`.
- [ ] Offline queries: ordenar queries e processar com Fenwick.
- [ ] Mo's algorithm para queries de intervalo sem update.
- [ ] **Redução de problemas:** reconhecer flow/matching em enunciados disfarçados.

## 2. Main Topics & Subtopics
- **Network Flow**
    - Edmonds-Karp, Dinic
    - Min cut e reconstrução
    - Bipartite matching
    - Caminhos aresta-disjuntos
- **DP Optimization**
    - D&C optimization
    - Condição de monotonicidade do `opt`
- **Convex Hull Trick**
    - Linhas com inclinação monotônica (deque)
    - Li Chao tree
- **Offline Queries**
    - Ordenar por extremo direito + Fenwick (distintos em intervalo)
    - Compressão + offline
- **Mo's Algorithm**
    - Blocos de √n
    - Add/remove em O(1)

## 3. Prerequisites
- Shortest Paths
- Segment Tree
- Dynamic Programming
- Módulo anterior: [[2027-10 Mathematics]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| Network Flow | [CP-Algorithms — Dinic](https://cp-algorithms.com/graph/dinic.html) · [Edmonds-Karp](https://cp-algorithms.com/graph/edmonds_karp.html) · [USACO Guide — Max Flow](https://usaco.guide/adv/max-flow) |
| DP Optimization | [CP-Algorithms — D&C DP](https://cp-algorithms.com/dynamic_programming/divide-and-conquer-dp.html) |
| Convex Hull Trick | [CP-Algorithms — CHT & Li Chao](https://cp-algorithms.com/geometry/convex_hull_trick.html) |
| Mo's Algorithm | [CP-Algorithms — Sqrt Decomposition (Mo's)](https://cp-algorithms.com/data_structures/sqrt_decomposition.html) |
| Visão geral | [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — caps. 20 e 27 |

## 5. C++ Implementation Exercises
- [ ] Dinic genérico + min cut (CSES 1694/1695).
- [ ] Bipartite matching via flow e imprimir os pares (CSES 1696).
- [ ] D&C optimization em CSES 2086; comparar com O(k·n²).
- [ ] Mo's algorithm + stress test contra força bruta.
- [ ] Advanced Portfolio: 1 nota por técnica com problema-modelo e template.

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | CSES 1694 — Download Speed | CSES | CSES Problem Set | — | L3 | Network Flow | [abrir](https://cses.fi/problemset/task/1694) |
| 2 | CSES 1695 — Police Chase | CSES | CSES Problem Set | — | L4 | Network Flow | [abrir](https://cses.fi/problemset/task/1695) |
| 3 | CSES 1696 — School Dance | CSES | CSES Problem Set | — | L4 | Network Flow | [abrir](https://cses.fi/problemset/task/1696) |
| 4 | CSES 1711 — Distinct Routes | CSES | CSES Problem Set | — | L4 | Network Flow | [abrir](https://cses.fi/problemset/task/1711) |
| 5 | CSES 2086 — Subarray Squares | CSES | CSES Problem Set | — | L4 | DP Optimization | [abrir](https://cses.fi/problemset/task/2086) |
| 6 | CSES 2084 — Monster Game I | CSES | CSES Problem Set | — | L4 | Convex Hull Trick | [abrir](https://cses.fi/problemset/task/2084) |
| 7 | CSES 2085 — Monster Game II | CSES | CSES Problem Set | — | L4 | Convex Hull Trick | [abrir](https://cses.fi/problemset/task/2085) |
| 8 | CSES 1734 — Distinct Values Queries | CSES | CSES Problem Set | — | L4 | Offline Queries | [abrir](https://cses.fi/problemset/task/1734) |
| 9 | CSES 1144 — Salary Queries | CSES | CSES Problem Set | — | L4 | Offline Queries | [abrir](https://cses.fi/problemset/task/1144) |
| 10 | CF 220B — Little Elephant and Array | Codeforces | Codeforces Round 136 (Div. 1) | 1800 | L4 | Offline Queries | [abrir](https://codeforces.com/problemset/problem/220/B) |
| 11 | CF 86D — Powerful array | Codeforces | Yandex.Algorithm 2011: Round 2 | 2200 | L4 | Mo's Algorithm | [abrir](https://codeforces.com/problemset/problem/86/D) |
| 12 | CF 498C — Array and Operations | Codeforces | Codeforces Round 284 (Div. 1) | 2100 | L4 | Network Flow | [abrir](https://codeforces.com/problemset/problem/498/C) |
| 13 | CF 546E — Soldier and Traveling | Codeforces | Codeforces Round 304 (Div. 2) | 2100 | L4 | Network Flow | [abrir](https://codeforces.com/problemset/problem/546/E) |
| 14 | CF 319C — Kalila and Dimna in the Logging Industry | Codeforces | Codeforces Round 189 (Div. 1) | 2100 | L4 | Convex Hull Trick | [abrir](https://codeforces.com/problemset/problem/319/C) |
| 15 | CF 321E — Ciel and Gondolas | Codeforces | Codeforces Round 190 (Div. 1) | 2600 | L4 | DP Optimization | [abrir](https://codeforces.com/problemset/problem/321/E) |

**Distribuição:** L3: 1 · L4: 14 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Codeforces Round 304 (Div. 2) | Codeforces | 120 min | E é flow — Advanced Virtual Contest. | [abrir](https://codeforces.com/contest/546) |
| 2 | Topic Contest: Advanced Techniques | VJudge | 180 min | 5 problemas da tabela ainda não abertos, 180 min. | [criar no VJudge](https://vjudge.net/contest) |
| 3 | Educational Codeforces Round 197 (Rated for Div. 2) | Codeforces | 120 min | Contest recente (dez/2026) para medir nível atual — mixed. | [abrir](https://codeforces.com/contest/2293) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q4 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-11-01) AND start_time_utc < date(2027-12-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Max flow + min cut | CSES 1694/1695/1711 |
| 2 | Matching + redução | CSES 1696, CF 498C, 546E |
| 3 | DP Optimization + CHT | CSES 2086/2084/2085, CF 319C, 321E |
| 4 | Offline + Mo's | CSES 1734/1144, CF 220B, 86D; virtual 546 |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] Advanced Portfolio
- [ ] Advanced Challenges
- [ ] Advanced Virtual Contest

## 10. Monthly Assessment
- **Advanced Virtual Contest:** virtual [Codeforces Round 304 (Div. 2)](https://codeforces.com/contest/546) — meta ≥ 3.
- **Implementação:** Dinic de memória ≤ 20 min.
- **Redução:** para 3 problemas, escrever a modelagem (vértices/arestas/capacidades) sem código.
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 8 problemas resolvidos (nível L4 — meta menor é proposital).
- [ ] Advanced Portfolio com 5 técnicas.

**Próximo módulo →** [[2027-12 Contest Intensive & Final]]
