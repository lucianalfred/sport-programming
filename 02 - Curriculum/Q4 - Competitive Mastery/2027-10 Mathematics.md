---
type: curriculum-month
module: M10
month: 2027-10
quarter: Q4
status: Not Started
prerequisites: ["Number Theory", "Dynamic Programming"]
topics: ["Modular Arithmetic", "Combinatorics", "Probability", "Matrix Exponentiation", "Game Theory", "Computational Geometry"]
deliverables: ["Math Handbook", "Math Collection", "Math Contest"]
assessment_result:
problems_listed: 21
verified_on: 2026-12-16
tags: [curriculum, curriculum/q4]
---

# M10 · Mathematics (outubro 2027)

**Trimestre:** [[Q4 Overview|Q4 — Competitive Mastery]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q4 Overview]].

## 1. Learning Objectives
- [ ] Aritmética modular sem overflow; exponenciação rápida; inverso modular (Fermat).
- [ ] Pré-computar fatoriais/inversos e calcular `C(n, k) mod p` em O(1).
- [ ] Stars and bars, inclusão-exclusão, derangements.
- [ ] Matrix exponentiation para recorrências lineares (Fibonacci, contagem de caminhos).
- [ ] Game theory: Nim, Sprague-Grundy.
- [ ] Geometria com inteiros: cross product, orientação, interseção de segmentos, área (shoelace), convex hull.

## 2. Main Topics & Subtopics
- **Modular Arithmetic**
    - `(a*b) % m` com `ll`
    - Binary exponentiation
    - Inverso modular (Fermat, extended Euclid)
    - Exponentiation II: `a^(b^c)` com Fermat
- **Combinatorics**
    - Fatoriais + inversos
    - Stars and bars
    - Inclusão-exclusão
    - Derangements
- **Probability**
    - Expectativa linear
    - DP de probabilidade
- **Matrix Exponentiation**
    - Multiplicação de matrizes mod p
    - Recorrência linear em O(k³ log n)
- **Game Theory**
    - Posições P/N
    - Nim e XOR
    - Grundy numbers
- **Computational Geometry**
    - Cross product e orientação
    - Interseção de segmentos
    - Shoelace
    - Monotone chain

## 3. Prerequisites
- Number Theory
- Dynamic Programming
- Módulo anterior: [[2027-09 Advanced DP & Strings]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| Modular Arithmetic | [CP-Algorithms — Binary Exponentiation](https://cp-algorithms.com/algebra/binary-exp.html) · [Modular Inverse](https://cp-algorithms.com/algebra/module-inverse.html) · [USACO Guide — Modular Arithmetic](https://usaco.guide/gold/modular) |
| Combinatorics | [CP-Algorithms — Binomial Coefficients](https://cp-algorithms.com/combinatorics/binomial-coefficients.html) · [Inclusion-Exclusion](https://cp-algorithms.com/combinatorics/inclusion-exclusion.html) · [USACO Guide — Combinatorics](https://usaco.guide/gold/combo) |
| Probability / Combinatória (local) | [[Analise combinatoria e probabilidade.pdf\|Análise combinatória e probabilidade]] |
| Game Theory | [CP-Algorithms — Sprague-Grundy / Nim](https://cp-algorithms.com/game_theory/sprague-grundy-nim.html) |
| Computational Geometry | [CP-Algorithms — Oriented area](https://cp-algorithms.com/geometry/oriented-triangle-area.html) · [Convex Hull](https://cp-algorithms.com/geometry/convex-hull.html) |
| Visão geral | [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — caps. 21–25, 29–30 |

## 5. C++ Implementation Exercises
- [ ] Math Handbook: `power`, `inv`, `fact/invfact`, `C(n,k)`, matriz 2×2 e k×k — cada uma com teste.
- [ ] Gerar a tabela de Grundy de um jogo de subtração e achar o período.
- [ ] Convex hull (monotone chain) com pontos colineares tratados.
- [ ] Verificar fórmula de stars and bars com força bruta para n, k pequenos.

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | CSES 1095 — Exponentiation | CSES | CSES Problem Set | — | L1 | Modular Arithmetic | [abrir](https://cses.fi/problemset/task/1095) |
| 2 | CSES 1079 — Binomial Coefficients | CSES | CSES Problem Set | — | L2 | Combinatorics | [abrir](https://cses.fi/problemset/task/1079) |
| 3 | CSES 1715 — Creating Strings II | CSES | CSES Problem Set | — | L2 | Combinatorics | [abrir](https://cses.fi/problemset/task/1715) |
| 4 | CSES 1716 — Distributing Apples | CSES | CSES Problem Set | — | L2 | Combinatorics | [abrir](https://cses.fi/problemset/task/1716) |
| 5 | CSES 1730 — Nim Game I | CSES | CSES Problem Set | — | L2 | Game Theory | [abrir](https://cses.fi/problemset/task/1730) |
| 6 | CSES 2189 — Point Location Test | CSES | CSES Problem Set | — | L2 | Computational Geometry | [abrir](https://cses.fi/problemset/task/2189) |
| 7 | CSES 2191 — Polygon Area | CSES | CSES Problem Set | — | L2 | Computational Geometry | [abrir](https://cses.fi/problemset/task/2191) |
| 8 | CF 185A — Plant | Codeforces | Codeforces Round 118 (Div. 1) | 1300 | L2 | Matrix Exponentiation | [abrir](https://codeforces.com/problemset/problem/185/A) |
| 9 | CSES 1712 — Exponentiation II | CSES | CSES Problem Set | — | L3 | Modular Arithmetic | [abrir](https://cses.fi/problemset/task/1712) |
| 10 | CSES 1717 — Christmas Party | CSES | CSES Problem Set | — | L3 | Combinatorics | [abrir](https://cses.fi/problemset/task/1717) |
| 11 | CSES 2185 — Prime Multiples | CSES | CSES Problem Set | — | L3 | Combinatorics | [abrir](https://cses.fi/problemset/task/2185) |
| 12 | CSES 1722 — Fibonacci Numbers | CSES | CSES Problem Set | — | L3 | Matrix Exponentiation | [abrir](https://cses.fi/problemset/task/1722) |
| 13 | CSES 1096 — Throwing Dice | CSES | CSES Problem Set | — | L3 | Matrix Exponentiation | [abrir](https://cses.fi/problemset/task/1096) |
| 14 | CSES 1098 — Nim Game II | CSES | CSES Problem Set | — | L3 | Game Theory | [abrir](https://cses.fi/problemset/task/1098) |
| 15 | CSES 1729 — Stick Game | CSES | CSES Problem Set | — | L3 | Game Theory | [abrir](https://cses.fi/problemset/task/1729) |
| 16 | CSES 2190 — Line Segment Intersection | CSES | CSES Problem Set | — | L3 | Computational Geometry | [abrir](https://cses.fi/problemset/task/2190) |
| 17 | CSES 2195 — Convex Hull | CSES | CSES Problem Set | — | L3 | Computational Geometry | [abrir](https://cses.fi/problemset/task/2195) |
| 18 | CF 678C — Joty and Chocolate | Codeforces | Educational Codeforces Round 13 | 1600 | L3 | Number Theory | [abrir](https://codeforces.com/problemset/problem/678/C) |
| 19 | CF 1312D — Count the Arrays | Codeforces | Educational Codeforces Round 83 (Rated for Div. 2) | 1700 | L3 | Combinatorics | [abrir](https://codeforces.com/problemset/problem/1312/D) |
| 20 | CF 300C — Beautiful Numbers | Codeforces | Codeforces Round 181 (Div. 2) | 1800 | L4 | Combinatorics | [abrir](https://codeforces.com/problemset/problem/300/C) |
| 21 | CF 1366D — Two Divisors | Codeforces | Educational Codeforces Round 89 (Rated for Div. 2) | 2000 | L4 | Number Theory | [abrir](https://codeforces.com/problemset/problem/1366/D) |

**Distribuição:** L1: 1 · L2: 7 · L3: 11 · L4: 2 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Educational Codeforces Round 83 (Rated for Div. 2) | Codeforces | 120 min | D é combinatória — Math Contest. | [abrir](https://codeforces.com/contest/1312) |
| 2 | Educational Codeforces Round 89 (Rated for Div. 2) | Codeforces | 120 min | D é number theory. | [abrir](https://codeforces.com/contest/1366) |
| 3 | Educational Codeforces Round 13 | Codeforces | 120 min | C (inclusão-exclusão / lcm). | [abrir](https://codeforces.com/contest/678) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q4 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-10-01) AND start_time_utc < date(2027-11-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Modular + exponenciação | CSES 1095/1712, CF 678C |
| 2 | Combinatória | CSES 1079/1715/1716/1717/2185, CF 1312D, 300C |
| 3 | Matrix expo + game theory | CSES 1722/1096/1730/1098/1729, CF 185A |
| 4 | Geometria + Math Contest | CSES 2189/2190/2191/2195; virtual 1312 |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] Math Handbook
- [ ] Math Collection
- [ ] Math Contest

## 10. Monthly Assessment
- **Math Contest:** virtual [Educational Codeforces Round 83](https://codeforces.com/contest/1312) — meta ≥ 4.
- **Implementação:** `power`, `inv`, `C(n,k)` e matriz de memória.
- **Explicação:** provar por que a estratégia de Nim funciona (XOR = 0 ⇒ posição P).
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 14 problemas resolvidos, ≥ 50% independentes.
- [ ] Math Handbook completo na Code Library.

**Próximo módulo →** [[2027-11 Advanced Techniques]]
