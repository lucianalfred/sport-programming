---
type: guide
tags: [academy/meta]
updated: 2026-12-16
---

# Academy Guide — Competitive Programming Academy 2027

> Um ano de treino estruturado, de janeiro a dezembro de 2027, em C++17, com **Codeforces**, **AtCoder** e **VJudge** como ambientes de treino e **LeetCode** como complemento.

**Comece por aqui → depois vá para a [[Diagnostic Assessment]].**

---

## 1. Ordem de leitura (primeiro dia)

1. **Esta nota**: como o Vault funciona.
2. [[Learning Methodology]]: como treinar (protocolo de resolução, time-box, hints, revisão espaçada, maestria).
3. [[Vault Conventions]]: propriedades, status e nomes de tópicos (consulte sempre que criar notas).
4. [[Annual Roadmap]]: o que vem em cada mês e como o ritmo se adapta.
5. [[Diagnostic Assessment]]: **faça antes de qualquer outra coisa**.
6. [[Main Dashboard]]: sua tela inicial a partir de então.

## 2. Mapa do Vault

| Pasta | Conteúdo | Quando você mexe |
|---|---|---|
| `00 - Dashboard/` | [[Main Dashboard]], [[Learning Dashboard]], [[Contest Dashboard]], [[Problem Solving Dashboard]], [[Weakness Dashboard]], [[Problem Database.base]] | Todo dia (leitura) |
| `01 - Getting Started/` | Guia, metodologia, convenções, roadmap, diagnóstico | Início do ano / quando tiver dúvida |
| `02 - Curriculum/` | Um módulo por mês, agrupado por trimestre | Início de cada mês |
| `03 - Challenges/` | 24 projetos-desafio com especificação e critérios de aceite | Conforme o mês |
| `04 - Problem Database/` | **Uma nota por problema** tentado, por judge **de submissão** | Todo problema que você abrir |
| `05`–`08` | Base de conhecimento: algoritmos, estruturas de dados, C++, matemática | Ao estudar um tópico (Stage 1) |
| `09 - Contests/` | Calendário, contests futuros, relatórios, virtuais, temáticos, upsolving | Todo contest |
| `10 - Mistake Journal/` | Uma nota por erro relevante | Após cada WA/TLE entendido |
| `11 - Learning Materials/` | Recursos com "como usar" | Ao começar tópico |
| `12 - Code Library/` | Implementações reutilizáveis **testadas** | Após dominar um algoritmo |
| `13 - Assessments/` | Diagnóstico, assessments mensais/trimestrais, avaliação anual | Fim de mês/trimestre |
| `14 - Reviews/` | Diária, semanal, mensal, trimestral | Diariamente/semanalmente |
| `15 - Templates/` | Todos os templates | Ao criar notas |
| `16 - Archive/` | Notas antigas/obsoletas (nunca apague histórico: arquive) | Raramente |

## 3. Configuração do Obsidian

**Abra esta pasta (`Competitive Programming Academy 2027`) como vault** — as queries assumem isso.

### Obrigatório (core, sem plugins da comunidade)
1. *Settings → Core plugins → **Templates*** → ativar. A pasta já está configurada (`15 - Templates`).
2. *Settings → Core plugins → **Daily notes*** → ativar. Já configurado para criar em `14 - Reviews/Daily` com o template [[Daily Training]].
3. *Settings → Core plugins → **Bases*** → ativar (Obsidian ≥ 1.9). Habilita [[Problem Database.base]], que funciona **sem plugins da comunidade**.
4. *Settings → Core plugins → **Properties view*** (recomendado).

### Opcional (community plugin)
- **Dataview** — necessário apenas para os blocos ` ```dataview ` dos dashboards. Sem ele, os blocos aparecem como código e você usa a base `.base` + as listas de links. Cada dashboard indica claramente o que depende de Dataview.

> Nenhum outro plugin é necessário. Templater **não** é usado: os templates usam só as variáveis do core (`{{title}}`, `{{date}}`).

## 4. O fluxo de uma semana típica

```mermaid
flowchart LR
  A[Daily Training] --> B[Problema: nota em 04]
  B -->|AC independente| C[Documentar + complexidade]
  B -->|falhou / ajuda| D[Mistake Journal]
  D --> E[review_date +3 dias]
  C --> F[Weekly Review]
  E --> F
  G[Contest sábado] --> H[Contest Report]
  H --> I[Upsolving]
  I --> D
  F --> J[Monthly Review / Assessment]
```

### Como registrar um problema (2 minutos)
1. Crie a nota em `04 - Problem Database/<Judge>/` com o nome padrão (`CF 455A - Boredom`).
2. *Insert template* → [[Problem Documentation]].
3. Preencha **frontmatter primeiro** (platform, url, rating, nível, tópico, `verified`). Só use IDs/URLs que você copiou do judge.
4. Atualize `status` honestamente ao terminar (ver [[Vault Conventions#4. Status de problemas (`status`)]]).

## 5. Modo coach — como trabalhar comigo

Este Vault foi construído para ser usado junto comigo como coach. Formatos úteis de pedido:

| Você quer | Peça assim |
|---|---|
| Começar um tópico | "Vamos começar **Two Pointers**." → recebe objetivos, pré-requisitos, recurso primário, sequência de problemas justificada e o 1º exercício. |
| Um hint | "**Hint 1** para CF 279B." (um degrau por vez — ver [[Learning Methodology#6. Escada de hints (Hint Ladder)]]) |
| Revisão de código | Cole o código + link do problema + veredicto. Eu verifico correção, complexidade, overflow, edge cases e qualidade. |
| Avaliar raciocínio | Descreva sua ideia *antes* de codar: eu digo se há furo, sem entregar a solução. |
| Post-contest | Envie o [[Contest Report]] preenchido; eu ajudo a classificar falhas e montar o upsolving. |
| Ajustar o plano | Envie o [[Weekly Review]] ou o [[Monthly Review]]. |

**Eu não entrego soluções completas** enquanto você estiver tentando, a menos que você peça explicitamente — e, se pedir, o status vira `Solved After Editorial`.

## 6. Regras invioláveis

1. Nenhum ID, rating, data ou URL inventado. Na dúvida: `verified: false` / `UNCONFIRMED`.
2. Contest futuro ≠ contest arquivado. Status sempre com data de verificação.
3. Solução pós-editorial **nunca** conta como independente.
4. Todo contest tem post-contest analysis; sem ela, o contest não está "completo".
5. Todo problema falho é elegível para re-solve (`review_date`).
6. Nada avança sem demonstrar maestria (ver *Progression Gates* em [[Annual Roadmap]]).

## 7. Plataformas

| Plataforma | Papel | Link |
|---|---|---|
| Codeforces | Fonte principal: rounds Div. 4/3/2, Educational, problemset por rating, virtual participation | https://codeforces.com/ |
| AtCoder | Raciocínio matemático e precisão: ABC (base), ARC/AGC (progressivo), Educational DP Contest | https://atcoder.jp/ |
| VJudge | Virtual contests customizados combinando judges; **sempre registre o judge original** | https://vjudge.net/ |
| LeetCode | Complemento para padrões e implementação | https://leetcode.com/ |
| cppreference | Referência oficial de C++ | https://en.cppreference.com/ |
