---
type: guide
tags: [academy/meta]
updated: 2026-12-16
---

# Vault Conventions

> [!info] Para que serve esta nota
> Esta é a **fonte única de verdade** (single source of truth) para nomes de propriedades (YAML properties), valores permitidos, nomes de tópicos e regras de verificação. Todos os templates em `15 - Templates/` e todas as queries dos dashboards dependem dela. **Se mudar algo aqui, atualize os templates e dashboards também.**

Ver também: [[Academy Guide]] · [[Learning Methodology]] · [[Main Dashboard]]

---

## 1. Idioma

- **Termos técnicos em inglês** (Binary Search, Prefix Sums, Segment Tree, Upsolving…), porque são os termos usados em editoriais, tags do Codeforces e literatura.
- **Explicações em português.**
- **Nomes de propriedades YAML em inglês, `snake_case`**, sem acentos (as queries do Dataview/Bases ficam mais simples e robustas).

## 2. Nomes de arquivos

| Tipo de nota | Padrão | Exemplo |
|---|---|---|
| Problema Codeforces | `CF <contestId><index> - <Nome>` | `CF 455A - Boredom` |
| Problema AtCoder | `AC <task_id> - <Nome>` | `AC abc085_c - Otoshidama` |
| Problema VJudge | `VJ <OJ>-<id> - <Nome>` (o OJ original vem primeiro) | `VJ UVA-10954 - Add All` |
| Outros judges | `<SIGLA> <id> - <Nome>` | `CSES 1068 - Weird Algorithm` |
| Contest report | `<YYYY-MM-DD> <Plataforma> <Nome do contest>` | `2027-01-09 CF Round (Div. 3)` |
| Mistake | `MJ <YYYY-MM-DD> - <problema curto>` | `MJ 2027-01-12 - CF 455A` |
| Revisão diária | `YYYY-MM-DD` | `2027-01-04` |
| Revisão semanal | `YYYY-Www` | `2027-W01` |
| Revisão mensal | `YYYY-MM Monthly Review` | `2027-01 Monthly Review` |

Caracteres proibidos em nomes de arquivo (Windows/Obsidian): `\ / : * ? " < > | # ^ [ ]`. Se o nome do problema tiver `?` (ex.: *Dijkstra?*), remova o caractere do nome do arquivo e mantenha o nome real na propriedade `problem_name`.

## 3. Propriedade `type` (obrigatória em toda nota)

| `type` | Onde vive | Template |
|---|---|---|
| `dashboard` | `00 - Dashboard/` | — |
| `guide` | `01 - Getting Started/` | — |
| `curriculum-month` | `02 - Curriculum/Qx/` | [[Monthly Module]] |
| `curriculum-quarter` | `02 - Curriculum/Qx/Qx Overview` | — |
| `topic-study` | `05`, `06`, `07`, `08` | [[Topic Study]] |
| `topic-training` | `02 - Curriculum/` ou junto ao mês | [[Topic-Based Training]] |
| `algorithm` | `05 - Algorithms/`, `06 - Data Structures/` | [[Algorithm Documentation]] |
| `challenge` | `03 - Challenges/` | [[Project Challenge]] |
| `problem` | `04 - Problem Database/<Judge>/` | [[Problem Documentation]] |
| `contest` | `09 - Contests/Contest Reports/` | [[Contest Report]] |
| `virtual-contest` | `09 - Contests/Virtual Contests/` ou `Topic-Based Contests/` | [[Virtual Contest]] |
| `open-contest` | `09 - Contests/Upcoming Contests/` | [[Open Contest]] |
| `mistake` | `10 - Mistake Journal/` | [[Mistake Journal Entry]] |
| `resource` | `11 - Learning Materials/` | [[Learning Resource]] |
| `daily-review` / `weekly-review` / `monthly-review` | `14 - Reviews/…` | [[Daily Training]], [[Weekly Review]], [[Monthly Review]] |
| `assessment` | `13 - Assessments/` | [[Quarterly Assessment]], [[Annual Assessment]] |
| `diagnostic` | `13 - Assessments/` | — |

> [!warning] Templates também têm `type`
> As notas em `15 - Templates/` contêm `type: problem`, `type: contest` etc. Por isso **toda query de dashboard exclui a pasta de templates** com `!contains(file.folder, "15 - Templates")`.

## 4. Status de problemas (`status`)

Valores permitidos — **exatamente** estes textos:

| Status | Significado | Conta como "independente"? |
|---|---|---|
| `Not Started` | Selecionado, ainda não lido | — |
| `Attempting` | Em andamento (lido / tentativa ativa) | — |
| `Solved Independently` | AC sem hint, sem editorial, sem ver código alheio | ✅ Sim |
| `Solved with Hint` | AC após qualquer hint (de mim, de amigo, de comentário, de tag do problema que você abriu para "espiar") | ❌ Não |
| `Solved After Editorial` | AC após ler editorial ou solução de outra pessoa | ❌ Não |
| `Needs Re-solving` | Resolvido com ajuda **ou** esquecido; precisa ser refeito do zero sem consulta | ❌ Não |
| `Mastered` | Re-resolvido do zero, sem ajuda, depois de ≥ 3 dias, e explicado por escrito | ✅ Sim, se `hints_used: false` e `editorial_consulted: false` na **primeira** resolução; caso contrário conta como "recuperado" |

> [!important] Regra de honestidade
> Um problema resolvido após o editorial **nunca** vira `Solved Independently`. Ele pode, no máximo, virar `Mastered` após um re-solve limpo — e as estatísticas continuam registrando `editorial_consulted: true`. É isso que permite medir progresso real.

**Fluxo típico:** `Not Started → Attempting → (Solved Independently | Solved with Hint | Solved After Editorial) → Needs Re-solving → Mastered`.

## 5. Dicionário de propriedades de problema

| Propriedade | Tipo | Valores / formato |
|---|---|---|
| `type` | text | `problem` |
| `problem_name` | text | nome oficial exato |
| `platform` | text | onde você **submete**: `Codeforces`, `AtCoder`, `VJudge`, `CSES`, `LeetCode`, `Other` |
| `original_judge` | text | onde o problema **nasceu** (no VJudge, nunca é "VJudge"): `Codeforces`, `AtCoder`, `UVa`, `SPOJ`, `CSES`, … |
| `problem_id` | text | ID oficial (`455A`, `abc085_c`) |
| `contest_name` | text | nome oficial do contest |
| `contest_id` | text | ID oficial (`455`, `abc085`) |
| `contest_year` | number | ano do contest |
| `url` | text | URL **do judge original** |
| `difficulty` | text | rótulo nativo da plataforma, se houver (ex.: posição `A`–`G` no ABC) |
| `rating` | number | rating oficial do Codeforces **ou** dificuldade estimada do AtCoder Problems (ver §8) |
| `rating_source` | text | `Codeforces API`, `AtCoder Problems (estimate)`, `none` |
| `difficulty_level` | text | `L1`, `L2`, `L3`, `L4` |
| `primary_topic` | text | um valor da lista canônica (§7) |
| `secondary_topics` | list | valores da lista canônica |
| `status` | text | §4 |
| `attempts` | number | nº de submissões |
| `time_spent_min` | number | minutos totais |
| `recommended_time_min` | number | time-box sugerido |
| `algorithm_used` | text | |
| `time_complexity` | text | ex.: `O(n log n)` |
| `space_complexity` | text | |
| `hints_used` | checkbox | `true`/`false` |
| `editorial_consulted` | checkbox | `true`/`false` |
| `re_solved` | checkbox | `true`/`false` |
| `virtual_contest` | checkbox | resolvido dentro de um virtual contest |
| `upsolving_required` | checkbox | |
| `mistake_category` | list | §6 |
| `learning_stage` | text | `Stage 1`…`Stage 6` (ver [[Learning Methodology]]) |
| `curriculum_month` | text | `2027-01` … `2027-12` |
| `collection` | text | coleção de origem: `Diagnostic`, `Binary Search Collection`, … |
| `diagnostic_block` | text | só no diagnóstico: `B2`, `B3`, `B4a`, `B4b`, `B5` |
| `date_started` / `date_solved` / `review_date` | date | `YYYY-MM-DD` |
| `verified` | checkbox | `true` só se ID, nome, URL e rating foram conferidos em fonte oficial |
| `verified_on` | date | data da verificação |
| `verification_source` | text | ex.: `Codeforces API problemset.problems` |

## 6. Categorias de erro (`mistake_category`)

Valores permitidos (texto exato):

1. `Conceptual Mistake`
2. `Incorrect Algorithm`
3. `Wrong Complexity`
4. `Implementation Bug`
5. `Boundary Condition`
6. `Integer Overflow`
7. `Incorrect Input Handling`
8. `Mathematical Error`
9. `Time Management`
10. `Misinterpretation of Problem Statement`

## 7. Lista canônica de tópicos (`primary_topic`, `secondary_topics`, `topic`)

Use **exatamente** estes nomes. As notas de conhecimento das Fases 3+ terão estes mesmos títulos.

**Q1:** `C++ STL`, `Implementation`, `Strings`, `Brute Force`, `Complexity Analysis`, `Sorting`, `Binary Search`, `Prefix Sums`, `Difference Arrays`, `Hashing and Frequency Counting`, `Two Pointers`, `Sliding Window`, `Greedy`, `Recursion`, `Backtracking`, `Number Theory`
**Q2:** `Binary Search on Answer`, `Coordinate Compression`, `Sweep Line`, `Dynamic Programming`, `Knapsack`, `LIS`, `LCS`, `Graph Traversal`, `BFS`, `DFS`, `Topological Sort`, `DSU`, `Shortest Paths`
**Q3:** `Minimum Spanning Tree`, `SCC`, `Bridges and Articulation Points`, `Tree Algorithms`, `LCA`, `Binary Lifting`, `Fenwick Tree`, `Segment Tree`, `Sparse Table`, `Trie`, `Euler Tour`, `HLD`, `Bitmask DP`, `Tree DP`, `Digit DP`, `String Hashing`, `KMP`, `Z-Function`, `Suffix Array`
**Q4:** `Modular Arithmetic`, `Combinatorics`, `Probability`, `Matrix Exponentiation`, `Game Theory`, `Computational Geometry`, `Network Flow`, `DP Optimization`, `Convex Hull Trick`, `Offline Queries`, `Mo's Algorithm`, `Divide and Conquer`, `Math`, `Constructive Algorithms`

## 8. Níveis de dificuldade (L1–L4)

| Nível | Propósito | Codeforces (referência flexível) | AtCoder (referência flexível) |
|---|---|---|---|
| `L1` | Introdução | 800–1000 | ABC A–B |
| `L2` | Aplicação | 1100–1300 | ABC C |
| `L3` | Intermediário | 1400–1700 | ABC D–E |
| `L4` | Avançado | 1800+ | ABC F–G, ARC |

> [!caution] Sem equivalências inventadas
> O rating do Codeforces e a dificuldade estimada do AtCoder **não são a mesma escala**. A coluna AtCoder acima usa apenas a **posição do problema no ABC**, que é a progressão oficial. O número de `rating` em problemas AtCoder vem do site comunitário **AtCoder Problems** (kenkoooo) e sempre é marcado com `rating_source: AtCoder Problems (estimate)`. Valores negativos existem nessa escala (problemas muito fáceis).

## 9. Política de verificação

- **Problemas:** `verified: true` somente após conferir ID, nome, URL e rating em fonte oficial (Codeforces API / página do problema; AtCoder página da task; AtCoder Problems para estimativas). Problemas não verificados recebem `verified: false`, `collection: UNVERIFIED` e **ficam fora das sequências oficiais**.
- **Contests:** status permitido em `contest_status`: `UPCOMING`, `OPEN` (inscrições abertas **confirmadas**), `LIVE`, `FINISHED`, `ARCHIVED`, `UNCONFIRMED`. Toda nota de contest futuro tem `verified_on` — status de contest envelhece rápido; reconfira antes de agir.
- **Datas:** nunca inventadas. Horário sempre com fuso explícito (UTC na nota; converta para o seu fuso).
- **Recursos:** separar `verified: true` (link conferido) de "sugestões".

## 10. Outros valores controlados

- `participation_mode`: `Official`, `Virtual`, `Practice`, `Upsolving`
- `platform` (contest): `Codeforces`, `AtCoder`, `VJudge`, `LeetCode`, `Other`
- `topic status` (`status` em `topic-training`/`curriculum-month`): `Not Started`, `In Progress`, `Assessment Pending`, `Mastered`, `Needs Revision`
- `upsolving_status` (contest): `Pending`, `In Progress`, `Done`
- `placement` (diagnóstico): `P0`…`P4` (ver [[Diagnostic Assessment]])
