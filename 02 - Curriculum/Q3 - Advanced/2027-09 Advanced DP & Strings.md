---
type: curriculum-month
module: M09
month: 2027-09
quarter: Q3
status: Not Started
prerequisites: ["Dynamic Programming", "Tree Algorithms", "Modular Arithmetic"]
topics: ["Bitmask DP", "Tree DP", "Digit DP", "DP Optimization", "String Hashing", "KMP", "Z-Function", "Suffix Array"]
deliverables: ["Advanced DP Set", "String Library", "Q3 Assessment"]
assessment_result:
problems_listed: 25
verified_on: 2026-12-16
tags: [curriculum, curriculum/q3]
---

# M09 · Advanced DP & Strings (setembro 2027)

**Trimestre:** [[Q3 Overview|Q3 — Advanced]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q3 Overview]].

## 1. Learning Objectives
- [ ] Bitmask DP (`dp[mask][v]`, TSP, partição em grupos) com `n ≤ 20`.
- [ ] Tree DP e rerooting (resposta para todas as raízes em O(n)).
- [ ] Digit DP com estado `(pos, tight, …)`.
- [ ] Interval DP e DP de probabilidade/expectativa (dp_j, dp_n).
- [ ] String hashing (polinomial, dois módulos), KMP (prefix function), Z-function. Introdução a suffix array.
- [ ] Passar no **Gate G3** (ver [[Q3 Overview]]).

## 2. Main Topics & Subtopics
- **Bitmask DP**
    - Iterar submáscaras
    - TSP / Hamiltonian path
    - Elevator rides (par de valores)
- **Tree DP**
    - dp em subárvore
    - Rerooting
    - Matching em árvore
- **Digit DP**
    - Contar números em `[a, b]` com propriedade
    - Flag `tight` e zeros à esquerda
- **DP Optimization**
    - Prefix sums na transição (dp_m)
    - Interval DP (dp_n)
    - Expectativa (dp_j)
- **String Hashing**
    - Hash polinomial, colisões, dois módulos
    - Comparar substrings em O(1)
- **KMP / Z-Function**
    - Prefix function, bordas, períodos
    - Z-function e matching
- **Suffix Array**
    - Construção O(n log n), LCP (introdução)

## 3. Prerequisites
- Dynamic Programming
- Tree Algorithms
- Modular Arithmetic
- Módulo anterior: [[2027-08 Trees & Data Structures]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| Bitmask DP | [USACO Guide — Bitmask DP](https://usaco.guide/gold/dp-bitmasks) |
| Tree DP | [USACO Guide — DP on Trees](https://usaco.guide/gold/dp-trees) |
| String Hashing | [CP-Algorithms — String Hashing](https://cp-algorithms.com/string/string-hashing.html) |
| KMP | [CP-Algorithms — Prefix function (KMP)](https://cp-algorithms.com/string/prefix-function.html) |
| Z-Function | [CP-Algorithms — Z-function](https://cp-algorithms.com/string/z-function.html) |
| Suffix Array | [CP-Algorithms — Suffix Array](https://cp-algorithms.com/string/suffix-array.html) |
| Visão geral | [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — caps. 10, 14 e 26 |

## 5. C++ Implementation Exercises
- [ ] Hamiltonian paths com bitmask DP (CSES 1690) — medir memória.
- [ ] Rerooting genérico (template) testado em CF 1092F e 219D.
- [ ] Digit DP: contar números sem dígitos adjacentes iguais (CSES 2220).
- [ ] String Library: hash (2 módulos), prefix function, Z-function — todos com stress test.

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | CSES 1753 — String Matching | CSES | CSES Problem Set | — | L2 | KMP | [abrir](https://cses.fi/problemset/task/1753) |
| 2 | AC dp_p — Independent Set | AtCoder | Educational DP Contest | — | L3 | Tree DP | [abrir](https://atcoder.jp/contests/dp/tasks/dp_p) |
| 3 | CSES 1130 — Tree Matching | CSES | CSES Problem Set | — | L3 | Tree DP | [abrir](https://cses.fi/problemset/task/1130) |
| 4 | CF 219D — Choosing Capital for Treeland | Codeforces | Codeforces Round 135 (Div. 2) | 1700 | L3 | Tree DP | [abrir](https://codeforces.com/problemset/problem/219/D) |
| 5 | CSES 1732 — Finding Borders | CSES | CSES Problem Set | — | L3 | KMP | [abrir](https://cses.fi/problemset/task/1732) |
| 6 | CSES 1733 — Finding Periods | CSES | CSES Problem Set | — | L3 | Z-Function | [abrir](https://cses.fi/problemset/task/1733) |
| 7 | CF 126B — Password | Codeforces | Codeforces Beta Round 93 (Div. 1 Only) | 1700 | L3 | KMP | [abrir](https://codeforces.com/problemset/problem/126/B) |
| 8 | AC dp_o — Matching | AtCoder | Educational DP Contest | — | L4 | Bitmask DP | [abrir](https://atcoder.jp/contests/dp/tasks/dp_o) |
| 9 | AC dp_s — Digit Sum | AtCoder | Educational DP Contest | — | L4 | Digit DP | [abrir](https://atcoder.jp/contests/dp/tasks/dp_s) |
| 10 | AC dp_u — Grouping | AtCoder | Educational DP Contest | — | L4 | Bitmask DP | [abrir](https://atcoder.jp/contests/dp/tasks/dp_u) |
| 11 | AC dp_j — Sushi | AtCoder | Educational DP Contest | — | L4 | Dynamic Programming | [abrir](https://atcoder.jp/contests/dp/tasks/dp_j) |
| 12 | AC dp_m — Candies | AtCoder | Educational DP Contest | — | L4 | DP Optimization | [abrir](https://atcoder.jp/contests/dp/tasks/dp_m) |
| 13 | AC dp_n — Slimes | AtCoder | Educational DP Contest | — | L4 | Dynamic Programming | [abrir](https://atcoder.jp/contests/dp/tasks/dp_n) |
| 14 | AC dp_q — Flowers | AtCoder | Educational DP Contest | — | L4 | Segment Tree | [abrir](https://atcoder.jp/contests/dp/tasks/dp_q) |
| 15 | CSES 1690 — Hamiltonian Flights | CSES | CSES Problem Set | — | L4 | Bitmask DP | [abrir](https://cses.fi/problemset/task/1690) |
| 16 | CSES 1653 — Elevator Rides | CSES | CSES Problem Set | — | L4 | Bitmask DP | [abrir](https://cses.fi/problemset/task/1653) |
| 17 | CSES 2220 — Counting Numbers | CSES | CSES Problem Set | — | L4 | Digit DP | [abrir](https://cses.fi/problemset/task/2220) |
| 18 | CF 580D — Kefa and Dishes | Codeforces | Codeforces Round 321 (Div. 2) | 1800 | L4 | Bitmask DP | [abrir](https://codeforces.com/problemset/problem/580/D) |
| 19 | CF 16E — Fish | Codeforces | Codeforces Beta Round 16 (Div. 2 Only) | 1900 | L4 | Bitmask DP | [abrir](https://codeforces.com/problemset/problem/16/E) |
| 20 | CF 1092F — Tree with Maximum Cost | Codeforces | Codeforces Round 527 (Div. 3) | 1900 | L4 | Tree DP | [abrir](https://codeforces.com/problemset/problem/1092/F) |
| 21 | CSES 1110 — Minimal Rotation | CSES | CSES Problem Set | — | L4 | Suffix Array | [abrir](https://cses.fi/problemset/task/1110) |
| 22 | CF 432D — Prefixes and Suffixes | Codeforces | Codeforces Round 246 (Div. 2) | 2000 | L4 | Z-Function | [abrir](https://codeforces.com/problemset/problem/432/D) |
| 23 | CF 271D — Good Substrings | Codeforces | Codeforces Round 166 (Div. 2) | 1800 | L4 | String Hashing | [abrir](https://codeforces.com/problemset/problem/271/D) |
| 24 | CF 1200E — Compress Words | Codeforces | Codeforces Round 578 (Div. 2) | 2000 | L4 | KMP | [abrir](https://codeforces.com/problemset/problem/1200/E) |
| 25 | CF 7D — Palindrome Degree | Codeforces | Codeforces Beta Round 7 | 2200 | L4 | String Hashing | [abrir](https://codeforces.com/problemset/problem/7/D) |

**Distribuição:** L2: 1 · L3: 6 · L4: 18 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Codeforces Round 527 (Div. 3) | Codeforces | 120 min | F (Tree with Maximum Cost) — rerooting. | [abrir](https://codeforces.com/contest/1092) |
| 2 | Codeforces Round 578 (Div. 2) | Codeforces | 120 min | E (Compress Words) — KMP/hashing. | [abrir](https://codeforces.com/contest/1200) |
| 3 | Educational DP Contest (M–Z) | AtCoder | livre | Coleção para fechar o Gate G2/G3 (≥ 12 resolvidos no total). | [abrir](https://atcoder.jp/contests/dp) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q3 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-09-01) AND start_time_utc < date(2027-10-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Bitmask DP | CSES 1690/1653, CF 580D, 16E, dp_o |
| 2 | Tree DP + Digit DP | CSES 1130/2220, CF 219D, 1092F, dp_p, dp_s |
| 3 | Strings | CSES 1753/1732/1733, CF 126B, 432D, 271D, 1200E |
| 4 | Revisão do trimestre | Re-solve Q3; virtual 1200 |
| 5 | Q3 Assessment | [[Quarterly Assessment]] + decisão do Gate G3 |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] Advanced DP Set
- [ ] String Library
- [ ] Q3 Assessment

## 10. Monthly Assessment
- **Q3 Assessment** ([[Quarterly Assessment]]): virtual de 150 min, 5 problemas inéditos L3–L4 (grafos avançados, DS, DP avançada, strings).
- **Implementação:** Segment Tree lazy ≤ 25 min + prefix function de memória.
- **Gate G3:** ver [[Q3 Overview]].
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 12 problemas resolvidos, ≥ 45% independentes.
- [ ] String Library com stress tests.
- [ ] Q3 Assessment ≥ 70/100.

**Próximo módulo →** [[2027-10 Mathematics]]
