---
type: guide
tags: [academy/meta, academy/method]
updated: 2026-12-16
---

# Learning Methodology

> **LEARN → UNDERSTAND → IMPLEMENT → PRACTISE → COMPETE → UPSOLVE → REVIEW → MASTER**

Ver também: [[Academy Guide]] · [[Annual Roadmap]] · [[Diagnostic Assessment]] · [[Vault Conventions]]

Esta nota define **como** você treina. O currículo define **o quê**. Se os dois entrarem em conflito, esta nota vence: o calendário serve à competência, nunca o contrário.

---

## 1. Inspiração 42: aprendizagem por problema, não por aula

Na 42 não há aula: há um projeto, uma especificação, uma avaliação rigorosa e a obrigação de descobrir sozinho. Aqui é igual:

| Princípio 42 | Tradução para Competitive Programming |
|---|---|
| Sem professor, com pares | Editoriais, CP-Algorithms e eu (coach) são *recursos*, não muletas. Você pede ajuda em degraus (ver §6). |
| Projeto com especificação | Cada [[Project Challenge]] tem input/output, constraints e critérios de aceite objetivos. |
| Avaliação que pode reprovar | Os assessments mensais podem dar **FAIL**. FAIL não é castigo: significa "revisar antes de avançar". |
| Exame cronometrado | Virtual contests e assessments têm time limit real. |
| Moulinette (correção automática) | O judge online é o seu moulinette: WA é WA, sem negociação. |
| Peer-evaluation | Você explica a solução por escrito (seção *Final Lessons*) como se fosse avaliar outro aluno. |

## 2. Os 15 princípios — e o que cada um significa na prática

| # | Princípio | Comportamento observável |
|---|---|---|
| 1 | Understand before memorizing | Você consegue re-derivar o algoritmo a partir da ideia, não da memória do código. |
| 2 | Solve before reading editorials | Time-box mínimo antes de qualquer ajuda (§5). |
| 3 | Learn algorithms through practical problems | Nenhum tópico é "estudado" sem ≥ 5 problemas reais resolvidos. |
| 4 | Analyse complexity before optimizing | Toda solução começa com o *complexity budget* (§4) **antes** de codar. |
| 5 | Understand why a solution works | Seção *Correctness* preenchida: invariante, argumento de troca (exchange argument), indução… |
| 6 | Learn multiple approaches | Para problemas L2+: registre ao menos uma abordagem alternativa e por que foi descartada. |
| 7 | Participate in real contests | ≥ 1 contest (oficial ou virtual) por semana. |
| 8 | Review failed submissions | Todo WA/TLE/RE com causa entendida entra no [[Mistake Journal Entry\|Mistake Journal]]. |
| 9 | Revisit difficult problems | Re-solve espaçado (§8). |
| 10 | Consistency over quantity | Métrica principal é **dias treinados** e **problemas independentes**, não total de ACs. |
| 11 | Mathematical reasoning | Provas curtas por escrito; um tópico de matemática por trimestre. |
| 12 | Pattern recognition | Toda nota de problema registra os *recognition signals* ("n ≤ 20 → bitmask"). |
| 13 | Prove correctness | Greedy sem prova = greedy suspeito. |
| 14 | Implement independently | Código da biblioteca (`12 - Code Library`) só entra no seu template depois que você o reescreveu de memória. |
| 15 | Long-term intuition | Revisões semanais e mensais comparam *como* você pensa, não só o que resolveu. |

## 3. Os 6 estágios de cada tópico

Todo tópico do currículo passa pelos mesmos 6 estágios. A propriedade `learning_stage` nas notas registra em qual você está.

| Estágio | Nome | O que você faz | Sai do estágio quando… |
|---|---|---|---|
| **Stage 1** | Conceptual Foundation | Estuda a teoria (uma fonte primária), escreve a nota do algoritmo, implementa do zero em C++17. | Implementa sem consulta e explica complexidade + correção. |
| **Stage 2** | Guided Problem Solving | 3–5 problemas **L1–L2** diretamente sobre o tópico. | ≥ 3 resolvidos independentemente. |
| **Stage 3** | Progressive Difficulty | 4–8 problemas **L2–L3**, combinando com tópicos anteriores. | ≥ 50% independentes; edge cases documentados. |
| **Stage 4** | Contest-Based Training | Virtual contest temático (4–6 problemas, tempo real). | Contest completo + post-contest analysis feita. |
| **Stage 5** | Upsolving | Resolve tudo que ficou para trás no Stage 4 e problemas falhos anteriores. | Fila de upsolving do tópico vazia. |
| **Stage 6** | Mastery Assessment | Problemas **inéditos**, cronometrados, sem ajuda + explicação escrita. | Critérios de maestria (§9) atendidos. |

> [!important] Nada avança automaticamente
> Se o mês terminou e o tópico está no Stage 3, o tópico **continua** no mês seguinte (em paralelo, com carga reduzida do novo tópico). Ver *Progression Gates* em [[Annual Roadmap]].

## 4. Protocolo de resolução de um problema (use sempre)

1. **Ler duas vezes.** Na segunda leitura, sublinhe: o que é dado, o que é pedido, constraints, casos especiais (`n = 1`, valores negativos, múltiplos test cases).
2. **Rodar os exemplos à mão.** Se não consegue reproduzir o exemplo, você não entendeu o enunciado — erro clássico de `Misinterpretation of Problem Statement`.
3. **Complexity budget.** Assuma ~10⁸ operações simples por segundo (aproximação conservadora para C++):

   | Constraint em `n` | Complexidade alvo típica | Técnicas que costumam caber |
   |---|---|---|
   | n ≤ 10 | O(n!) | permutações, backtracking |
   | n ≤ 20 | O(2ⁿ · n) | bitmask, meet-in-the-middle (n ≤ 40) |
   | n ≤ 500 | O(n³) | Floyd-Warshall, DP cúbica |
   | n ≤ 5·10³ | O(n²) | DP quadrática, pares |
   | n ≤ 2·10⁵ – 10⁶ | O(n log n) ou O(n) | sorting, binary search, segment tree, two pointers |
   | n ≤ 10¹⁸ | O(log n) ou O(√n) | matemática, binary search on answer, fast exponentiation |

   E sempre: **soma de n entre test cases** — muitos problemas garantem `Σn ≤ 2·10⁵`.
4. **Força bruta primeiro (no papel).** Qual é a solução ingênua? Qual é a complexidade dela? Onde está o desperdício?
5. **Observações.** Escreva 2–3 fatos sobre a estrutura (monotonicidade, paridade, ordenação não muda a resposta, o grafo é uma árvore…). A solução quase sempre mora numa observação.
6. **Algoritmo + prova curta.** Por que funciona? (invariante, exchange argument, indução, contradição).
7. **Overflow check.** Maior valor possível de cada variável. `10⁵ · 10⁹ = 10¹⁴` → `long long`.
8. **Codar.** Template limpo, nomes claros.
9. **Testar antes de submeter.** Exemplos + mínimo (`n=1`) + máximo (pense no tempo) + caso adversarial.
10. **Submeter.** Se falhar: **não** mude coisas ao acaso. Classifique a falha (WA/TLE/RE/MLE) e volte ao passo correspondente.
11. **Documentar** (10 min): preencha a nota do problema. Sem documentação, o problema não conta para maestria.

## 5. Time-boxing: quanto tempo lutar antes de pedir ajuda

| Nível | Tempo mínimo de esforço sério antes do 1º hint | Tempo antes do editorial |
|---|---|---|
| L1 | 15 min | 30 min |
| L2 | 25 min | 50 min |
| L3 | 40 min | 80 min |
| L4 | 60 min | 2 h (pode ser dividido em 2 sessões) |

"Esforço sério" = você está escrevendo observações, testando hipóteses e casos pequenos. Ficar olhando o enunciado não conta. **Se você travou totalmente sem nenhuma ideia, pare antes e peça o Hint 1** — 40 minutos de paralisia não ensinam nada.

## 6. Escada de hints (Hint Ladder)

Quando pedir ajuda ao coach (eu), peça **um degrau por vez**:

| Degrau | O que você recebe | Efeito no status |
|---|---|---|
| **Hint 1** | A observação relevante ("o que acontece se você ordenar?") | `hints_used: true` → no máximo `Solved with Hint` |
| **Hint 2** | A direção algorítmica ("isso é binary search on answer") | idem |
| **Hint 3** | O insight-chave completo | idem |
| **Hint 4** | Pseudocódigo | idem |
| **Full solution** | Solução completa explicada | `editorial_consulted: true` → `Solved After Editorial` |

Ler o editorial oficial = degrau "Full solution". Ver as **tags** do problema antes de resolver = Hint 2 (no Codeforces, as tags ficam no box lateral *Problem tags* da página do problema: não olhe para ele antes de resolver; na lista `/problemset` há uma opção para ocultar tags de problemas não resolvidos).

## 7. Política de editorial

1. Só depois do time-box (§5).
2. Leia **até entender a ideia**, feche o editorial e implemente **sem olhar** o código de referência.
3. Escreva na nota: *qual observação eu não vi e por quê?* Essa frase é o aprendizado.
4. Marque `editorial_consulted: true`, `status: Solved After Editorial`, `upsolving_required: false` (já resolveu) e agende `review_date` (re-solve em 3–7 dias).

## 8. Revisão espaçada (Spaced Re-solving)

Todo problema com status `Solved with Hint`, `Solved After Editorial` ou `Needs Re-solving` entra na fila de re-solve:

| Revisão | Quando | Regra |
|---|---|---|
| R1 | +3 dias | Re-solve do zero, sem olhar sua solução anterior. |
| R2 | +10 dias | Só se R1 precisou de qualquer consulta. |
| R3 | +30 dias | Antes do assessment mensal. |

Passou limpo em uma revisão (sem consulta, dentro do time-box) → `status: Mastered`, `re_solved: true`. O [[Main Dashboard]] lista tudo com `review_date` ≤ hoje.

## 9. Critérios de maestria de um tópico

Um tópico só recebe `status: Mastered` quando **todos** forem verdadeiros:

- [ ] Explica o conceito por escrito (nota do algoritmo completa).
- [ ] Implementa do zero, sem consulta, em ≤ 15 min (estruturas grandes como Segment Tree: ≤ 25 min).
- [ ] Reconhece quando usar (lista de *recognition signals* na nota).
- [ ] ≥ 70% dos problemas L1–L2 da coleção resolvidos **independentemente**.
- [ ] ≥ 2 problemas L3 inéditos resolvidos independentemente.
- [ ] Virtual contest temático concluído com post-contest analysis.
- [ ] Fila de upsolving do tópico vazia.
- [ ] Explica por que as abordagens erradas falharam (mistake entries).

## 10. Como o progresso é medido

| Medimos (✅) | Não recompensamos (❌) |
|---|---|
| Problemas **resolvidos independentemente**, por nível | Total bruto de ACs |
| Taxa de independência por tópico | Problemas fáceis demais para farmar número |
| Dias de treino consistentes | Maratonas esporádicas |
| Desempenho em contests (oficial e virtual) | Rating isolado de um único contest |
| Re-solves limpos | Copiar solução "para ver se passa" |
| Redução de erros repetidos | Ler editoriais sem implementar |
| Capacidade de resolver problemas **inéditos** | Decorar código da biblioteca |

## 11. Anti-padrões a evitar

- **Tutorial hell:** ler 5 fontes sobre o mesmo algoritmo sem resolver nada. *Uma* fonte primária por tópico.
- **Rating chasing:** pular para problemas 1800 sem dominar 1300. O diagnóstico existe para evitar isso.
- **Submit-and-pray:** submeter sem testar edge cases. Cada WA evitável vira mistake entry.
- **Upsolving infinito:** se a fila passa de 15 problemas, pare de pegar problemas novos e limpe a fila.
- **Biblioteca como muleta:** colar um Segment Tree que você não entende. Regra: só usa o que já reescreveu de memória uma vez.
