---
type: curriculum-quarter
quarter: Q1
title: "Q1 — Foundations"
status: Not Started
gate: G1
verified_on: 2026-12-16
tags: [curriculum, curriculum/q1]
---

# Q1 — Foundations (jan–mar 2027)

**Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]] · [[Contest Dashboard]]

> C++17, complexidade e os padrões fundamentais (sorting, binary search, prefix sums, two pointers, greedy, number theory).
>
> **Pergunta que você deve conseguir responder no fim:** “Qual é a complexidade-alvo e qual técnica básica (sorting, binary search, prefix, two pointers, greedy) resolve isto?”

## 1. Módulos
| Mês | Módulo | Tópicos | Problemas | Deliverables |
|---|---|---|---|---|
| janeiro | [[2027-01 Diagnostic & C++ for CP\|M01 · Diagnostic & C++ for CP]] | C++ STL, Implementation, Strings, Brute Force | 22 | C++ CP Template, Complexity Reference, Initial Diagnostic Report, Portfolio inicial, Relatório do 1º contest |
| fevereiro | [[2027-02 Complexity & Fundamental Algorithms\|M02 · Complexity & Fundamental Algorithms]] | Complexity Analysis, Sorting, Binary Search, Prefix Sums, Difference Arrays, Hashing and Frequency Counting | 18 | Sorting Lab, Binary Search Set, Prefix Sum Collection, Complexity Exercises |
| março | [[2027-03 Fundamental Patterns\|M03 · Fundamental Patterns]] | Two Pointers, Sliding Window, Greedy, Recursion, Backtracking, Number Theory | 21 | Two Pointers Collection, Sliding Window Collection, Greedy Collection, Number Theory Lab, Q1 Assessment |

## 2. Progresso 🔌
```dataview
TABLE WITHOUT ID file.link AS "Módulo", month AS "Mês", status AS "Status", assessment_result AS "Assessment"
WHERE type = "curriculum-month" AND quarter = "Q1" AND !contains(file.folder, "15 - Templates")
SORT month ASC
```

```dataview
TABLE WITHOUT ID status AS "Status", length(rows) AS "Problemas"
WHERE type = "problem" AND contains(list("2027-01", "2027-02", "2027-03"), curriculum_month) AND !contains(file.folder, "15 - Templates")
GROUP BY status
```

## 3. Progression Gate G1
Q1 Assessment ≥ 70/100 · ≥ 60% dos problemas L1–L2 resolvidos de forma independente · template C++ escrito de memória · virtual Div. 3/Div. 4 com ≥ 3 problemas.

Se o gate não for cumprido, o próximo trimestre começa **em paralelo** com 30% do tempo em revisão (ver [[Annual Roadmap#5. Progression Gates (competência, não calendário)]]).

## 4. Contests abertos / próximos

### Aquecimento — antes do início (dezembro 2026)
Úteis durante a [[Diagnostic Assessment]]. Conferidos em 2026-12-16.

| Data (UTC) | Contest | Plataforma | Duração | Para quem | Nota |
|---|---|---|---|---|---|
| 2026-12-20 09:05 | [2026-2027 ICPC, SWERC (Unrated, Online Mirror, ICPC Rules, Teams Preferred)](https://codeforces.com/contest/2299) | Codeforces | 300 min | P3–P4 / treino em equipe | [[2026-12-20 CF ICPC SWERC Mirror\|nota]] |
| 2026-12-20 12:00 | [UNIQUE VISION Programming Contest 2026 (Christmas) (AtCoder Beginner Contest 489)](https://atcoder.jp/contests/abc489) | AtCoder | 100 min | Todas as trilhas | [[2026-12-20 AtCoder ABC 489\|nota]] |
| 2026-12-22 14:35 | [Codeforces Round 1142 (Div. 3)](https://codeforces.com/contest/2304) | Codeforces | 180 min | P0–P2 | [[2026-12-22 CF Round 1142 (Div. 3)\|nota]] |
| 2026-12-24 14:35 | [Codeforces Round 1143 (Div. 3)](https://codeforces.com/contest/2305) | Codeforces | 150 min | P0–P2 | [[2026-12-24 CF Round 1143 (Div. 3)\|nota]] |
| 2026-12-26 12:00 | [AtCoder Goods Programming Contest (AtCoder Beginner Contest 490)](https://atcoder.jp/contests/abc490) | AtCoder | 100 min | Todas as trilhas | [[2026-12-26 AtCoder ABC 490\|nota]] |
| 2026-12-26 14:35 | [Codeforces Round 1144 (Div. 2)](https://codeforces.com/contest/2300) | Codeforces | 120 min | P2–P4 | [[2026-12-26 CF Round 1144 (Div. 2)\|nota]] |
| 2026-12-29 14:35 | [Good Bye 2026](https://codeforces.com/contest/2301) | Codeforces | 180 min | Todas (meta: A–B) | [[2026-12-29 CF Good Bye 2026\|nota]] |

### Confirmados dentro de Q1
Conferidos na fonte oficial em 2026-12-16.

| Data (UTC) | Contest | Plataforma | Duração | Para quem | Nota |
|---|---|---|---|---|---|
| 2027-01-02 12:00 | [AtCoder Beginner Contest 491 (Promotion of Engineer Guild Fes)](https://atcoder.jp/contests/abc491) | AtCoder | 100 min | Todas as trilhas | [[2027-01-02 AtCoder ABC 491\|nota]] |
| 2027-01-09 12:00 | [AtCoder Beginner Contest 492 (Promotion of Engineer Guild Fes)](https://atcoder.jp/contests/abc492) | AtCoder | 100 min | Todas as trilhas | [[2027-01-09 AtCoder ABC 492\|nota]] |
| 2027-01-10 12:00 | [ALGO ARTIS Programming Contest 2027 January (AtCoder Regular Contest 235)](https://atcoder.jp/contests/arc235) | AtCoder | 120 min | P3–P4 (outros: só problema A) | [[2027-01-10 AtCoder ARC 235\|nota]] |

### Todos os contests registrados neste trimestre 🔌
```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", plan_to_participate AS "Vou?"
WHERE type = "open-contest" AND start_time_utc >= date(2027-01-01) AND start_time_utc < date(2027-04-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

### Séries recorrentes para esta fase
| Série | Plataforma | Frequência típica | Meta nesta fase | Modo |
|---|---|---|---|---|
| AtCoder Beginner Contest (ABC) | AtCoder | Semanal, normalmente sábado 12:00 UTC (21:00 JST), 100 min | A–C sempre; D como meta no fim de março | Official |
| Codeforces Div. 4 | Codeforces | Irregular (algumas por trimestre) | A–E | Official |
| Codeforces Div. 3 | Codeforces | ≈ 2–4 por mês | A–C, D no fim de março | Official |
| AtCoder Weekday Contest (Beta) | AtCoder | Dias úteis, 60 min (formato novo, ainda Beta) | Aquecimento opcional | Practice |

> Frequências são padrões históricos, não promessas. Fonte de verdade: [Codeforces contests](https://codeforces.com/contests) · [AtCoder contests](https://atcoder.jp/contests/) · [clist.by](https://clist.by/).

## 5. Virtual contests da fase
| Mês | Contest | Plataforma | Objetivo |
|---|---|---|---|
| janeiro | [AtCoder Beginners Selection](https://atcoder.jp/contests/abs) | AtCoder | Prática livre (não é contest cronometrado): os 10 problemas clássicos de entrada no AtCoder. |
| janeiro | [Codeforces Round 640 (Div. 4)](https://codeforces.com/contest/1352) | Codeforces | 1º virtual completo. Meta: ≥ 3 problemas. |
| janeiro | [Codeforces Round 827 (Div. 4)](https://codeforces.com/contest/1742) | Codeforces | Repetir o formato no fim do mês; comparar com o anterior. |
| fevereiro | [Codeforces Round 790 (Div. 4)](https://codeforces.com/contest/1676) | Codeforces | Binary search + prefix sums aparecem em E/F. |
| fevereiro | [Codeforces Round 719 (Div. 3)](https://codeforces.com/contest/1520) | Codeforces | Hashing/frequência (D) e greedy (E). |
| fevereiro | Topic Contest: Sorting & Binary Search | VJudge | Montar no VJudge com 6 problemas da tabela que você ainda não abriu. |
| março | [Codeforces Round 627 (Div. 3)](https://codeforces.com/contest/1324) | Codeforces | Two pointers / sorting (D). |
| março | [Codeforces Round 644 (Div. 3)](https://codeforces.com/contest/1360) | Codeforces | Number theory (D) e implementação. |
| março | Topic Contest: Two Pointers & Greedy | VJudge | 6 problemas da tabela ainda não abertos. |
