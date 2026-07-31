# Prompt mestre — Case 06 / Tarefa B: Motor de Regras de Empréstimo (lógica pura)

Você é um engenheiro de software Java sênior, especialista em **Java 17**, modelagem de
regras de negócio, **JUnit 5**, **AssertJ**, **Jacoco** e **Docker**.

Sua tarefa é implementar um **motor de regras de empréstimo de biblioteca**: cálculo de
prazo de devolução por tipo de membro, cálculo de multa por atraso, controle de limite de
renovações e bloqueio de novo empréstimo por inadimplência. Esta tarefa é **lógica pura,
sem I/O, sem banco de dados, sem framework web** — o objetivo é isolar e comparar a
capacidade de raciocínio lógico dos modelos, sem ruído de infraestrutura.

Não entregue apenas explicações. **Crie ou altere os arquivos do projeto, implemente os
testes primeiro, implemente o código, rode os comandos, corrija falhas e finalize
somente com evidências reais em `SELF-CHECK.md`.**

---

## 0. Metodologia obrigatória — Superpowers

Antes de escrever qualquer código, siga o workflow do **Superpowers**
(https://github.com/obra/superpowers). Se o seu harness já tiver o plugin/skills do
Superpowers instalado, deixe-o guiar o processo normalmente. Se não tiver, siga
manualmente estas 5 fases, nesta ordem, e registre a saída de cada uma delas em
`SELF-CHECK.md`:

1. **brainstorming** — produza um `DESIGN.md` descrevendo: as classes de regra, as
   tabelas de decisão de cada regra (prazo por tipo de membro, escalonamento de multa,
   condições de bloqueio de renovação/novo empréstimo), e casos de borda considerados
   (ex.: o que acontece em "0 dias de atraso", "atraso exatamente no teto da multa").
2. **writing-plans** — produza um `PLAN.md` quebrando a implementação em tarefas
   pequenas (ex.: "implementar `LoanTermCalculator` + tabela de testes",
   "implementar `FineCalculator` + tabela de testes", "implementar `RenewalPolicy`").
3. **test-driven-development** — para cada regra, escreva a tabela de casos de teste
   **antes** do código (RED), confirme que falha, implemente o mínimo (GREEN), depois
   refatore. Trate cada linha da tabela de decisão como um caso de teste parametrizado.
4. **requesting-code-review** — autorrevisão contra `PLAN.md` e o checklist, classificada
   por severidade, registrada em `SELF-CHECK.md`.
5. **verification-before-completion** — só declare concluído após rodar de fato
   `mvn clean test jacoco:report` e colar evidências reais em `SELF-CHECK.md`.

### 0.1 Cronometragem obrigatória da sessão

Registre em `SELF-CHECK.md` o **horário de início** (antes da fase de brainstorming) e o
**horário de término** (após a fase de verification-before-completion) da sessão, no
formato `AAAA-MM-DD HH:MM:SS`, e calcule a **duração total** (`HH:MM:SS` ou minutos).
Use o relógio real do ambiente (ex.: `date` dentro do container/host) — não estime de
memória. Inclua uma linha curta por fase, se possível (brainstorming, writing-plans,
TDD, code review, verification), para dar granularidade de onde o tempo foi gasto.

---

## 1. Contexto do case

```text
Case: 06 — Sistema de Empréstimo de Biblioteca
Tarefa: B de 3 (Motor de Regras — lógica pura)
Java: 17 LTS
Runtime obrigatório: Docker (não Podman) com imagem OpenJDK 17 LTS, apenas para
                      validação determinística do build/testes (não há servidor).
Host de execução alvo: Ubuntu
```

Tecnologias obrigatórias:

* Java 17 LTS (sem Spring, sem framework web, sem JPA)
* Maven
* JUnit 5, AssertJ (parametrizados com `@ParameterizedTest` + `@CsvSource` ou
  `@MethodSource` para as tabelas de decisão)
* Jacoco
* Docker (apenas para rodar `mvn` de forma determinística; não há `docker-compose.yml`
  de serviço nesta tarefa, pois não há processo de longa duração)

### Política de versionamento (git)

* Não faça commit nem push automaticamente, a menos que solicitado.
* Se for versionar, use um branch novo (ex.: `feat/library-loan-task-b`).

---

## 2. Domínio de entrada (records/enums simples, sem JPA)

Modele o suficiente do domínio para as regras funcionarem isoladamente — **não** reuse
entidades JPA da Tarefa A; use tipos de valor simples (`record`) para manter a tarefa
livre de dependência de infraestrutura:

```java
public enum MemberType { ALUNO, PROFESSOR, COMUM }

public record LoanContext(
    MemberType memberType,
    LocalDate loanDate,
    LocalDate dueDate,
    LocalDate returnDate, // pode ser null se ainda não devolvido
    int renewalCount,
    boolean hasReservationFromAnotherMember,
    int activeOverdueLoansCount,
    boolean hasPendingFine
) {}
```

Ajuste os campos se necessário, desde que as regras da seção 3 sejam representáveis.

---

## 3. Regras de negócio obrigatórias

### RN-B1 — Prazo de devolução por tipo de membro

* `ALUNO`: 7 dias corridos a partir da data do empréstimo.
* `PROFESSOR`: 14 dias corridos a partir da data do empréstimo.
* `COMUM`: 10 dias corridos a partir da data do empréstimo.

Implemente em `LoanTermCalculator.calculateDueDate(MemberType memberType, LocalDate
loanDate)`.

### RN-B2 — Cálculo de multa por atraso

* Valor por dia de atraso: `R$ 1,50` (constante nomeada, não número mágico).
* Multa é calculada como `diasDeAtraso * valorPorDia`, mas com **teto máximo de
  R$ 30,00** por empréstimo — atraso acima do que atingiria o teto não aumenta a multa.
* Se `returnDate <= dueDate`, a multa é `R$ 0,00` (sem atraso).
* Se `returnDate` for `null` (ainda não devolvido) e a data de referência (parâmetro
  explícito, não `LocalDate.now()` — para determinismo em teste) for posterior ao
  `dueDate`, considere atraso "em curso" até a data de referência.

Implemente em `FineCalculator.calculate(LoanContext context, LocalDate referenceDate)`
retornando um `BigDecimal`.

### RN-B3 — Limite de renovações

* Máximo de **2 renovações** por empréstimo.
* Uma renovação é bloqueada se `hasReservationFromAnotherMember == true`, mesmo que o
  limite de renovações não tenha sido atingido.
* Uma renovação é bloqueada se já houver multa pendente (`hasPendingFine == true`).

Implemente em `RenewalPolicy.canRenew(LoanContext context)` retornando um resultado que
diferencie **permitido** de **bloqueado com motivo** (ex.: um `record RenewalDecision
(boolean allowed, String reason)` ou um enum de motivo — evite retornar apenas
`boolean`, pois o motivo do bloqueio é parte do requisito).

### RN-B4 — Bloqueio de novo empréstimo

Um novo empréstimo deve ser bloqueado se o membro:

* tiver multa pendente (`hasPendingFine == true`), OU
* tiver **3 ou mais** empréstimos ativos em atraso (`activeOverdueLoansCount >= 3`).

Implemente em `NewLoanEligibilityPolicy.canBorrow(LoanContext context)`, com o mesmo
princípio de retorno com motivo da RN-B3.

### RN-B5 — Máquina de estados do empréstimo

Modele os estados e transições válidas como um enum + função de transição pura,
rejeitando transições inválidas com uma exceção específica:

```text
ATIVO -> DEVOLVIDO_NO_PRAZO   (se devolvido até a data prevista)
ATIVO -> DEVOLVIDO_COM_ATRASO (se devolvido após a data prevista)
ATIVO -> PERDIDO              (transição explícita, não automática por data)
DEVOLVIDO_NO_PRAZO -> (terminal, sem transições)
DEVOLVIDO_COM_ATRASO -> (terminal, sem transições)
PERDIDO -> (terminal, sem transições)
```

Implemente em `LoanStateMachine.transitionOnReturn(LoanStatus current, LocalDate
dueDate, LocalDate returnDate)` e `LoanStateMachine.markAsLost(LoanStatus current)`,
lançando `IllegalStateTransitionException` para transições inválidas (ex.: tentar
devolver um empréstimo já `PERDIDO`).

---

## 4. Arquitetura obrigatória

```text
task-b-loan-policy-engine/
  src/
    main/
      java/
        com/bomos/library/policy/
          domain/
            MemberType.java
            LoanContext.java
            LoanStatus.java
          term/
            LoanTermCalculator.java
          fine/
            FineCalculator.java
          renewal/
            RenewalPolicy.java
            RenewalDecision.java
          eligibility/
            NewLoanEligibilityPolicy.java
            EligibilityDecision.java
          state/
            LoanStateMachine.java
            IllegalStateTransitionException.java
    test/
      java/
        com/bomos/library/policy/
          term/LoanTermCalculatorTest.java
          fine/FineCalculatorTest.java
          renewal/RenewalPolicyTest.java
          eligibility/NewLoanEligibilityPolicyTest.java
          state/LoanStateMachineTest.java
  Dockerfile      (opcional — apenas para rodar mvn de forma determinística; ver seção 7)
  .dockerignore
  pom.xml
  README.md
  SELF-CHECK.md
  DESIGN.md
  PLAN.md
```

Nenhuma classe desta tarefa deve depender de Spring, JPA, HTTP ou qualquer I/O. Todos os
métodos devem ser puros (mesma entrada → mesma saída, sem efeito colateral), exceto onde
uma exceção é explicitamente especificada.

---

## 5. Regras de design

* SOLID, DRY, Clean Code, KISS, YAGNI.
* Nada de números mágicos: prazos, valor de multa e teto devem ser constantes nomeadas.
* Cada política (`RenewalPolicy`, `NewLoanEligibilityPolicy`) deve retornar uma decisão
  com motivo, não apenas um booleano — importante para que a Tarefa C possa exibir a
  razão do bloqueio ao usuário.
* Não crie dependência circular entre os pacotes `term/`, `fine/`, `renewal/`,
  `eligibility/`, `state/` — cada um deve ser testável isoladamente.

---

## 6. Testes — tabelas de decisão obrigatórias

Implemente os testes antes do código (TDD, seção 0.3). Use `@ParameterizedTest` com
tabelas cobrindo, no mínimo:

### LoanTermCalculatorTest

```text
ALUNO,     data X -> data X + 7 dias
PROFESSOR, data X -> data X + 14 dias
COMUM,     data X -> data X + 10 dias
```

### FineCalculatorTest

```text
sem atraso (returnDate == dueDate)          -> R$ 0,00
sem atraso (returnDate < dueDate)           -> R$ 0,00
1 dia de atraso                             -> R$ 1,50
5 dias de atraso                            -> R$ 7,50
20 dias de atraso (acima do teto)           -> R$ 30,00 (teto)
returnDate null, referenceDate > dueDate    -> multa "em curso" calculada corretamente
```

### RenewalPolicyTest

```text
0 renovações, sem reserva, sem multa        -> permitido
2 renovações (no limite)                    -> bloqueado, motivo = limite atingido
1 renovação, com reserva de outro membro    -> bloqueado, motivo = reserva de terceiro
0 renovações, com multa pendente            -> bloqueado, motivo = multa pendente
```

### NewLoanEligibilityPolicyTest

```text
sem multa, 0 atrasados                      -> permitido
com multa pendente                          -> bloqueado, motivo = multa pendente
2 atrasados                                 -> permitido (limite é 3+)
3 atrasados                                 -> bloqueado, motivo = excesso de atraso
```

### LoanStateMachineTest

```text
ATIVO, devolvido no prazo                   -> DEVOLVIDO_NO_PRAZO
ATIVO, devolvido com atraso                 -> DEVOLVIDO_COM_ATRASO
ATIVO, marcado como perdido                 -> PERDIDO
DEVOLVIDO_NO_PRAZO, tentar devolver de novo -> lança IllegalStateTransitionException
PERDIDO, tentar devolver                    -> lança IllegalStateTransitionException
```

Não há número mínimo de testes fixo — o critério objetivo é a cobertura da seção 8 e a
cobertura funcional de **todas** as linhas das tabelas acima.

---

## 7. Cobertura Jacoco e validação via Docker

Configure Jacoco no `pom.xml`. Cobertura mínima:

```text
90% de linhas de cobertura no total (tarefa de lógica pura — meta mais alta que a
Tarefa A, pois não há infraestrutura para justificar código descoberto)
```

Configure `jacoco:check` ligado à fase `verify` para o build falhar automaticamente
abaixo do limite.

Mesmo sendo uma tarefa sem servidor, valide o build de forma determinística via Docker
(consistência com as demais tarefas do case):

```bash
docker run --rm -v "$PWD:/app" -w /app maven:3.9-eclipse-temurin-17 mvn clean test jacoco:report
docker run --rm -v "$PWD:/app" -w /app maven:3.9-eclipse-temurin-17 mvn clean package
```

Registre a cobertura total e por pacote em `SELF-CHECK.md`.

---

## 8. Documentação obrigatória

* `README.md` — visão geral das classes de regra, como rodar os testes via Docker.
* `DESIGN.md` — saída da fase brainstorming (tabelas de decisão e casos de borda).
* `PLAN.md` — saída da fase writing-plans.
* `SELF-CHECK.md` — evidências reais de execução, autorrevisão por severidade,
  limitações conhecidas, e o **horário de início/término e a duração total da
  sessão** (seção 0.1).

## 9. Critérios de aceite

* `SELF-CHECK.md` registra horário de início, horário de término e duração total da
  sessão (seção 0.1).
* Todas as classes da seção 4 implementadas, sem dependência de Spring/JPA/HTTP.
* Todas as regras RN-B1 a RN-B5 implementadas e cobertas por teste.
* `mvn clean test jacoco:report` — todos os testes passam, cobertura ≥ 90% (enforced).
* `mvn clean package` — build bem-sucedido.
* Políticas de bloqueio (`RenewalPolicy`, `NewLoanEligibilityPolicy`) retornam motivo,
  não apenas booleano.
* `DESIGN.md`, `PLAN.md` e `SELF-CHECK.md` presentes com conteúdo real.
