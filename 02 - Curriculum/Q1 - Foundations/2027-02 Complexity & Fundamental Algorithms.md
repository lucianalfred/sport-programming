---
type: curriculum-month
module: M02
month: 2027-02
quarter: Q1
status: Not Started
prerequisites: ["C++ STL", "Implementation"]
topics: ["Complexity Analysis", "Sorting", "Binary Search", "Prefix Sums", "Difference Arrays", "Hashing and Frequency Counting"]
deliverables: ["Sorting Lab", "Binary Search Set", "Prefix Sum Collection", "Complexity Exercises"]
assessment_result:
problems_listed: 18
verified_on: 2026-12-16
tags: [curriculum, curriculum/q1]
---

# M02 · Complexity & Fundamental Algorithms (fevereiro 2027)

**Trimestre:** [[Q1 Overview|Q1 — Foundations]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q1 Overview]].

## 1. Learning Objectives
- [ ] Calcular Big-O de loops aninhados, recursão simples e custo amortizado; decidir a complexidade-alvo pelas restrições.
- [ ] Usar `sort` com comparators customizados e saber quando ordenar resolve o problema.
- [ ] Implementar binary search manual (invariante `lo`/`hi`) e usar `lower_bound`/`upper_bound` corretamente.
- [ ] Responder range-sum queries em O(1) com prefix sums (1D e 2D).
- [ ] Aplicar range updates com difference arrays.
- [ ] Usar `map`/`unordered_map` para contagem de frequência e pares com diferença/soma fixa.

## 2. Main Topics & Subtopics
- **Complexity Analysis**
    - Big-O / Ω / Θ
    - Tabela n → complexidade permitida (10⁵ → O(n log n), 10³ → O(n²)…)
    - Custo amortizado (`push_back`, two pointers)
- **Sorting**
    - `sort`, `stable_sort`, comparators e lambdas
    - Ordenar pares/índices
    - Counting sort quando os valores são pequenos
- **Binary Search**
    - Binary search em array ordenado
    - `lower_bound` / `upper_bound` / contagem em intervalo
    - Invariantes e loops que não terminam
- **Prefix Sums**
    - Prefix 1D e 2D
    - Soma de subarray = `p[r] - p[l-1]`
    - Prefix + map (subarrays com soma k)
- **Difference Arrays**
    - Atualizar `[l, r]` em O(1)
    - Reconstrução com prefix sum
    - Contar quantas vezes cada posição é usada
- **Hashing and Frequency Counting**
    - `map` vs `unordered_map` (e anti-hash)
    - Transformar `a[j]-a[i]=j-i` em `a[i]-i`

## 3. Prerequisites
- C++ STL
- Implementation
- Módulo anterior: [[2027-01 Diagnostic & C++ for CP]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| Complexity Analysis | [USACO Guide — Time Complexity](https://usaco.guide/bronze/time-comp) |
| Sorting | [USACO Guide — Intro to Sorting](https://usaco.guide/bronze/intro-sorting) · [Custom Comparators](https://usaco.guide/silver/sorting-custom) |
| Binary Search | [CP-Algorithms — Binary Search](https://cp-algorithms.com/num_methods/binary_search.html) · [USACO Guide — Binary Search on Sorted Array](https://usaco.guide/silver/binary-search-sorted) |
| Prefix Sums / Difference Arrays | [USACO Guide — Prefix Sums](https://usaco.guide/silver/prefix-sums) |
| Visão geral | [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — caps. 2–3 · [[Entendendo Algoritmos - Um Guia Ilustrado Para Programadores e Outros Curiosos - Autor (Aditya Y. Bhargava).pdf\|Entendendo Algoritmos]] — caps. 1 (binary search) e 4 (quicksort) |
| Curso interativo | [Codeforces EDU — Binary Search](https://codeforces.com/edu/courses) |

## 5. C++ Implementation Exercises
- [ ] Implementar `lower_bound` manual e comparar com a STL em 10⁵ queries aleatórias (stress test).
- [ ] Implementar merge sort e contar inversões.
- [ ] Prefix sum 2D: soma de qualquer retângulo em O(1).
- [ ] Difference array: aplicar `q` updates `[l, r] += x` e imprimir o array final.
- [ ] Tabela de complexidades: para 10 trechos de código, escrever Big-O e justificar.

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | CF 702A — Maximum Increase | Codeforces | Educational Codeforces Round 15 | 800 | L1 | Implementation | [abrir](https://codeforces.com/problemset/problem/702/A) |
| 2 | CSES 1621 — Distinct Numbers | CSES | CSES Problem Set | — | L1 | Sorting | [abrir](https://cses.fi/problemset/task/1621) |
| 3 | CSES 1646 — Static Range Sum Queries | CSES | CSES Problem Set | — | L1 | Prefix Sums | [abrir](https://cses.fi/problemset/task/1646) |
| 4 | CF 474B — Worms | Codeforces | Codeforces Round 271 (Div. 2) | 1200 | L2 | Binary Search | [abrir](https://codeforces.com/problemset/problem/474/B) |
| 5 | CF 492B — Vanya and Lanterns | Codeforces | Codeforces Round 280 (Div. 2) | 1200 | L2 | Sorting | [abrir](https://codeforces.com/problemset/problem/492/B) |
| 6 | CF 489B — BerSU Ball | Codeforces | Codeforces Round 277.5 (Div. 2) | 1200 | L2 | Sorting | [abrir](https://codeforces.com/problemset/problem/489/B) |
| 7 | CF 451B — Sort the Array | Codeforces | Codeforces Round 258 (Div. 2) | 1300 | L2 | Sorting | [abrir](https://codeforces.com/problemset/problem/451/B) |
| 8 | CF 368B — Sereja and Suffixes | Codeforces | Codeforces Round 215 (Div. 2) | 1100 | L2 | Prefix Sums | [abrir](https://codeforces.com/problemset/problem/368/B) |
| 9 | CF 433B — Kuriyama Mirai's Stones | Codeforces | Codeforces Round 248 (Div. 2) | 1200 | L2 | Prefix Sums | [abrir](https://codeforces.com/problemset/problem/433/B) |
| 10 | CF 1676E — Eating Queries | Codeforces | Codeforces Round 790 (Div. 4) | 1100 | L2 | Binary Search | [abrir](https://codeforces.com/problemset/problem/1676/E) |
| 11 | CF 4C — Registration System | Codeforces | Codeforces Beta Round 4 (Div. 2 Only) | 1300 | L2 | Hashing and Frequency Counting | [abrir](https://codeforces.com/problemset/problem/4/C) |
| 12 | CF 1520D — Same Differences | Codeforces | Codeforces Round 719 (Div. 3) | 1200 | L2 | Hashing and Frequency Counting | [abrir](https://codeforces.com/problemset/problem/1520/D) |
| 13 | CF 1915E — Romantic Glasses | Codeforces | Codeforces Round 918 (Div. 4) | 1300 | L2 | Prefix Sums | [abrir](https://codeforces.com/problemset/problem/1915/E) |
| 14 | CSES 1640 — Sum of Two Values | CSES | CSES Problem Set | — | L2 | Sorting | [abrir](https://cses.fi/problemset/task/1640) |
| 15 | CSES 1643 — Maximum Subarray Sum | CSES | CSES Problem Set | — | L2 | Prefix Sums | [abrir](https://cses.fi/problemset/task/1643) |
| 16 | CF 295A — Greg and Array | Codeforces | Codeforces Round 179 (Div. 1) | 1400 | L3 | Difference Arrays | [abrir](https://codeforces.com/problemset/problem/295/A) |
| 17 | CF 276C — Little Girl and Maximum Sum | Codeforces | Codeforces Round 169 (Div. 2) | 1500 | L3 | Difference Arrays | [abrir](https://codeforces.com/problemset/problem/276/C) |
| 18 | AC abc143_d — Triangles | AtCoder | ABC 143 | est. 686 | L3 | Binary Search | [abrir](https://atcoder.jp/contests/abc143/tasks/abc143_d) |

**Distribuição:** L1: 3 · L2: 12 · L3: 3 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Codeforces Round 790 (Div. 4) | Codeforces | 120 min | Binary search + prefix sums aparecem em E/F. | [abrir](https://codeforces.com/contest/1676) |
| 2 | Codeforces Round 719 (Div. 3) | Codeforces | 120 min | Hashing/frequência (D) e greedy (E). | [abrir](https://codeforces.com/contest/1520) |
| 3 | Topic Contest: Sorting & Binary Search | VJudge | 120 min | Montar no VJudge com 6 problemas da tabela que você ainda não abriu. | [criar no VJudge](https://vjudge.net/contest) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q1 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-02-01) AND start_time_utc < date(2027-03-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Complexidade + Sorting | Complexity Exercises; CF 492B, 489B, 451B, CSES 1621 |
| 2 | Binary Search | CF 474B, 1676E, AtCoder abc143_d, CSES 1640; lower_bound manual |
| 3 | Prefix Sums + Difference Arrays | CF 368B, 433B, 295A, 276C, 1915E, CSES 1643/1646 |
| 4 | Hashing + consolidação | CF 4C, 1520D; virtual 1676 + upsolving; Monthly Assessment |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] Sorting Lab
- [ ] Binary Search Set
- [ ] Prefix Sum Collection
- [ ] Complexity Exercises

## 10. Monthly Assessment
- **Prova prática (120 min):** virtual [Codeforces Round 719 (Div. 3)](https://codeforces.com/contest/1520) — meta ≥ 4.
- **Implementação:** binary search manual sem off-by-one + prefix 2D de memória.
- **Complexidade:** dado `n ≤ 2·10⁵`, justificar por que O(n²) não passa e propor O(n log n).
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 14 problemas resolvidos, ≥ 65% independentes.
- [ ] Sorting Lab, Binary Search Set e Prefix Sum Collection documentados.
- [ ] Nenhum WA por overflow repetido (se houver, entrada no [[Mistake Journal Entry|Mistake Journal]]).

**Próximo módulo →** [[2027-03 Fundamental Patterns]]
