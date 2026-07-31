# Checklist de Validação — Case 06 / Tarefa B: Motor de Regras de Empréstimo

## Metodologia (Superpowers)

- [ ] `DESIGN.md` presente com tabelas de decisão e casos de borda (fase brainstorming)
- [ ] `PLAN.md` presente com tarefas pequenas por regra (fase writing-plans)
- [ ] `SELF-CHECK.md` inclui autorrevisão por severidade (fase requesting-code-review)
- [ ] `SELF-CHECK.md` inclui evidências reais de execução (fase verification-before-completion)
- [ ] `SELF-CHECK.md` registra horário de início, horário de término e duração total da sessão

## Estrutura do projeto

- [ ] `pom.xml` na raiz (sem Spring, sem JPA) com Jacoco configurado
- [ ] `.dockerignore`
- [ ] `README.md`

## Domínio

- [ ] `domain/MemberType.java` (ALUNO, PROFESSOR, COMUM)
- [ ] `domain/LoanContext.java`
- [ ] `domain/LoanStatus.java` (ATIVO, DEVOLVIDO_NO_PRAZO, DEVOLVIDO_COM_ATRASO, PERDIDO)

## Classes de regra

- [ ] `term/LoanTermCalculator.java` — RN-B1
- [ ] `fine/FineCalculator.java` — RN-B2 (usa `BigDecimal`, constantes nomeadas)
- [ ] `renewal/RenewalPolicy.java` + `renewal/RenewalDecision.java` — RN-B3
- [ ] `eligibility/NewLoanEligibilityPolicy.java` + `eligibility/EligibilityDecision.java` — RN-B4
- [ ] `state/LoanStateMachine.java` + `state/IllegalStateTransitionException.java` — RN-B5

## Regras de negócio cobertas por teste

- [ ] RN-B1: prazo 7 dias (ALUNO), 14 dias (PROFESSOR), 10 dias (COMUM)
- [ ] RN-B2: multa R$1,50/dia, teto R$30,00, zero se sem atraso, cálculo "em curso"
- [ ] RN-B3: limite 2 renovações, bloqueio por reserva de terceiro, bloqueio por multa pendente
- [ ] RN-B4: bloqueio por multa pendente, bloqueio por 3+ atrasados, permitido com 2 atrasados
- [ ] RN-B5: transições válidas (no prazo/atraso/perdido) e rejeição de transição inválida

## Testes

- [ ] `LoanTermCalculatorTest.java` (parametrizado)
- [ ] `FineCalculatorTest.java` (parametrizado)
- [ ] `RenewalPolicyTest.java` (parametrizado, valida motivo do bloqueio)
- [ ] `NewLoanEligibilityPolicyTest.java` (parametrizado, valida motivo do bloqueio)
- [ ] `LoanStateMachineTest.java` (inclui casos de exceção)

## Design e princípios

- [ ] Nenhuma classe de produção depende de Spring/JPA/HTTP
- [ ] Métodos puros (sem efeito colateral, exceto exceções especificadas)
- [ ] Sem números mágicos (constantes nomeadas para prazos, valor de multa, teto)
- [ ] Políticas retornam decisão com motivo, não apenas booleano
- [ ] Sem dependência circular entre pacotes `term/`, `fine/`, `renewal/`, `eligibility/`, `state/`

## Métricas de qualidade (coletadas automaticamente)

- [ ] `mvn clean test jacoco:report` — todos os testes passando (via Docker, Java 17)
- [ ] Cobertura ≥ 90% (enforced via `jacoco:check` na fase `verify`)
- [ ] `mvn clean package` — build bem-sucedido
