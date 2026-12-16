---
type: curriculum-quarter
quarter: Q4
title: "Q4 — Competitive Mastery"
status: Not Started
gate: G4
verified_on: 2026-12-16
tags: [curriculum, curriculum/q4]
---

# Q4 — Competitive Mastery (out–dez 2027)

**Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]] · [[Contest Dashboard]]

> Matemática para CP, técnicas avançadas (flow, DP optimization, offline/Mo's) e contest intensivo.
>
> **Pergunta que você deve conseguir responder no fim:** “Como reduzo este problema desconhecido a algo que conheço?”

## 1. Módulos
| Mês | Módulo | Tópicos | Problemas | Deliverables |
|---|---|---|---|---|
| outubro | [[2027-10 Mathematics\|M10 · Mathematics]] | Modular Arithmetic, Combinatorics, Probability, Matrix Exponentiation, Game Theory, Computational Geometry | 21 | Math Handbook, Math Collection, Math Contest |
| novembro | [[2027-11 Advanced Techniques\|M11 · Advanced Techniques]] | Network Flow, DP Optimization, Convex Hull Trick, Offline Queries, Mo's Algorithm, Divide and Conquer | 15 | Advanced Portfolio, Advanced Challenges, Advanced Virtual Contest |
| dezembro | [[2027-12 Contest Intensive & Final\|M12 · Contest Intensive & Final]] | Constructive Algorithms, Math, Greedy, Dynamic Programming | — | Competitive Programming 2027 Final Portfolio, Annual Assessment |

## 2. Progresso 🔌
```dataview
TABLE WITHOUT ID file.link AS "Módulo", month AS "Mês", status AS "Status", assessment_result AS "Assessment"
WHERE type = "curriculum-month" AND quarter = "Q4" AND !contains(file.folder, "15 - Templates")
SORT month ASC
```

```dataview
TABLE WITHOUT ID status AS "Status", length(rows) AS "Problemas"
WHERE type = "problem" AND contains(list("2027-10", "2027-11", "2027-12"), curriculum_month) AND !contains(file.folder, "15 - Templates")
GROUP BY status
```

## 3. Progression Gate G4
[[Annual Assessment]] — comparado com o [[Initial Diagnostic Report]].

Se o gate não for cumprido, o próximo trimestre começa **em paralelo** com 30% do tempo em revisão (ver [[Annual Roadmap#5. Progression Gates (competência, não calendário)]]).

## 4. Contests abertos / próximos

> [!note] Calendário ainda não publicado
> Em 2026-12-16 nenhuma plataforma havia publicado contests para out–dez 2027. Codeforces e AtCoder anunciam com ~1–3 semanas de antecedência. **Não há datas inventadas aqui**: quando um contest for anunciado, crie a nota com o template [[Open Contest]] em `09 - Contests/Upcoming Contests/` e ele aparece na tabela abaixo.

### Todos os contests registrados neste trimestre 🔌
```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", plan_to_participate AS "Vou?"
WHERE type = "open-contest" AND start_time_utc >= date(2027-10-01) AND start_time_utc < date(2028-01-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

### Séries recorrentes para esta fase
| Série | Plataforma | Frequência típica | Meta nesta fase | Modo |
|---|---|---|---|---|
| Codeforces Div. 2 / Educational | Codeforces | Várias por mês | A–D | Official |
| AtCoder Beginner Contest (ABC) | AtCoder | Semanal | A–F | Official |
| AtCoder Regular Contest (ARC) | AtCoder | Irregular | A–C | Official |
| ICPC mirrors / Gym (Codeforces) | Codeforces | Irregular (mirrors de regionais) | Treino em equipe, 5 h | Virtual |
| Good Bye / Hello (Codeforces) | Codeforces | Fim/início de ano | Contest combinado Div. 1+2 | Official |

> Frequências são padrões históricos, não promessas. Fonte de verdade: [Codeforces contests](https://codeforces.com/contests) · [AtCoder contests](https://atcoder.jp/contests/) · [clist.by](https://clist.by/).

## 5. Virtual contests da fase
| Mês | Contest | Plataforma | Objetivo |
|---|---|---|---|
| outubro | [Educational Codeforces Round 83 (Rated for Div. 2)](https://codeforces.com/contest/1312) | Codeforces | D é combinatória — Math Contest. |
| outubro | [Educational Codeforces Round 89 (Rated for Div. 2)](https://codeforces.com/contest/1366) | Codeforces | D é number theory. |
| outubro | [Educational Codeforces Round 13](https://codeforces.com/contest/678) | Codeforces | C (inclusão-exclusão / lcm). |
| novembro | [Codeforces Round 304 (Div. 2)](https://codeforces.com/contest/546) | Codeforces | E é flow — Advanced Virtual Contest. |
| novembro | Topic Contest: Advanced Techniques | VJudge | 5 problemas da tabela ainda não abertos, 180 min. |
| novembro | [Educational Codeforces Round 197 (Rated for Div. 2)](https://codeforces.com/contest/2293) | Codeforces | Contest recente (dez/2026) para medir nível atual — mixed. |
| dezembro | [Codeforces Round 1140 (Div. 3)](https://codeforces.com/contest/2295) | Codeforces | Semana 1 — mixed recente (dez/2026). |
| dezembro | [Codeforces Round 1134 (Div. 4)](https://codeforces.com/contest/2290) | Codeforces | Aquecimento de velocidade. |
| dezembro | [Educational Codeforces Round 196 (Rated for Div. 2)](https://codeforces.com/contest/2283) | Codeforces | Semana 2. |
| dezembro | [Codeforces Round 1138 (Div. 3)](https://codeforces.com/contest/2292) | Codeforces | Semana 3. |
| dezembro | [Educational Codeforces Round 195 (Rated for Div. 2)](https://codeforces.com/contest/2276) | Codeforces | Semana 4 — compare com a semana 2. |
