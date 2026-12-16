---
type: diagnostic
status: Not Started
window_start:
window_end:
placement:
tags: [academy/diagnostic]
updated: 2026-12-16
---

# Diagnostic Assessment

> [!abstract] Objetivo
> Descobrir **onde você realmente está**, e não onde o calendário supõe que esteja. O resultado (placement `P0`–`P4` + lista de tópicos fracos) ajusta a dificuldade dos problemas, a velocidade do Q1, a escolha de contests e a carga de revisão do ano inteiro.
> Resultado consolidado em → [[Initial Diagnostic Report]]

Ver também: [[Learning Methodology]] · [[Annual Roadmap]] · [[Vault Conventions]]

---

## 0. Regras do diagnóstico

1. **Sem ajuda nenhuma**: sem editorial, sem hints, sem IA, sem buscar o problema na internet. Documentação de linguagem (cppreference) é permitida.
2. **Cronometrado de verdade.** Cada bloco tem tempo total; ao acabar o tempo, pare. O que não saiu vai para upsolving **depois** de o diagnóstico terminar.
3. **Só conta `Solved Independently` dentro do tempo do bloco.** AC depois do tempo é registrado, mas não pontua.
4. **Não abra as notas dos problemas antes** — as propriedades mostram o tópico (spoiler). Abra pelos links externos abaixo.
5. **Já resolveu o problema antes?** Registre `status: Solved Independently`, mas marque-o como *visto* na tabela do relatório e **não pontue** — use o substituto indicado no bloco (Seção 8).
6. **Linguagem:** C++17. Use o seu template atual (mesmo que ainda seja simples) — o template oficial é deliverable de janeiro.
7. Registre **tempo por problema**, nº de submissões e veredictos (WA/TLE/RE). Esses dados alimentam o [[Weakness Dashboard]].

## 1. Cronograma sugerido (≈ 10 dias)

Pode ser feito como **pré-temporada** (final de dezembro de 2026) ou na **primeira semana e meia de janeiro de 2027**.

| Dia | Bloco | Duração | Conteúdo |
|---|---|---|---|
| 1 | B0 + B1 | 60 min | Perfil + questionário teórico |
| 2 | B2 | 60 min | Implementação (L1) |
| 3 | B3 | 120 min | Algoritmos fundamentais (L1–L2) |
| 4 | B4a | 90 min | Intermediário I (L3) |
| 5 | B4b | 90 min | Intermediário II (L3) |
| 6 | B6-CF | 135 min | Virtual contest Codeforces |
| 7 | B6-AC | 100 min | Virtual contest AtCoder ABC |
| 8 | B5 *(opcional)* | 120 min | Avançado (L4) — só se B4 ≥ 4/7 |
| 9–10 | Upsolving + relatório | 2 × 90 min | Upsolve dos falhos + preencher [[Initial Diagnostic Report]] |

---

## 2. B0 — Perfil (10 min)

Responda no [[Initial Diagnostic Report]] (seção *Perfil*):

- Há quanto tempo programa em C++? Usa STL com conforto (vector, map, set, sort, lower_bound)?
- Contas e ratings atuais: Codeforces, AtCoder, VJudge, LeetCode (handle + rating, se houver).
- Quantos problemas resolveu em cada plataforma (aproximado)?
- Já participou de contest **oficial**? Quantos?
- Tópicos que você acha que domina / que sabe que não domina.
- Disponibilidade real: minutos por dia útil, sábados e domingos.

## 3. B1 — Questionário teórico (40 min, sem consulta)

Responda por escrito no relatório. Corrija depois com o gabarito (fechado). 1 ponto por questão; meio ponto se o raciocínio estiver certo mas incompleto.

1. Qual é a complexidade de `std::sort` em um `vector` de `n` elementos? E de inserir `n` elementos em um `std::set`?
2. `n ≤ 2·10⁵`. Uma solução O(n²) passa em 1 segundo? Justifique numericamente.
3. `int a = 100000, b = 100000; long long c = a * b;` — `c` vale 10¹⁰? Explique.
4. Qual a diferença entre `lower_bound` e `upper_bound` num vetor ordenado? O que retornam se nenhum elemento satisfaz?
5. Por que `cin.tie(nullptr); ios::sync_with_stdio(false);` acelera a leitura? Que cuidado isso exige ao misturar `scanf`/`printf`?
6. Dê a complexidade do Sieve of Eratosthenes até `N`, e o porquê de ser menor que O(N·√N).
7. Explique, em 3 frases, o que é *prefix sum* e como responder "soma de `a[l..r]`" em O(1).
8. Diferença entre BFS e DFS quanto a: estrutura de dados usada, e qual encontra o menor caminho em grafo **não ponderado**.
9. O que define um problema de Dynamic Programming? Cite as duas propriedades necessárias.
10. Você tem uma função `ok(x)` monotônica (falsa… falsa, verdadeira… verdadeira) em `x ∈ [0, 10¹⁸]`. Quantas chamadas de `ok` a binary search faz, no pior caso?

> [!success]- Gabarito (abra só depois de responder)
> 1. `sort`: O(n log n). `set`: O(log n) por inserção → O(n log n) total.
> 2. Não: (2·10⁵)² = 4·10¹⁰ operações, ~400× acima de ~10⁸/s.
> 3. Não (em geral): `a * b` é calculado em `int` e estoura (overflow = undefined behavior) **antes** da conversão. Correto: `1LL * a * b`.
> 4. `lower_bound`: primeiro elemento `≥ x`; `upper_bound`: primeiro `> x`. Sem candidato: retornam `end()`.
> 5. Desliga a sincronização com o stdio do C e desacopla `cin` de `cout` (evita flush a cada leitura). Depois disso, **não misture** `cin/cout` com `scanf/printf`.
> 6. O(N log log N): cada composto é riscado por seus fatores primos; a soma `N/p` sobre primos `p ≤ N` é N·log log N.
> 7. `pre[i] = a[0] + … + a[i-1]`, `pre[0] = 0`. Soma de `a[l..r]` = `pre[r+1] − pre[l]`. Pré-processamento O(n), query O(1).
> 8. BFS usa fila; DFS usa pilha/recursão. BFS encontra menor caminho (em nº de arestas) em grafo não ponderado.
> 9. *Optimal substructure* (solução ótima composta de subproblemas ótimos) e *overlapping subproblems* (subproblemas se repetem).
> 10. ⌈log₂(10¹⁸ + 1)⌉ ≈ 60 chamadas.

---

## 4. Blocos de problemas

> [!tip] Como usar as tabelas
> Clique no **link externo** para abrir o problema. Ao terminar o bloco, abra a nota do problema (coluna *Nota*) e documente. Ratings Codeforces vêm da **Codeforces API**; números AtCoder são **estimativas do AtCoder Problems** (escala diferente — ver [[Vault Conventions#8. Níveis de dificuldade (L1–L4)]]). Todos verificados em 2026-12-16.

### B2 — Implementação (L1) · 60 min · 6 problemas

| # | Problema | Judge | Rating / est. | Time-box | Nota |
|---|---|---|---|---|---|
| 1 | [Watermelon](https://codeforces.com/problemset/problem/4/A) | CF 4A | 800 | 15 | [[CF 4A - Watermelon]] |
| 2 | [Next Round](https://codeforces.com/problemset/problem/158/A) | CF 158A | 800 | 15 | [[CF 158A - Next Round]] |
| 3 | [Stones on the Table](https://codeforces.com/problemset/problem/266/A) | CF 266A | 800 | 10 | [[CF 266A - Stones on the Table]] |
| 4 | [Theatre Square](https://codeforces.com/problemset/problem/1/A) | CF 1A | 1000 | 15 | [[CF 1A - Theatre Square]] |
| 5 | [Product](https://atcoder.jp/contests/abc086/tasks/abc086_a) | AC abc086_a | est. < 0 | 10 | [[AC abc086_a - Product]] |
| 6 | [Shift only](https://atcoder.jp/contests/abc081/tasks/abc081_b) | AC abc081_b | est. < 0 | 15 | [[AC abc081_b - Shift only]] |

### B3 — Algoritmos fundamentais (L1–L2) · 120 min · 7 problemas

Ordem sugerida = ordem da tabela, mas você pode pular. Se um problema passar do time-box sem progresso, **avance**.

| # | Problema | Judge | Rating / est. | Time-box | Nota |
|---|---|---|---|---|---|
| 1 | [Twins](https://codeforces.com/problemset/problem/160/A) | CF 160A | 900 | 20 | [[CF 160A - Twins]] |
| 2 | [Interesting drink](https://codeforces.com/problemset/problem/706/B) | CF 706B | 1100 | 25 | [[CF 706B - Interesting drink]] |
| 3 | [Ilya and Queries](https://codeforces.com/problemset/problem/313/B) | CF 313B | 1100 | 25 | [[CF 313B - Ilya and Queries]] |
| 4 | [K-th Not Divisible by n](https://codeforces.com/problemset/problem/1352/C) | CF 1352C | 1200 | 25 | [[CF 1352C - K-th Not Divisible by n]] |
| 5 | [T-primes](https://codeforces.com/problemset/problem/230/B) | CF 230B | 1300 | 30 | [[CF 230B - T-primes]] |
| 6 | [Otoshidama](https://atcoder.jp/contests/abc085/tasks/abc085_c) | AC abc085_c | est. 584 | 25 | [[AC abc085_c - Otoshidama]] |
| 7 | [Daydream](https://atcoder.jp/contests/abc049/tasks/arc065_a) | AC arc065_a (ABC049 C) | est. 930 | 30 | [[AC arc065_a - Daydream]] |

### B4a — Intermediário I (L3) · 90 min · 4 problemas

| # | Problema | Judge | Rating / est. | Time-box | Nota |
|---|---|---|---|---|---|
| 1 | [Books](https://codeforces.com/problemset/problem/279/B) | CF 279B | 1400 | 35 | [[CF 279B - Books]] |
| 2 | [Maximum Median](https://codeforces.com/problemset/problem/1201/C) | CF 1201C | 1400 | 40 | [[CF 1201C - Maximum Median]] |
| 3 | [Two Buttons](https://codeforces.com/problemset/problem/520/B) | CF 520B | 1400 | 35 | [[CF 520B - Two Buttons]] |
| 4 | [Ki](https://atcoder.jp/contests/abc138/tasks/abc138_d) | AC abc138_d | est. 920 | 40 | [[AC abc138_d - Ki]] |

### B4b — Intermediário II (L3) · 90 min · 3 problemas

| # | Problema | Judge | Rating / est. | Time-box | Nota |
|---|---|---|---|---|---|
| 1 | [Boredom](https://codeforces.com/problemset/problem/455/A) | CF 455A | 1500 | 40 | [[CF 455A - Boredom]] |
| 2 | [Cyclic Components](https://codeforces.com/problemset/problem/977/E) | CF 977E | 1500 | 40 | [[CF 977E - Cyclic Components]] |
| 3 | [Number of Ways](https://codeforces.com/problemset/problem/466/C) | CF 466C | 1700 | 45 | [[CF 466C - Number of Ways]] |

### B5 — Avançado (L4) · 120 min · 3 problemas · *opcional*

Faça **somente se** B4a + B4b ≥ 4/7. Caso contrário, pule — não é derrota, é calibragem.

| # | Problema | Judge | Rating | Time-box | Nota |
|---|---|---|---|---|---|
| 1 | [Multiplication Table](https://codeforces.com/problemset/problem/448/D) | CF 448D | 1800 | 50 | [[CF 448D - Multiplication Table]] |
| 2 | [Dijkstra?](https://codeforces.com/problemset/problem/20/C) | CF 20C | 1900 | 50 | [[CF 20C - Dijkstra]] |
| 3 | [Maximum White Subtree](https://codeforces.com/problemset/problem/1324/F) | CF 1324F | 1800 | 60 | [[CF 1324F - Maximum White Subtree]] |

> [!note]- Mapeamento bloco → tópicos (spoiler — abrir só depois de terminar todos os blocos)
> | Problema | Tópico principal |
> |---|---|
> | CF 4A, CF 158A, AC abc086_a, AC abc081_b | Implementation |
> | CF 266A | Strings |
> | CF 1A, CF 1352C | Math |
> | CF 160A | Sorting |
> | CF 706B | Binary Search |
> | CF 313B, CF 466C | Prefix Sums |
> | CF 230B | Number Theory |
> | AC abc085_c | Brute Force |
> | AC arc065_a | Strings (greedy) |
> | CF 279B | Two Pointers |
> | CF 1201C, CF 448D | Binary Search on Answer |
> | CF 520B | BFS |
> | AC abc138_d | Tree Algorithms |
> | CF 455A | Dynamic Programming |
> | CF 977E | DFS |
> | CF 20C | Shortest Paths |
> | CF 1324F | Tree DP |

---

## 5. B6 — Simulação de contest (contests reais, modo virtual)

### B6-CF — Codeforces virtual (escolha **um**, conforme B3)

| Condição | Contest | Data original | Duração | Link |
|---|---|---|---|---|
| B3 ≥ 4/7 | **Codeforces Round 1140 (Div. 3)** — contest 2295, problemas A–G | 2026-12-11 | 135 min | https://codeforces.com/contest/2295 |
| B3 ≤ 3/7 | **Codeforces Round 1134 (Div. 4)** — contest 2290, problemas A–H | 2026-11-12 | 135 min | https://codeforces.com/contest/2290 |

Status: **FINISHED** (verificado na Codeforces API em 2026-12-16), disponível para *virtual participation*. Se você participou oficialmente de um deles, escolha outro Div. 3/Div. 4 **que não viu**, em https://codeforces.com/contests.

Como iniciar: página do contest → *Virtual participation* → escolha horário → resolva como se fosse ao vivo (sem pausar). Ao fim, registre usando [[Virtual Contest]] em `09 - Contests/Virtual Contests/`.

### B6-AC — AtCoder ABC virtual

- Escolha um ABC **entre ABC 480 e ABC 488** (todos existem no arquivo, verificado em 2026-12-16) que você **não viu**: https://atcoder.jp/contests/archive?ratedType=1
- Duração: **100 min**, problemas A–G.
- AtCoder não tem botão de virtual oficial como o Codeforces: simule com cronômetro, ou use a função *Virtual Contest* do AtCoder Problems (https://kenkoooo.com/atcoder/#/contest/recent). Registre com [[Virtual Contest]].

### Opcional — rating inicial oficial (pré-temporada)

Contests **UPCOMING** segundo a Codeforces API (consultada em **2026-12-16**; reconfira em https://codeforces.com/contests antes de se inscrever — inscrição e elegibilidade não foram verificadas):

| Contest | Início (UTC) | Duração |
|---|---|---|
| Codeforces Round 1142 (Div. 3) | 2026-12-22 14:35 | 180 min |
| Codeforces Round (Div. 3) — contest 2305 | 2026-12-24 14:35 | 150 min |

Participar de um contest **oficial** rated estabelece seu rating inicial no Codeforces — dado que o relatório final de dezembro de 2027 usará como ponto de partida.

---

## 6. Pontuação

| Bloco | Máx. | Conta |
|---|---|---|
| B1 Teoria | 10 | pontos do gabarito |
| B2 | 6 | problemas `Solved Independently` no tempo |
| B3 | 7 | idem |
| B4 (a+b) | 7 | idem |
| B5 | 3 | idem (0 se não fez) |
| B6-CF | nº de problemas resolvidos no virtual | + posição relativa (rank virtual) |
| B6-AC | nº de problemas resolvidos no virtual | |

## 7. Regras de placement

Aplique de cima para baixo; o **primeiro** que bater define seu placement.

| Placement | Condição | O que muda no ano |
|---|---|---|
| **P4 — Advanced** | B4 ≥ 5/7 **e** B5 ≥ 2/3 **e** B6-CF (Div. 3) ≥ 5 | Q1 vira 3 semanas de *mastery checks* (Stage 6 direto). Q2 começa no fim de janeiro. Faixa de problemas **L3–L4**. ARC introduzido a partir de Q2. |
| **P3 — Accelerated** | B4 ≥ 3/7 **e** B3 ≥ 5/7 | Janeiro + fevereiro comprimidos em janeiro. Tópicos em que o diagnóstico mostrou domínio vão direto ao Stage 4–6. Faixa **L2–L3**. Calendário ganha ~1 mês de folga para Q3–Q4. |
| **P2 — Standard+** | B3 ≥ 3/7 | Janeiro em 2 semanas (só deliverables de C++). Coleções do Q1 começam em **L2**. Tempo extra vai para os tópicos fracos. |
| **P1 — Standard** | B2 ≥ 4/6 **e** B1 ≥ 5 | Calendário como escrito em [[Annual Roadmap]]. Faixa **L1 → L2**. |
| **P0 — Foundations** | qualquer outro caso | Janeiro completo + 2 semanas extras de C++/implementação. Volume L1 maior (≥ 30 problemas L1 antes de fevereiro). |

**Ajustes por tópico (sempre, em qualquer placement):**

- Todo problema **não** resolvido → o tópico principal entra em *Topics Requiring Revision* no relatório e recebe `upsolving_required: true`.
- Problema resolvido, mas com ≥ 3 WA → registrar mistake entry; o tópico recebe revisão extra no mês correspondente.
- Teoria (B1) < 6 → reforçar [[Learning Methodology#4. Protocolo de resolução de um problema (use sempre)|complexity budget]] e STL em janeiro, independentemente do placement.

## 8. Substitutos (se você já viu algum problema)

Use apenas se já resolveu o original antes. Todos verificados (Codeforces API, 2026-12-16):

| Original | Substituto | Rating |
|---|---|---|
| CF 158A / CF 4A | [Way Too Long Words — CF 71A](https://codeforces.com/problemset/problem/71/A) | 800 |
| CF 266A | [Helpful Maths — CF 339A](https://codeforces.com/problemset/problem/339/A) | 800 |
| CF 160A | [Kefa and First Steps — CF 580A](https://codeforces.com/problemset/problem/580/A) | 900 |
| CF 313B | [Karen and Coffee — CF 816B](https://codeforces.com/problemset/problem/816/B) | 1400 |
| CF 1352C | [XXXXX — CF 1364A](https://codeforces.com/problemset/problem/1364/A) | 1200 |
| CF 279B | [Pair of Topics — CF 1324D](https://codeforces.com/problemset/problem/1324/D) | 1400 |
| CF 455A | [k-Tree — CF 431C](https://codeforces.com/problemset/problem/431/C) | 1600 |
| CF 466C | [Flowers — CF 474D](https://codeforces.com/problemset/problem/474/D) | 1700 |
| CF 448D | [Table Decorations — CF 478C](https://codeforces.com/problemset/problem/478/C) | 1800 |

> Substitutos não têm nota pré-criada: crie com o template [[Problem Documentation]] (`collection: Diagnostic`, `diagnostic_block` igual ao do original).

## 9. Depois do diagnóstico

1. Upsolve **todos** os problemas não resolvidos (seguindo a [[Learning Methodology#6. Escada de hints (Hint Ladder)|Hint Ladder]]). Eles não mudam a pontuação.
2. Preencha o [[Initial Diagnostic Report]].
3. Atualize o placement em `placement:` desta nota e no [[Main Dashboard]].
4. Me envie o relatório: eu ajusto a faixa de dificuldade e a seleção de problemas de fevereiro em diante (Fases 2 e 6).
