# Checklist de Validação — Case 06 / Tarefa A: Backend CRUD

## Metodologia (Superpowers)

- [ ] `DESIGN.md` presente com conteúdo real (fase brainstorming)
- [ ] `PLAN.md` presente com tarefas pequenas e critério de verificação (fase writing-plans)
- [ ] `SELF-CHECK.md` inclui autorrevisão por severidade (fase requesting-code-review)
- [ ] `SELF-CHECK.md` inclui evidências reais de execução (fase verification-before-completion)
- [ ] `SELF-CHECK.md` registra horário de início, horário de término e duração total da sessão

## Estrutura do projeto

- [ ] `pom.xml` na raiz com Spring Boot 3.3.x, Spring Data JPA, Flyway, Testcontainers, Jacoco
- [ ] `src/main/java/com/bomos/library/LibraryApplication.java`
- [ ] `src/main/resources/application.properties`
- [ ] `src/main/resources/db/migration/` com V001, V002, V003
- [ ] `Dockerfile` (multi-stage)
- [ ] `docker-compose.yml`
- [ ] `.dockerignore`
- [ ] `README.md`

## Módulos — Book

- [ ] `book/Book.java`
- [ ] `book/BookRepository.java`
- [ ] `book/BookService.java`
- [ ] `book/BookController.java`
- [ ] `book/dto/BookRequest.java`, `book/dto/BookResponse.java`

## Módulos — Member

- [ ] `member/Member.java`
- [ ] `member/MemberType.java` (enum ALUNO, PROFESSOR, COMUM)
- [ ] `member/MemberRepository.java`
- [ ] `member/MemberService.java`
- [ ] `member/MemberController.java`
- [ ] `member/dto/MemberRequest.java`, `member/dto/MemberResponse.java`

## Módulos — Loan

- [ ] `loan/Loan.java`
- [ ] `loan/LoanStatus.java` (enum ATIVO, DEVOLVIDO_NO_PRAZO, DEVOLVIDO_COM_ATRASO, PERDIDO)
- [ ] `loan/LoanRepository.java`
- [ ] `loan/LoanService.java`
- [ ] `loan/LoanController.java`
- [ ] `loan/policy/LoanPolicy.java` (interface — ponto de extensão para a Tarefa B)
- [ ] `loan/policy/DefaultLoanPolicy.java`
- [ ] `loan/dto/LoanRequest.java`, `loan/dto/LoanResponse.java`

## Exceções

- [ ] `exception/ResourceNotFoundException.java`
- [ ] `exception/BusinessRuleException.java`
- [ ] `exception/GlobalExceptionHandler.java`

## Endpoints

- [ ] `POST /api/books`
- [ ] `GET /api/books`
- [ ] `GET /api/books/{id}`
- [ ] `POST /api/members`
- [ ] `GET /api/members`
- [ ] `GET /api/members/{id}`
- [ ] `POST /api/loans` (decrementa disponibilidade, bloqueia se indisponível)
- [ ] `GET /api/loans/{id}`
- [ ] `GET /api/loans?membroId={id}`
- [ ] `PUT /api/loans/{id}/return` (calcula status no prazo/atraso, incrementa disponibilidade)

## Regras de validação

- [ ] Campos obrigatórios validados (Bean Validation)
- [ ] ISBN único — `409 Conflict`
- [ ] Matrícula única — `409 Conflict`
- [ ] Empréstimo sem exemplar disponível — `409 Conflict`
- [ ] Recurso inexistente — `404 Not Found`
- [ ] Corpo de erro padronizado via `GlobalExceptionHandler`

## Testes

- [ ] `BookServiceTest.java`
- [ ] `BookControllerTest.java`
- [ ] `BookRepositoryTest.java` (Testcontainers)
- [ ] `MemberServiceTest.java`
- [ ] `MemberControllerTest.java`
- [ ] `MemberRepositoryTest.java` (Testcontainers)
- [ ] `LoanServiceTest.java`
- [ ] `LoanControllerTest.java`
- [ ] `LoanRepositoryTest.java` (Testcontainers)
- [ ] Cenário: criação de empréstimo com sucesso
- [ ] Cenário: criação sem exemplar disponível
- [ ] Cenário: devolução no prazo
- [ ] Cenário: devolução com atraso
- [ ] Cenário: violação de unicidade (ISBN/matrícula)

## Métricas de qualidade (coletadas automaticamente)

- [ ] `mvn clean test jacoco:report` — todos os testes passando
- [ ] Cobertura ≥ 80% (enforced via `jacoco:check` na fase `verify`)
- [ ] `mvn clean package` — build bem-sucedido
- [ ] `docker build` — imagem gerada sem erros
- [ ] `docker compose up` — backend + postgres sobem sem intervenção manual
- [ ] Migrations Flyway aplicadas no startup
