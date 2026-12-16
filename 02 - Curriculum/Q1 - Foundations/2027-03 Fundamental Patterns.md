---
type: curriculum-month
module: M03
month: 2027-03
quarter: Q1
status: Not Started
prerequisites: ["Sorting", "Binary Search", "Prefix Sums"]
topics: ["Two Pointers", "Sliding Window", "Greedy", "Recursion", "Backtracking", "Number Theory"]
deliverables: ["Two Pointers Collection", "Sliding Window Collection", "Greedy Collection", "Number Theory Lab", "Q1 Assessment"]
assessment_result:
problems_listed: 21
verified_on: 2026-12-16
tags: [curriculum, curriculum/q1]
---

# M03 · Fundamental Patterns (março 2027)

**Trimestre:** [[Q1 Overview|Q1 — Foundations]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q1 Overview]].

## 1. Learning Objectives
- [ ] Reconhecer quando o problema é monotônico e resolver com two pointers em O(n).
- [ ] Manter uma janela deslizante (fixa e variável) com soma/contagem.
- [ ] Propor um greedy e **provar** (exchange argument) ou achar contraexemplo com força bruta.
- [ ] Escrever recursão e backtracking (subconjuntos, permutações, N-Queens) com poda.
- [ ] GCD/LCM, primos, divisores em O(√n) e Sieve of Eratosthenes.
- [ ] Passar no **Gate G1** (ver [[Q1 Overview]]).

## 2. Main Topics & Subtopics
- **Two Pointers**
    - Dois ponteiros em array ordenado (soma de pares)
    - Ponteiros em duas sequências
    - Prova de que cada ponteiro só avança
- **Sliding Window**
    - Janela de tamanho fixo
    - Maior/menor janela que satisfaz condição
    - Janela com contagem de distintos (`map`)
- **Greedy**
    - Ordenar e escolher
    - Exchange argument
    - Validar greedy com brute force em casos pequenos
- **Recursion / Backtracking**
    - Caso base e estado
    - Gerar subconjuntos e permutações (`next_permutation`)
    - Poda
- **Number Theory**
    - `gcd`, `lcm` (C++17 `<numeric>`)
    - Primalidade e divisores em O(√n)
    - Sieve of Eratosthenes, fatoração com SPF

## 3. Prerequisites
- Sorting
- Binary Search
- Prefix Sums
- Módulo anterior: [[2027-02 Complexity & Fundamental Algorithms]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| Two Pointers / Sliding Window | [USACO Guide — Two Pointers](https://usaco.guide/silver/two-pointers) · [Codeforces EDU — Two Pointers Method](https://codeforces.com/edu/courses) |
| Greedy | [USACO Guide — Greedy with Sorting](https://usaco.guide/silver/greedy-sorting) |
| Recursion / Backtracking | [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — cap. 5 (Complete search) · [[Entendendo Algoritmos - Um Guia Ilustrado Para Programadores e Outros Curiosos - Autor (Aditya Y. Bhargava).pdf\|Entendendo Algoritmos]] — cap. 3 (recursão) |
| Number Theory | [CP-Algorithms — Euclid](https://cp-algorithms.com/algebra/euclid-algorithm.html) · [Sieve](https://cp-algorithms.com/algebra/sieve-of-eratosthenes.html) · [Divisors](https://cp-algorithms.com/algebra/divisors.html) |
| Lista extra | [[Junior Training Sheet V7.0 - ___READ row 34 to make your own EDITABLE COPY___.xlsx\|Junior Training Sheet]] |

## 5. C++ Implementation Exercises
- [ ] Two pointers: contar pares com `a[i]+a[j] ≤ x` em O(n) após ordenar; stress test contra O(n²).
- [ ] Sliding window: maior subarray com no máximo `k` valores distintos.
- [ ] Gerar todas as permutações de `n ≤ 8` por recursão e por `next_permutation`; comparar a ordem.
- [ ] N-Queens com backtracking (contar soluções para n = 8).
- [ ] Sieve até 10⁷ + menor fator primo (SPF) + fatoração de q números.

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | CF 230A — Dragons | Codeforces | Codeforces Round 142 (Div. 2) | 1000 | L1 | Greedy | [abrir](https://codeforces.com/problemset/problem/230/A) |
| 2 | CF 26A — Almost Prime | Codeforces | Codeforces Beta Round 26 (Codeforces format) | 900 | L1 | Number Theory | [abrir](https://codeforces.com/problemset/problem/26/A) |
| 3 | CF 6C — Alice, Bob and Chocolate | Codeforces | Codeforces Beta Round 6 (Div. 2 Only) | 1200 | L2 | Two Pointers | [abrir](https://codeforces.com/problemset/problem/6/C) |
| 4 | CF 1354B — Ternary String | Codeforces | Educational Codeforces Round 87 (Rated for Div. 2) | 1200 | L2 | Sliding Window | [abrir](https://codeforces.com/problemset/problem/1354/B) |
| 5 | CF 363B — Fence | Codeforces | Codeforces Round 211 (Div. 2) | 1100 | L2 | Sliding Window | [abrir](https://codeforces.com/problemset/problem/363/B) |
| 6 | CF 1097B — Petr and a Combination Lock | Codeforces | Hello 2019 | 1200 | L2 | Brute Force | [abrir](https://codeforces.com/problemset/problem/1097/B) |
| 7 | CF 1360D — Buying Shovels | Codeforces | Codeforces Round 644 (Div. 3) | 1300 | L2 | Number Theory | [abrir](https://codeforces.com/problemset/problem/1360/D) |
| 8 | CSES 1090 — Ferris Wheel | CSES | CSES Problem Set | — | L2 | Two Pointers | [abrir](https://cses.fi/problemset/task/1090) |
| 9 | CSES 1660 — Subarray Sums I | CSES | CSES Problem Set | — | L2 | Sliding Window | [abrir](https://cses.fi/problemset/task/1660) |
| 10 | CSES 1661 — Subarray Sums II | CSES | CSES Problem Set | — | L2 | Prefix Sums | [abrir](https://cses.fi/problemset/task/1661) |
| 11 | CSES 1622 — Creating Strings | CSES | CSES Problem Set | — | L2 | Recursion | [abrir](https://cses.fi/problemset/task/1622) |
| 12 | CSES 1623 — Apple Division | CSES | CSES Problem Set | — | L2 | Backtracking | [abrir](https://cses.fi/problemset/task/1623) |
| 13 | CSES 1713 — Counting Divisors | CSES | CSES Problem Set | — | L2 | Number Theory | [abrir](https://cses.fi/problemset/task/1713) |
| 14 | CF 660C — Hard Process | Codeforces | Educational Codeforces Round 11 | 1600 | L3 | Sliding Window | [abrir](https://codeforces.com/problemset/problem/660/C) |
| 15 | CF 1324D — Pair of Topics | Codeforces | Codeforces Round 627 (Div. 3) | 1400 | L3 | Two Pointers | [abrir](https://codeforces.com/problemset/problem/1324/D) |
| 16 | CF 545C — Woodcutters | Codeforces | Codeforces Round 303 (Div. 2) | 1500 | L3 | Greedy | [abrir](https://codeforces.com/problemset/problem/545/C) |
| 17 | CF 550B — Preparing Olympiad | Codeforces | Codeforces Round 306 (Div. 2) | 1400 | L3 | Backtracking | [abrir](https://codeforces.com/problemset/problem/550/B) |
| 18 | CF 762A — k-th divisor | Codeforces | Educational Codeforces Round 17 | 1400 | L3 | Number Theory | [abrir](https://codeforces.com/problemset/problem/762/A) |
| 19 | CSES 1641 — Sum of Three Values | CSES | CSES Problem Set | — | L3 | Two Pointers | [abrir](https://cses.fi/problemset/task/1641) |
| 20 | CSES 1624 — Chessboard and Queens | CSES | CSES Problem Set | — | L3 | Backtracking | [abrir](https://cses.fi/problemset/task/1624) |
| 21 | CSES 1081 — Common Divisors | CSES | CSES Problem Set | — | L3 | Number Theory | [abrir](https://cses.fi/problemset/task/1081) |

**Distribuição:** L1: 2 · L2: 11 · L3: 8 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Codeforces Round 627 (Div. 3) | Codeforces | 120 min | Two pointers / sorting (D). | [abrir](https://codeforces.com/contest/1324) |
| 2 | Codeforces Round 644 (Div. 3) | Codeforces | 120 min | Number theory (D) e implementação. | [abrir](https://codeforces.com/contest/1360) |
| 3 | Topic Contest: Two Pointers & Greedy | VJudge | 120 min | 6 problemas da tabela ainda não abertos. | [criar no VJudge](https://vjudge.net/contest) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q1 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-03-01) AND start_time_utc < date(2027-04-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Two Pointers + Sliding Window | CF 6C, 1354B, 363B, CSES 1090/1660 |
| 2 | Greedy + Recursion | CF 230A, 545C, CSES 1622/1623; N-Queens |
| 3 | Number Theory + Backtracking | CF 26A, 1360D, 762A, 550B, CSES 1713/1624 |
| 4 | Revisão do trimestre | Re-solve de tudo marcado `Needs Re-solving`; virtuais 1324/1360 |
| 5 | Q1 Assessment | [[Quarterly Assessment]] + [[Monthly Review]] + decisão do Gate G1 |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] Two Pointers Collection
- [ ] Sliding Window Collection
- [ ] Greedy Collection
- [ ] Number Theory Lab
- [ ] Q1 Assessment

## 10. Monthly Assessment
- **Q1 Assessment** ([[Quarterly Assessment]]): virtual de 120 min com 5 problemas inéditos L1–L3 cobrindo Q1 (montar no VJudge com problemas que você **não** abriu).
- **Implementação:** template + sieve + two pointers de memória.
- **Gate G1:** ver requisitos em [[Q1 Overview]].
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 16 problemas resolvidos, ≥ 60% independentes.
- [ ] Greedy Collection com prova escrita de ≥ 3 greedys.
- [ ] Q1 Assessment ≥ 70/100.

**Próximo módulo →** [[2027-04 Advanced Greedy & Binary Search]]
