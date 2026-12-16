---
type: curriculum-month
module: M01
month: 2027-01
quarter: Q1
status: Not Started
prerequisites: ["Diagnostic Assessment"]
topics: ["C++ STL", "Implementation", "Strings", "Brute Force"]
deliverables: ["C++ CP Template", "Complexity Reference", "Initial Diagnostic Report", "Portfolio inicial", "Relatório do 1º contest"]
assessment_result:
problems_listed: 22
verified_on: 2026-12-16
tags: [curriculum, curriculum/q1]
---

# M01 · Diagnostic & C++ for CP (janeiro 2027)

**Trimestre:** [[Q1 Overview|Q1 — Foundations]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q1 Overview]].

## 1. Learning Objectives
- [ ] Fazer a [[Diagnostic Assessment]] e registrar o placement (P0–P4) no [[Initial Diagnostic Report]].
- [ ] Montar o ambiente: compilador C++17 (`g++ -std=c++17 -O2 -Wall`), template, script de teste com arquivos de entrada.
- [ ] Escrever o template de contest (Fast I/O, `using ll`, macros mínimas) **de memória** em ≤ 5 min.
- [ ] Dominar `vector`, `pair`, `tuple`, `string`, `sort`, `map`/`set` no nível de uso diário.
- [ ] Ler um enunciado, extrair restrições e estimar a complexidade permitida (≈ 10⁸ operações/s).
- [ ] Fazer o 1º contest oficial (ABC ou Div. 4) e escrever o [[Contest Report]].

## 2. Main Topics & Subtopics
- **Workflow**
    - Compilar e rodar com arquivos (`./a < in.txt`)
    - Flags de debug: `-fsanitize=address,undefined`, `-D_GLIBCXX_DEBUG`
    - Testar casos de borda antes de submeter
- **C++ STL**
    - `vector`, `pair`, `tuple`, `string`, `array`
    - `sort`, `reverse`, `min/max_element`, `accumulate`, `count`
    - `set`, `map`, `multiset` (uso básico)
- **Fast I/O**
    - `ios::sync_with_stdio(false); cin.tie(nullptr);`
    - Não misturar `printf`/`cout` depois de desligar o sync
    - `'\n'` em vez de `endl`
- **Implementation / Strings**
    - Simulação direta
    - Manipulação de caracteres (`tolower`, `isalpha`)
    - Leitura de múltiplos test cases
- **Brute Force**
    - Enumerar todas as opções quando `n` é pequeno
    - Verificar se a força bruta cabe no tempo

## 3. Prerequisites
- [[Diagnostic Assessment]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| C++ STL | [cppreference — Containers](https://en.cppreference.com/w/cpp/container) · [Algorithms](https://en.cppreference.com/w/cpp/algorithm) |
| Complexity Analysis | [USACO Guide — Time Complexity](https://usaco.guide/bronze/time-comp) |
| Brute Force | [USACO Guide — Complete Search](https://usaco.guide/bronze/intro-complete) |
| Visão geral | [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — caps. 1–2 |
| Primeiros passos (AtCoder) | [AtCoder Beginners Selection](https://atcoder.jp/contests/abs) |

## 5. C++ Implementation Exercises
- [ ] Template de contest de memória (cronometrado, meta ≤ 5 min).
- [ ] Ler `n` inteiros, imprimir soma, mínimo, máximo e a lista ordenada — com `ll` e sem overflow.
- [ ] Contar frequência de caracteres de uma string com `array<int,26>` e com `map<char,int>`; comparar.
- [ ] Ordenar `vector<pair<int,int>>` por segundo elemento decrescente (comparator e lambda).
- [ ] Gerar todos os subconjuntos de `n ≤ 15` elementos com bitmask (força bruta).

## 6. Real Problems (verificados)
> [!info] Verificação
> Nomes, contests e ratings conferidos em 2026-12-16 via **Codeforces API** (`problemset.problems`, `contest.list`), **AtCoder** / **AtCoder Problems** (`est.` = dificuldade estimada, ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]) e lista oficial do **CSES**. Problemas CSES e da Educational DP Contest não têm rating oficial: o nível é estimado. Ordenados por nível.

| # | Problem | Judge | Contest | Rating | Level | Topic | URL |
|---|---|---|---|---|---|---|---|
| 1 | CF 71A — Way Too Long Words | Codeforces | Codeforces Beta Round 65 (Div. 2) | 800 | L1 | Strings | [abrir](https://codeforces.com/problemset/problem/71/A) |
| 2 | CF 231A — Team | Codeforces | Codeforces Round 143 (Div. 2) | 800 | L1 | Implementation | [abrir](https://codeforces.com/problemset/problem/231/A) |
| 3 | CF 282A — Bit++ | Codeforces | Codeforces Round 173 (Div. 2) | 800 | L1 | Implementation | [abrir](https://codeforces.com/problemset/problem/282/A) |
| 4 | CF 263A — Beautiful Matrix | Codeforces | Codeforces Round 161 (Div. 2) | 800 | L1 | Implementation | [abrir](https://codeforces.com/problemset/problem/263/A) |
| 5 | CF 339A — Helpful Maths | Codeforces | Codeforces Round 197 (Div. 2) | 800 | L1 | Strings | [abrir](https://codeforces.com/problemset/problem/339/A) |
| 6 | CF 236A — Boy or Girl | Codeforces | Codeforces Round 146 (Div. 2) | 800 | L1 | Strings | [abrir](https://codeforces.com/problemset/problem/236/A) |
| 7 | CF 112A — Petya and Strings | Codeforces | Codeforces Beta Round 85 (Div. 2 Only) | 800 | L1 | Strings | [abrir](https://codeforces.com/problemset/problem/112/A) |
| 8 | CF 281A — Word Capitalization | Codeforces | Codeforces Round 172 (Div. 2) | 800 | L1 | Strings | [abrir](https://codeforces.com/problemset/problem/281/A) |
| 9 | CF 59A — Word | Codeforces | Codeforces Beta Round 55 (Div. 2) | 800 | L1 | Strings | [abrir](https://codeforces.com/problemset/problem/59/A) |
| 10 | CF 69A — Young Physicist | Codeforces | Codeforces Beta Round 63 (Div. 2) | 1000 | L1 | Implementation | [abrir](https://codeforces.com/problemset/problem/69/A) |
| 11 | CF 546A — Soldier and Bananas | Codeforces | Codeforces Round 304 (Div. 2) | 800 | L1 | Implementation | [abrir](https://codeforces.com/problemset/problem/546/A) |
| 12 | CF 118A — String Task | Codeforces | Codeforces Beta Round 89 (Div. 2) | 1000 | L1 | Strings | [abrir](https://codeforces.com/problemset/problem/118/A) |
| 13 | CF 1030A — In Search of an Easy Problem | Codeforces | Technocup 2019 - Elimination Round 1 | 800 | L1 | Implementation | [abrir](https://codeforces.com/problemset/problem/1030/A) |
| 14 | AC abc081_a — Placing Marbles | AtCoder | ABC 081 | est. -418 | L1 | Implementation | [abrir](https://atcoder.jp/contests/abc081/tasks/abc081_a) |
| 15 | AC abc087_b — Coins | AtCoder | ABC 087 | est. 161 | L1 | Brute Force | [abrir](https://atcoder.jp/contests/abc087/tasks/abc087_b) |
| 16 | AC abc083_b — Some Sums | AtCoder | ABC 083 | est. 62 | L1 | Brute Force | [abrir](https://atcoder.jp/contests/abc083/tasks/abc083_b) |
| 17 | AC abc088_b — Card Game for Two | AtCoder | ABC 088 | est. -182 | L1 | Sorting | [abrir](https://atcoder.jp/contests/abc088/tasks/abc088_b) |
| 18 | AC abc085_b — Kagami Mochi | AtCoder | ABC 085 | est. -106 | L1 | C++ STL | [abrir](https://atcoder.jp/contests/abc085/tasks/abc085_b) |
| 19 | CSES 1068 — Weird Algorithm | CSES | CSES Problem Set | — | L1 | Implementation | [abrir](https://cses.fi/problemset/task/1068) |
| 20 | CSES 1083 — Missing Number | CSES | CSES Problem Set | — | L1 | Implementation | [abrir](https://cses.fi/problemset/task/1083) |
| 21 | CSES 1069 — Repetitions | CSES | CSES Problem Set | — | L1 | Strings | [abrir](https://cses.fi/problemset/task/1069) |
| 22 | CSES 1094 — Increasing Array | CSES | CSES Problem Set | — | L1 | Implementation | [abrir](https://cses.fi/problemset/task/1094) |

**Distribuição:** L1: 22 · **Time-box sugerido:** L1 20 min · L2 30 min · L3 45 min · L4 60 min

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | AtCoder Beginners Selection | AtCoder | livre | Prática livre (não é contest cronometrado): os 10 problemas clássicos de entrada no AtCoder. | [abrir](https://atcoder.jp/contests/abs) |
| 2 | Codeforces Round 640 (Div. 4) | Codeforces | 120 min | 1º virtual completo. Meta: ≥ 3 problemas. | [abrir](https://codeforces.com/contest/1352) |
| 3 | Codeforces Round 827 (Div. 4) | Codeforces | 145 min | Repetir o formato no fim do mês; comparar com o anterior. | [abrir](https://codeforces.com/contest/1742) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q1 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-01-01) AND start_time_utc < date(2027-02-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Diagnóstico + ambiente | Diagnostic Assessment completa; template salvo em `12 - Code Library` |
| 2 | STL + Implementation | 8 problemas L1 (CF 71A…263A, CSES 1068/1083) |
| 3 | Strings + Brute Force | 8 problemas (CF 339A…69A, AtCoder ABS); 1º contest oficial |
| 4 | Consolidação | Virtual Div. 4 (1352) + upsolving; re-solve dos que tiveram hint |
| 5 | Fechamento | Virtual 1742 + Monthly Assessment + [[Monthly Review]] |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] C++ CP Template
- [ ] Complexity Reference
- [ ] Initial Diagnostic Report
- [ ] Portfolio inicial
- [ ] Relatório do 1º contest

## 10. Monthly Assessment
- **Prova prática (90 min):** virtual [Codeforces Round 827 (Div. 4)](https://codeforces.com/contest/1742) — meta ≥ 4 problemas.
- **Implementação:** template + leitura de múltiplos test cases de memória, sem consulta.
- **Explicação:** escrever em 5 linhas por que `endl` é lento e quando `int` estoura.
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] ≥ 15 problemas da tabela resolvidos, ≥ 70% de forma independente.
- [ ] Template escrito de memória sem erros de compilação.
- [ ] 1 contest oficial + 2 virtuais com [[Contest Report]]/[[Virtual Contest]] e upsolving `Done`.
- [ ] [[Initial Diagnostic Report]] preenchido com placement.

**Próximo módulo →** [[2027-02 Complexity & Fundamental Algorithms]]
