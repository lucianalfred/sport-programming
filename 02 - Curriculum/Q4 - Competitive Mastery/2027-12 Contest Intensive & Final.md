---
type: curriculum-month
module: M12
month: 2027-12
quarter: Q4
status: Not Started
prerequisites: ["Todos os módulos anteriores"]
topics: ["Constructive Algorithms", "Math", "Greedy", "Dynamic Programming"]
deliverables: ["Competitive Programming 2027 Final Portfolio", "Annual Assessment"]
assessment_result:
problems_listed: 0
verified_on: 2026-12-16
tags: [curriculum, curriculum/q4]
---

# M12 · Contest Intensive & Final (dezembro 2027)

**Trimestre:** [[Q4 Overview|Q4 — Competitive Mastery]] · **Mapa:** [[Curriculum Overview]] · [[Annual Roadmap]] · [[Learning Dashboard]]

> [!tip] Como usar este módulo
> 1. Leia os objetivos e estude cada tópico pelo **recurso primário** (§4) — Stage 1–2 da [[Learning Methodology]].
> 2. Faça os exercícios de implementação (§5) antes dos problemas.
> 3. Resolva os problemas (§6) **em ordem de nível**, com time-box. Crie a nota do problema com o template [[Problem Documentation]] quando abrir o problema.
> 4. Faça os virtual contests (§7) com o template [[Virtual Contest]] e acompanhe os contests oficiais da fase em [[Q4 Overview]].

## 1. Learning Objectives
- [ ] Fazer **1 virtual + 1 oficial por semana**, sempre com análise e upsolving.
- [ ] Re-solve dos problemas `Needs Re-solving` do ano (prioridade: maiores fraquezas no [[Weakness Dashboard]]).
- [ ] Treinar gestão de tempo: ler todos os problemas nos primeiros 10 min, ordem de ataque, quando largar um problema.
- [ ] Montar o Final Portfolio e fazer a [[Annual Assessment]].

## 2. Main Topics & Subtopics
- **Contest strategy**
    - Leitura inicial de todos os problemas
    - Time-box por problema
    - Stress test em contest
- **Mixed-topic**
    - Identificar o tópico sem tag
    - Constructive algorithms
    - Problemas interativos (formato)
- **Eliminação de fraquezas**
    - Top-3 categorias do Mistake Journal
    - Re-solve dirigido

## 3. Prerequisites
- Todos os módulos anteriores
- Módulo anterior: [[2027-11 Advanced Techniques]]

## 4. Recommended Study Materials
*(Um recurso primário por tópico; links conferidos em 2026-12-16.)*

| Tópico | Recurso |
|---|---|
| Estratégia | [Competitive Programmer's Handbook (CPH)](https://cses.fi/book/book.pdf) — prefácio e cap. 1 |
| Fraquezas | [[Weakness Dashboard]] · [[Mistake Journal Entry\|Mistake Journal]] |
| Contests | [Codeforces contests](https://codeforces.com/contests) · [AtCoder contests](https://atcoder.jp/contests/) · [clist.by (agregador)](https://clist.by/) |

## 5. C++ Implementation Exercises
- [ ] Reescrever de memória: template, DSU, Dijkstra, Segment Tree lazy, Fenwick, `C(n,k)`, prefix function.
- [ ] Stress test pronto para uso (gerador + brute + diff) em ≤ 5 min.

## 6. Real Problems (verificados)
Dezembro não tem lista fixa: os problemas vêm dos contests (§7) e da fila de re-solve.

```dataview
TABLE WITHOUT ID file.link AS "Problema", primary_topic AS "Tópico", difficulty_level AS "Nível", status AS "Status", review_date AS "Revisão"
WHERE type = "problem" AND (status = "Needs Re-solving" OR status = "Solved After Editorial" OR status = "Solved with Hint") AND !contains(file.folder, "15 - Templates")
SORT review_date ASC
```

## 7. Topic-Based Virtual Contests
*(Contests passados reais, conferidos na Codeforces API / AtCoder. Faça como **virtual**: sem editorial até terminar.)*

| # | Contest | Plataforma | Duração | Objetivo | Link |
|---|---|---|---|---|---|
| 1 | Codeforces Round 1140 (Div. 3) | Codeforces | 135 min | Semana 1 — mixed recente (dez/2026). | [abrir](https://codeforces.com/contest/2295) |
| 2 | Codeforces Round 1134 (Div. 4) | Codeforces | 150 min | Aquecimento de velocidade. | [abrir](https://codeforces.com/contest/2290) |
| 3 | Educational Codeforces Round 196 (Rated for Div. 2) | Codeforces | 120 min | Semana 2. | [abrir](https://codeforces.com/contest/2283) |
| 4 | Codeforces Round 1138 (Div. 3) | Codeforces | 135 min | Semana 3. | [abrir](https://codeforces.com/contest/2292) |
| 5 | Educational Codeforces Round 195 (Rated for Div. 2) | Codeforces | 120 min | Semana 4 — compare com a semana 2. | [abrir](https://codeforces.com/contest/2276) |

> Para virtual no Codeforces: página do contest → *Virtual participation*. No AtCoder: [AtCoder Problems → Virtual Contest](https://kenkoooo.com/atcoder/). Registre com [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### Contests oficiais deste mês
Ver a seção *Contests abertos / próximos* em [[Q4 Overview]].

```dataview
TABLE WITHOUT ID file.link AS "Contest", platform AS "Plataforma", start_time_utc AS "Início (UTC)", duration_min AS "Min", contest_status AS "Status", verified_on AS "Verificado"
WHERE type = "open-contest" AND start_time_utc >= date(2027-12-01) AND start_time_utc < date(2028-01-01) AND !contains(file.folder, "15 - Templates")
SORT start_time_utc ASC
```

## 8. Weekly Practice Objectives
| Semana | Foco | Meta |
|---|---|---|
| 1 | Mixed + oficial | Virtual 2295 + 1 oficial; re-solve fraqueza #1 |
| 2 | Mixed + oficial | Virtual 2283 + 1 oficial; re-solve fraqueza #2 |
| 3 | Mixed + oficial | Virtual 2292 + 1 oficial; re-solve fraqueza #3 |
| 4 | Final | Virtual 2276 + Final Portfolio + [[Annual Assessment]] |

Ritmo diário e semanal: [[Annual Roadmap#6. Ritmo semanal (≈ 90 min por dia útil)]].

## 9. Deliverables
- [ ] Competitive Programming 2027 Final Portfolio
- [ ] Annual Assessment

## 10. Monthly Assessment
- **[[Annual Assessment]]** — comparar com o [[Initial Diagnostic Report]] (mesmos blocos, problemas novos).
- **Final Portfolio:** 10 melhores soluções explicadas, Code Library completa, gráfico de rating.
- Pesos: Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.
- Resultado → preencher `assessment_result` nas propriedades e escrever a [[Monthly Review]].

## 11. Completion Criteria
- [ ] 4 semanas com ≥ 2 contests cada, todos com análise e upsolving `Done`.
- [ ] Annual Assessment feita.
- [ ] Final Portfolio publicado.
