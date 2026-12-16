---
type: curriculum-month
module: M04
month: 2027-04
quarter: Q2
status: Not Started
prerequisites: ["Greedy", "Binary Search", "Sorting"]
topics: ["Greedy", "Binary Search on Answer", "Coordinate Compression", "Sweep Line"]
deliverables: ["Greedy Set", "Binary Search on Answer Lab", "Greedy Contest Assessment"]
assessment_result:
problems_listed: 19
verified_on: 2026-12-16
tags: [curriculum, curriculum/q2]
---

# M04 · Advanced Greedy & Binary Search (abril 2027)

**Trimestre:** [[Q2 Overview|Q2 — Intermediate]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q2 Overview]].

## 1. Learning Objectives
- [ ] Identificar predicados monotônicos e aplicar binary search on answer (inteiro e real).
- [ ] Resolver interval scheduling e variações por ordenação (fim, início, deadline).
- [ ] Aplicar coordinate compression para valores até 10⁹.
- [ ] Sweep line com eventos (+1/−1) para contar sobreposições.
- [ ] Usar `multiset` para greedy com busca do melhor elemento disponível.

## 2. Main Topics & Subtopics
- **Binary Search on Answer**
    - Predicado `ok(x)` monotônico
    - Limites de `lo`/`hi` e overflow
    - Binary search em reais (100 iterações)
- **Greedy**
    - Interval scheduling (ordenar por fim)
    - Greedy com `multiset`/`priority_queue`
    - Invariantes
- **Coordinate Compression**
    - `sort` + `unique` + `lower_bound`
- **Sweep Line**
    - Eventos ordenados
    - Contagem de pontos cobertos
    - Interseção de intervalos (prefix/suffix max/min)

## 3. Prerequisites
- Greedy
- Binary Search
- Sorting
- Módulo anterior: [[2027-03 Fundamental Patterns]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| Binary Search on Answer | [USACO Guide — Binary Search](https://usaco.guide/silver/binary-search) · [Codeforces EDU — Binary Search (step 2)](https://codeforces.com/edu/courses) |
| Greedy | [USACO Guide — Greedy with Sorting](https://usaco.guide/silver/greedy-sorting) · [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — cap. 6 |
| Sweep Line / Compression | [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — cap. 3 (sweep line) e cap. 9 |
| Prefix + sweep | [USACO Guide — Prefix Sums](https://usaco.guide/silver/prefix-sums) |

## 5. C++ Implementation Exercises
- [ ] Template de binary search on answer (`while (lo < hi)`) testado com predicados diferentes.
- [ ] Coordinate compression de `n` valores até 10⁹ + contagem com Fenwick simples (prévia de agosto) ou array.
- [ ] Sweep line: máximo de intervalos sobrepostos (eventos).
- [ ] Interval scheduling: máximo de filmes sem sobreposição; provar o greedy.

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | CF 1873E — Building an Aquarium | Codeforces | Codeforces Round 898 (Div. 4) | 1100 | L2 | Binary Search on Answer | [abrir](https://codeforces.com/problemset/problem/1873/E) |
| 2 | AC abc146_c — Buy an Integer | AtCoder | ABC 146 | est. 741 | L2 | Binary Search on Answer | [abrir](https://atcoder.jp/contests/abc146/tasks/abc146_c) |
| 3 | CF 1355B — Young Explorers | Codeforces | Codeforces Round 643 (Div. 2) | 1200 | L2 | Greedy | [abrir](https://codeforces.com/problemset/problem/1355/B) |
| 4 | CF 1370B — GCD Compression | Codeforces | Codeforces Round 651 (Div. 2) | 1100 | L2 | Greedy | [abrir](https://codeforces.com/problemset/problem/1370/B) |
| 5 | CSES 1620 — Factory Machines | CSES | CSES Problem Set | — | L2 | Binary Search on Answer | [abrir](https://cses.fi/problemset/task/1620) |
| 6 | CSES 1629 — Movie Festival | CSES | CSES Problem Set | — | L2 | Greedy | [abrir](https://cses.fi/problemset/task/1629) |
| 7 | CSES 1091 — Concert Tickets | CSES | CSES Problem Set | — | L2 | Greedy | [abrir](https://cses.fi/problemset/task/1091) |
| 8 | CSES 1074 — Stick Lengths | CSES | CSES Problem Set | — | L2 | Greedy | [abrir](https://cses.fi/problemset/task/1074) |
| 9 | CSES 1619 — Restaurant Customers | CSES | CSES Problem Set | — | L2 | Sweep Line | [abrir](https://cses.fi/problemset/task/1619) |
| 10 | CF 760B — Frodo and pillows | Codeforces | Codeforces Round 393 (Div. 2) (8VC Venture Cup 2017 - Final Round Div. 2 Edition) | 1500 | L3 | Binary Search on Answer | [abrir](https://codeforces.com/problemset/problem/760/B) |
| 11 | [[CF 1201C - Maximum Median\|CF 1201C — Maximum Median]] | Codeforces | Codeforces Round 577 (Div. 2) | 1400 | L3 | Binary Search on Answer | [abrir](https://codeforces.com/problemset/problem/1201/C) |
| 12 | CF 1701C — Schedule Management | Codeforces | Educational Codeforces Round 131 (Rated for Div. 2) | 1400 | L3 | Binary Search on Answer | [abrir](https://codeforces.com/problemset/problem/1701/C) |
| 13 | CF 1843E — Tracking Segments | Codeforces | Codeforces Round 881 (Div. 3) | 1600 | L3 | Binary Search on Answer | [abrir](https://codeforces.com/problemset/problem/1843/E) |
| 14 | CF 1520E — Arranging The Sheep | Codeforces | Codeforces Round 719 (Div. 3) | 1400 | L3 | Greedy | [abrir](https://codeforces.com/problemset/problem/1520/E) |
| 15 | CF 1475C — Ball in Berland | Codeforces | Codeforces Round 697 (Div. 3) | 1400 | L3 | Hashing and Frequency Counting | [abrir](https://codeforces.com/problemset/problem/1475/C) |
| 16 | CF 1000C — Covered Points Count | Codeforces | Educational Codeforces Round 46 (Rated for Div. 2) | 1700 | L3 | Sweep Line | [abrir](https://codeforces.com/problemset/problem/1000/C) |
| 17 | CF 1029C — Maximal Intersection | Codeforces | Codeforces Round 506 (Div. 3) | 1600 | L3 | Sweep Line | [abrir](https://codeforces.com/problemset/problem/1029/C) |
| 18 | CF 1132C — Painting the Fence | Codeforces | Educational Codeforces Round 61 (Rated for Div. 2) | 1700 | L3 | Prefix Sums | [abrir](https://codeforces.com/problemset/problem/1132/C) |
| 19 | CSES 1085 — Array Division | CSES | CSES Problem Set | — | L3 | Binary Search on Answer | [abrir](https://cses.fi/problemset/task/1085) |

**Distribuição:** L2: 9 · L3: 10 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Codeforces Round 506 (Div. 3) | Codeforces | 120 min | Sweep line / intervalos (C) — foco do mês. | [abrir](https://codeforces.com/contest/1029) |
| 2 | Codeforces Round 881 (Div. 3) | Codeforces | 135 min | Binary search on answer (E). | [abrir](https://codeforces.com/contest/1843) |
| 3 | Educational Codeforces Round 131 (Rated for Div. 2) | Codeforces | 120 min | 1º Educational: formato ICPC com penalidade por hack. | [abrir](https://codeforces.com/contest/1701) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q2 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-04-01) AND start_time_utc < date(2027-05-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Binary Search on Answer | CF 1873E, 760B, 1201C, CSES 1620/1085 |
| 2 | Greedy avançado | CF 1520E, 1355B, CSES 1629/1091/1074 |
| 3 | Sweep line + compression | CF 1000C, 1029C, 1132C, CSES 1619 |
| 4 | Consolidação | CF 1701C, 1843E; virtual 1029 + Greedy Contest Assessment |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] Greedy Set
- [ ] Binary Search on Answer Lab
- [ ] Greedy Contest Assessment

## 10. Monthly Assessment
- **Greedy Contest Assessment:** virtual [Codeforces Round 881 (Div. 3)](https://codeforces.com/contest/1843) — meta ≥ 4.
- **Explicação:** escrever o predicado e a prova de monotonicidade de 2 problemas de BS on answer.
- **Implementação:** coordinate compression + sweep line de memória.
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 14 problemas resolvidos, ≥ 60% independentes.
- [ ] BS on Answer Lab com template reutilizável em `12 - Code Library`.

**Próximo módulo →** [[2027-05 DP Fundamentals]]
