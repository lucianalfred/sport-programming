---
type: curriculum-month
module: M05
month: 2027-05
quarter: Q2
status: Not Started
prerequisites: ["Recursion", "Prefix Sums"]
topics: ["Dynamic Programming", "Knapsack", "LIS", "LCS"]
deliverables: ["DP Notebook", "DP Pattern Collection", "DP Set", "AtCoder Educational DP Contest (A–L)"]
assessment_result:
problems_listed: 26
verified_on: 2026-12-16
tags: [curriculum, curriculum/q2]
---

# M05 · DP Fundamentals (maio 2027)

**Trimestre:** [[Q2 Overview|Q2 — Intermediate]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q2 Overview]].

## 1. Learning Objectives
- [ ] Definir **estado, transição, caso base e ordem de cálculo** para cada problema antes de codar.
- [ ] Converter memoização (top-down) em tabulação (bottom-up) e vice-versa.
- [ ] Resolver grid DP, knapsack 0/1 e unbounded, coin change (contar vs minimizar), LIS e LCS.
- [ ] Otimizar memória (rolling array) e reconstruir a solução.
- [ ] Resolver ≥ 10 problemas da AtCoder Educational DP Contest (A–L).

## 2. Main Topics & Subtopics
- **Dynamic Programming**
    - Memoização vs tabulação
    - Estado/transição/caso base
    - Reconstrução da resposta
    - Otimização de espaço
- **Knapsack**
    - 0/1 (peso pequeno) e por valor (dp_e)
    - Unbounded / coin change
    - Contar combinações vs permutações (CSES 1635 × 1636)
- **LIS**
    - O(n²)
    - O(n log n) com `lower_bound`
- **LCS**
    - Tabela n×m
    - Edit distance
    - Reconstrução da string

## 3. Prerequisites
- Recursion
- Prefix Sums
- Módulo anterior: [[2027-04 Advanced Greedy & Binary Search]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| Dynamic Programming | [USACO Guide — Intro to DP](https://usaco.guide/gold/intro-dp) · [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — cap. 7 |
| Knapsack | [CP-Algorithms — Knapsack](https://cp-algorithms.com/dynamic_programming/knapsack.html) |
| LIS | [CP-Algorithms — LIS](https://cp-algorithms.com/sequences/longest_increasing_subsequence.html) |
| Intuição | [[Entendendo Algoritmos - Um Guia Ilustrado Para Programadores e Outros Curiosos - Autor (Aditya Y. Bhargava).pdf\|Entendendo Algoritmos]] — cap. 9 (programação dinâmica) |
| Contest-guia | [AtCoder Educational DP Contest](https://atcoder.jp/contests/dp) |

## 5. C++ Implementation Exercises
- [ ] Fibonacci: recursão ingênua → memo → tabulação → O(1) memória.
- [ ] Knapsack 0/1 com reconstrução dos itens escolhidos.
- [ ] LIS O(n log n) imprimindo a subsequência.
- [ ] LCS imprimindo a string.
- [ ] DP Notebook: para cada problema, uma linha `dp[i][j] = …` com significado.

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | AC dp_a — Frog 1 | AtCoder | Educational DP Contest | — | L1 | Dynamic Programming | [abrir](https://atcoder.jp/contests/dp/tasks/dp_a) |
| 2 | CSES 1633 — Dice Combinations | CSES | CSES Problem Set | — | L1 | Dynamic Programming | [abrir](https://cses.fi/problemset/task/1633) |
| 3 | AC dp_b — Frog 2 | AtCoder | Educational DP Contest | — | L2 | Dynamic Programming | [abrir](https://atcoder.jp/contests/dp/tasks/dp_b) |
| 4 | AC dp_c — Vacation | AtCoder | Educational DP Contest | — | L2 | Dynamic Programming | [abrir](https://atcoder.jp/contests/dp/tasks/dp_c) |
| 5 | AC dp_d — Knapsack 1 | AtCoder | Educational DP Contest | — | L2 | Knapsack | [abrir](https://atcoder.jp/contests/dp/tasks/dp_d) |
| 6 | AC dp_h — Grid 1 | AtCoder | Educational DP Contest | — | L2 | Dynamic Programming | [abrir](https://atcoder.jp/contests/dp/tasks/dp_h) |
| 7 | CF 189A — Cut Ribbon | Codeforces | Codeforces Round 119 (Div. 2) | 1300 | L2 | Dynamic Programming | [abrir](https://codeforces.com/problemset/problem/189/A) |
| 8 | CSES 1634 — Minimizing Coins | CSES | CSES Problem Set | — | L2 | Knapsack | [abrir](https://cses.fi/problemset/task/1634) |
| 9 | CSES 1635 — Coin Combinations I | CSES | CSES Problem Set | — | L2 | Knapsack | [abrir](https://cses.fi/problemset/task/1635) |
| 10 | CSES 1636 — Coin Combinations II | CSES | CSES Problem Set | — | L2 | Knapsack | [abrir](https://cses.fi/problemset/task/1636) |
| 11 | CSES 1637 — Removing Digits | CSES | CSES Problem Set | — | L2 | Dynamic Programming | [abrir](https://cses.fi/problemset/task/1637) |
| 12 | CSES 1638 — Grid Paths I | CSES | CSES Problem Set | — | L2 | Dynamic Programming | [abrir](https://cses.fi/problemset/task/1638) |
| 13 | AC dp_e — Knapsack 2 | AtCoder | Educational DP Contest | — | L3 | Knapsack | [abrir](https://atcoder.jp/contests/dp/tasks/dp_e) |
| 14 | AC dp_f — LCS | AtCoder | Educational DP Contest | — | L3 | LCS | [abrir](https://atcoder.jp/contests/dp/tasks/dp_f) |
| 15 | AC dp_g — Longest Path | AtCoder | Educational DP Contest | — | L3 | Dynamic Programming | [abrir](https://atcoder.jp/contests/dp/tasks/dp_g) |
| 16 | AC dp_i — Coins | AtCoder | Educational DP Contest | — | L3 | Dynamic Programming | [abrir](https://atcoder.jp/contests/dp/tasks/dp_i) |
| 17 | AC dp_k — Stones | AtCoder | Educational DP Contest | — | L3 | Dynamic Programming | [abrir](https://atcoder.jp/contests/dp/tasks/dp_k) |
| 18 | AC dp_l — Deque | AtCoder | Educational DP Contest | — | L3 | Dynamic Programming | [abrir](https://atcoder.jp/contests/dp/tasks/dp_l) |
| 19 | CF 1195C — Basketball Exercise | Codeforces | Codeforces Round 574 (Div. 2) | 1400 | L3 | Dynamic Programming | [abrir](https://codeforces.com/problemset/problem/1195/C) |
| 20 | CF 977F — Consecutive Subsequence | Codeforces | Codeforces Round 479 (Div. 3) | 1700 | L3 | LIS | [abrir](https://codeforces.com/problemset/problem/977/F) |
| 21 | CF 467C — George and Job | Codeforces | Codeforces Round 267 (Div. 2) | 1700 | L3 | Dynamic Programming | [abrir](https://codeforces.com/problemset/problem/467/C) |
| 22 | CSES 1158 — Book Shop | CSES | CSES Problem Set | — | L3 | Knapsack | [abrir](https://cses.fi/problemset/task/1158) |
| 23 | CSES 1639 — Edit Distance | CSES | CSES Problem Set | — | L3 | LCS | [abrir](https://cses.fi/problemset/task/1639) |
| 24 | CSES 1145 — Increasing Subsequence | CSES | CSES Problem Set | — | L3 | LIS | [abrir](https://cses.fi/problemset/task/1145) |
| 25 | CSES 1744 — Rectangle Cutting | CSES | CSES Problem Set | — | L3 | Dynamic Programming | [abrir](https://cses.fi/problemset/task/1744) |
| 26 | CSES 1093 — Two Sets II | CSES | CSES Problem Set | — | L3 | Knapsack | [abrir](https://cses.fi/problemset/task/1093) |

**Distribuição:** L1: 2 · L2: 10 · L3: 14 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Educational DP Contest (A–L) | AtCoder | livre | Não é cronometrado: é a coleção-guia do mês (e do Gate G2). | [abrir](https://atcoder.jp/contests/dp) |
| 2 | Topic Contest: DP Classics | VJudge | 150 min | 6 problemas CSES/CF da tabela ainda não abertos, 150 min. | [criar no VJudge](https://vjudge.net/contest) |
| 3 | Codeforces Round 479 (Div. 3) | Codeforces | 120 min | F (Consecutive Subsequence) é DP com map. | [abrir](https://codeforces.com/contest/977) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q2 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-05-01) AND start_time_utc < date(2027-06-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | DP 1D | dp_a–dp_c, CSES 1633/1637, CF 189A |
| 2 | Knapsack + coin change | dp_d/dp_e, CSES 1634–1636/1158 |
| 3 | Grid + LIS/LCS | dp_f/dp_h, CSES 1638/1639/1145, CF 977F |
| 4 | Jogos + intervalos | dp_g/dp_i/dp_k/dp_l, CF 1195C, 467C; DP Set completo |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] DP Notebook
- [ ] DP Pattern Collection
- [ ] DP Set
- [ ] AtCoder Educational DP Contest (A–L)

## 10. Monthly Assessment
- **Prova prática:** virtual VJudge de 150 min com 5 problemas de DP inéditos (L2–L3).
- **Explicação:** para 3 problemas, escrever estado/transição/complexidade sem código.
- **Meta parcial do Gate G2:** ≥ 8 problemas da Educational DP Contest (A–L).
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 16 problemas resolvidos, ≥ 55% independentes.
- [ ] DP Notebook com ≥ 15 entradas.
- [ ] ≥ 8 problemas da Educational DP Contest.

**Próximo módulo →** [[2027-06 Graph Fundamentals]]
