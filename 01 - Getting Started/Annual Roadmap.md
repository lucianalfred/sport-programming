---
type: guide
tags: [academy/roadmap]
updated: 2026-12-16
---

# Annual Roadmap 2027

> O currículo define a **sequência**; a competência demonstrada define o **ritmo**.

Ver também: [[Academy Guide]] · [[Learning Methodology]] · [[Diagnostic Assessment]] · [[Learning Dashboard]]

As notas detalhadas de cada mês (objetivos, subtópicos, problemas verificados, virtual contests, contests abertos, assessment) estão em `02 - Curriculum/` → comece pelo [[Curriculum Overview]]. Esta nota é o mapa geral.

---

## 1. Visão por trimestre

| Trimestre | Tema | Pergunta que você deve conseguir responder no fim |
|---|---|---|
| **Q1 — Foundations** (jan–mar) | C++, complexidade, padrões fundamentais | "Qual é a complexidade-alvo e qual técnica básica (sorting, binary search, prefix, two pointers, greedy) resolve isto?" |
| **Q2 — Intermediate** (abr–jun) | Greedy avançado, binary search on answer, DP, grafos | "Qual é o estado da DP?" / "Isto é um grafo? Quais são os vértices e arestas?" |
| **Q3 — Advanced** (jul–set) | Grafos avançados, árvores, estruturas de dados, DP avançada, strings | "Qual estrutura de dados torna esta query rápida?" |
| **Q4 — Competitive Mastery** (out–dez) | Matemática, técnicas avançadas, contest intensivo | "Como reduzo este problema desconhecido a algo que conheço?" |

## 2. Os 12 módulos

| Mês | Módulo | Tópicos centrais | Deliverables principais | Faixa típica (P1) |
|---|---|---|---|---|
| **Jan** | Diagnostic & C++ for CP | Workflow, C++17, Fast I/O, STL (vector/pair/tuple/string), debugging, brute force | C++ CP Template · Complexity Reference · [[Initial Diagnostic Report]] · Portfolio inicial · Relatório do 1º contest | L1 |
| **Feb** | Complexity & Fundamental Algorithms | Big-O/Ω/Θ, amortized, sorting, binary search, lower/upper_bound, prefix sums, difference arrays, hashing | Sorting Lab · Binary Search Set · Prefix Sum Collection · Complexity Exercises | L1–L2 |
| **Mar** | Fundamental Patterns | Two pointers, sliding window, greedy, recursion, backtracking, GCD/LCM, primes, sieve | Two Pointers · Sliding Window · Greedy Collection · Number Theory Lab · **Q1 Assessment** | L2 |
| **Apr** | Advanced Greedy & Binary Search | Interval scheduling, sorting-based greedy, BS on answer, monotonic predicates, coordinate compression, sweep line, invariants | Greedy Set · BS on Answer Lab · Greedy Contest Assessment | L2–L3 |
| **May** | DP Fundamentals | Memo/tabulação, estado/transição, grid DP, knapsack, coin change, LIS, LCS, otimização de espaço, reconstrução | DP Notebook · DP Pattern Collection · DP Set · **AtCoder Educational DP Contest** | L2–L3 |
| **Jun** | Graph Fundamentals | Representação, BFS, DFS, componentes, ciclos, bipartição, topological sort, DSU, intro a shortest paths | Graph Library · Traversal Challenges · Graph Virtual Contest · **Q2 Assessment** | L2–L3 |
| **Jul** | Advanced Graphs | Dijkstra, Bellman-Ford, Floyd-Warshall, MST (Kruskal/Prim), SCC (Kosaraju/Tarjan), bridges, articulation points, condensation | Advanced Graph Set · Algorithm Comparison · Advanced Graph Contest | L3 |
| **Aug** | Trees & Data Structures | Diâmetro, binary lifting, LCA, Fenwick, Segment Tree (+ lazy), Sparse Table, ordered set, Trie, Euler tour, intro HLD | DS Reference Library · Segment Tree · Fenwick · Tree Challenges | L3 |
| **Sep** | Advanced DP & Strings | Bitmask DP, Tree DP, Digit DP, intro DP optimization, hashing, KMP, Z-function, intro suffix array | Advanced DP Set · String Library · **Q3 Assessment** | L3–L4 |
| **Oct** | Mathematics | Aritmética modular, exponenciação, inverso modular, combinatória, probabilidade, matrix exponentiation, game theory (Nim, Grundy), geometria | Math Handbook · Math Collection · Math Contest | L3–L4 |
| **Nov** | Advanced Techniques | Max flow / min cut, D&C optimization, intro CHT, offline queries, Mo's algorithm, redução de problemas | Advanced Portfolio · Advanced Challenges · Advanced Virtual Contest | L4 |
| **Dec** | Contest Intensive & Final | Virtuais semanais, oficiais, mixed-topic, re-solving, eliminação de fraquezas | **Competitive Programming 2027 Final Portfolio** + [[Annual Assessment]] | misto |

## 3. Grafo de pré-requisitos

```mermaid
flowchart LR
  CPP[C++ STL] --> CX[Complexity Analysis]
  CX --> SORT[Sorting]
  SORT --> BS[Binary Search]
  CX --> PS[Prefix Sums]
  SORT --> TP[Two Pointers]
  TP --> SW[Sliding Window]
  SORT --> GR[Greedy]
  CPP --> REC[Recursion]
  REC --> BT[Backtracking]
  CX --> NT[Number Theory]
  BS --> BSA[Binary Search on Answer]
  GR --> GRA[Advanced Greedy]
  SORT --> CC[Coordinate Compression]
  REC --> DP[Dynamic Programming]
  PS --> DP
  REC --> GT[BFS / DFS]
  GT --> DSU[DSU]
  GT --> TS[Topological Sort]
  GT --> SP[Shortest Paths]
  DSU --> MST[MST]
  GT --> SCC[SCC / Bridges]
  GT --> TREE[Tree Algorithms]
  TREE --> LCA[LCA / Binary Lifting]
  PS --> FEN[Fenwick Tree]
  FEN --> SEG[Segment Tree]
  CC --> SEG
  DP --> ADP[Bitmask / Tree / Digit DP]
  TREE --> ADP
  NT --> MOD[Modular Arithmetic]
  MOD --> COMB[Combinatorics]
  MOD --> HASH[String Hashing]
  HASH --> STR[KMP / Z-Function]
  COMB --> GAME[Game Theory]
  SP --> FLOW[Network Flow]
  SEG --> OFF[Offline Queries / Mo's]
  ADP --> OPT[DP Optimization]
```

> O Obsidian renderiza Mermaid nativamente (sem plugin).

## 4. Trilhas adaptativas (placement do diagnóstico)

O placement vem da [[Diagnostic Assessment#7. Regras de placement]]. A tabela mostra **quando cada trimestre começa** em cada trilha (estimativa inicial — os gates do §5 mandam):

| Trilha | Q1 | Q2 | Q3 | Q4 | Observação |
|---|---|---|---|---|---|
| **P0** Foundations | jan → meados de abr | meados de abr → jul | ago → out | nov → dez | Q4 reduzido aos tópicos de maior retorno (modular, combinatória). |
| **P1** Standard | jan → mar | abr → jun | jul → set | out → dez | Calendário como escrito. |
| **P2** Standard+ | jan → mar (jan curto) | abr → jun | jul → set | out → dez | Tempo extra vai para tópicos fracos e mais contests. |
| **P3** Accelerated | jan → fev | mar → mai | jun → ago | set → dez | Q4 ganha 1 mês extra para contest intensivo. |
| **P4** Advanced | jan (3 semanas) | fim de jan → abr | mai → jul | ago → dez | Introduz ARC em Q2; AGC opcional em Q4. |

## 5. Progression Gates (competência, não calendário)

Você só avança de trimestre quando o gate é cumprido. Se não, o próximo trimestre começa **em paralelo** com 30% do tempo dedicado à revisão do anterior — nunca se pula o gate.

| Gate | Requisitos |
|---|---|
| **G1** (fim Q1) | Q1 Assessment ≥ 70 / 100 · ≥ 60% dos problemas L1–L2 independentes · template C++ escrito de memória · virtual Div. 3/Div. 4 com ≥ 3 problemas. |
| **G2** (fim Q2) | Q2 Assessment ≥ 70 · AtCoder Educational DP Contest: ≥ 12 problemas (de A–Z) resolvidos, ≥ 8 independentes · BFS/DFS/DSU/topological sort implementados de memória. |
| **G3** (fim Q3) | Q3 Assessment ≥ 70 · Segment Tree (com lazy) e Fenwick de memória em ≤ 25 min · ≥ 3 problemas L3 de árvore/estruturas independentes. |
| **G4** (dez) | [[Annual Assessment]] — compara com o [[Initial Diagnostic Report]]. |

O assessment mensal usa os pesos de [[Learning Methodology]] e do template [[Quarterly Assessment]]:
Algorithmic Understanding 25% · Independent Problem Solving 25% · Implementation Quality 15% · Complexity Analysis 15% · Contest Performance 10% · Technical Explanation 10%.

## 6. Ritmo semanal (≈ 90 min por dia útil)

| Dia | Atividade | Template |
|---|---|---|
| Seg–Sex | 15' revisão (fila de re-solve) · 50' problemas · 15' complexidade/otimização · 10' documentação | [[Daily Training]] |
| Sábado | Contest oficial **ou** virtual → upsolving → sessão intensiva | [[Contest Report]] / [[Virtual Contest]] |
| Domingo | Revisão semanal, mistake analysis, **descanso** | [[Weekly Review]] |

**Regra de adaptação:** em semana de prova/entrega (faculdade, trabalho), o mínimo é **3 dias × 30 min** só de re-solve + revisão. Consistência > volume.

## 7. Plano de construção do Vault (fases)

| Fase | Conteúdo | Status |
|---|---|---|
| 1 | Estrutura, dashboards base, guia, roadmap, diagnóstico, templates | ✅ 2026-12-16 |
| 2 | 12 módulos mensais completos + overviews Q1–Q4 + contests abertos (dez/2026–jan/2027) | ✅ 2026-12-16 |
| 3 | Base de conhecimento (algoritmos, DS, C++, matemática) | ⏳ |
| 4 | 24 challenges + database de problemas + coleções por tópico | ⏳ |
| 5 | Sistema de contests (calendário, descoberta, histórico, upsolving) | ⏳ |
| 6 | Integração tópico → problemas verificados → virtual contests | ⏳ |
| 7 | Dashboards e automação completas | ⏳ |
| 8 | Quality Assurance (links, YAML, verificação de IDs/URLs) | ⏳ |
