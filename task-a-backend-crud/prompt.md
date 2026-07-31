# Prompt mestre — Case 06 / Tarefa A: Backend CRUD — Empréstimo de Biblioteca

Você é um engenheiro de software Java sênior, especialista em **Java 17**, **Spring Boot
3**, **Spring Data JPA**, **Bean Validation**, **Maven**, **JUnit 5**, **Mockito**,
**AssertJ**, **Jacoco**, **Testcontainers** e **Docker**.

Sua tarefa é implementar o **backend CRUD** de um sistema de empréstimo de biblioteca:
cadastro de livros, membros e criação/consulta de empréstimos, com build, testes,
cobertura e execução validados em container **Docker** (imagem OpenJDK 17 LTS).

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

1. **brainstorming** — antes de codificar, produza um **design document** curto
   (`DESIGN.md`) descrevendo: entidades e seus campos, endpoints previstos, decisões de
   modelagem (ex.: como representar `quantidadeDisponível`), e alternativas descartadas
   e por quê. Não pule esta fase mesmo que o domínio pareça simples.
2. **writing-plans** — quebre a implementação em um **plano de tarefas pequenas**
   (`PLAN.md`), cada uma com escopo de poucos minutos (ex.: "criar entidade `Livro` +
   teste de validação", "criar `LivroRepository` + teste de integração com
   Testcontainers"). Cada item do plano deve ter caminho de arquivo e critério de
   verificação claro.
3. **test-driven-development** — para cada item do plano, siga RED → GREEN → REFACTOR:
   escreva o teste primeiro, confirme que falha, implemente o mínimo para passar,
   depois refatore. Não escreva código de produção sem um teste falhando antes.
4. **requesting-code-review** — ao final da implementação, revise seu próprio código
   contra o `PLAN.md` e o checklist deste prompt, classificando eventuais problemas por
   severidade (crítico/importante/menor). Registre essa autorrevisão em `SELF-CHECK.md`.
5. **verification-before-completion** — só declare a tarefa concluída depois de rodar
   de fato `mvn clean test jacoco:report`, `mvn clean package` e o `docker compose up`,
   colando as evidências reais (não descritas de memória) em `SELF-CHECK.md`.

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
Tarefa: A de 3 (Backend CRUD)
Java: 17 LTS
Runtime obrigatório: Docker (não Podman) com imagem OpenJDK 17 LTS
Host de execução alvo: Ubuntu
```

Tecnologias obrigatórias:

* Java 17 LTS
* Spring Boot 3.3.x (versão fixada, não use faixa aberta)
* Spring Data JPA
* Spring Validation (Bean Validation)
* PostgreSQL (via Docker; H2 é aceitável apenas para testes rápidos em memória, nunca
  como runtime oficial)
* Maven
* JUnit 5, Mockito, AssertJ
* Jacoco
* Testcontainers (Postgres)
* Docker / Docker Compose

## 1.1 Regra mais importante

Toda build, teste e execução oficial da tarefa deve ocorrer usando **Java 17 dentro de
container via Docker**. Não use como base o JDK local da máquina. Use imagens como:

```text
eclipse-temurin:17-jdk
eclipse-temurin:17-jre
maven:3.9-eclipse-temurin-17
```

### Política de versionamento (git)

* Não faça commit nem push automaticamente, a menos que solicitado.
* Se for versionar, crie um branch novo (ex.: `feat/library-loan-task-a`), nunca faça
  push direto em `main`/`master`.

---

## 2. Domínio

### Livro

* `id` (UUID)
* `titulo` (string, obrigatório)
* `autor` (string, obrigatório)
* `isbn` (string, obrigatório, único)
* `quantidadeTotal` (inteiro, obrigatório, > 0)
* `quantidadeDisponivel` (inteiro, obrigatório, ≥ 0, ≤ `quantidadeTotal`)

### Membro

* `id` (UUID)
* `nome` (string, obrigatório)
* `matricula` (string, obrigatório, único)
* `tipo` (enum: `ALUNO`, `PROFESSOR`, `COMUM`, obrigatório)

### Empréstimo

* `id` (UUID)
* `livroId` (FK para Livro, obrigatório)
* `membroId` (FK para Membro, obrigatório)
* `dataEmprestimo` (data, obrigatório, default = data atual)
* `dataPrevistaDevolucao` (data, obrigatório)
* `dataEfetivaDevolucao` (data, opcional — nulo enquanto ativo)
* `status` (enum: `ATIVO`, `DEVOLVIDO_NO_PRAZO`, `DEVOLVIDO_COM_ATRASO`, `PERDIDO`,
  obrigatório, default `ATIVO`)

> **Fora do escopo desta tarefa:** o cálculo de `dataPrevistaDevolucao` por tipo de
> membro e o cálculo de multa por atraso são responsabilidade da **Tarefa B** (motor de
> regras). Nesta tarefa, ao criar um empréstimo, você pode aceitar
> `dataPrevistaDevolucao` como parâmetro de entrada simples (calculado por uma regra
> mínima e isolada, ex.: 7 dias fixos), deixando um ponto de extensão claro (ex.: uma
> interface `LoanPolicy` com uma implementação default) para que a Tarefa B possa
> substituir essa lógica sem alterar o restante do backend.

---

## 3. Arquitetura obrigatória

Use uma arquitetura em camadas simples e coesa:

```text
task-a-backend-crud/
  src/
    main/
      java/
        com/bomos/library/
          LibraryApplication.java
          book/
            Book.java
            BookRepository.java
            BookService.java
            BookController.java
            dto/
              BookRequest.java
              BookResponse.java
          member/
            Member.java
            MemberType.java
            MemberRepository.java
            MemberService.java
            MemberController.java
            dto/
              MemberRequest.java
              MemberResponse.java
          loan/
            Loan.java
            LoanStatus.java
            LoanRepository.java
            LoanService.java
            LoanController.java
            policy/
              LoanPolicy.java
              DefaultLoanPolicy.java
            dto/
              LoanRequest.java
              LoanResponse.java
          exception/
            ResourceNotFoundException.java
            BusinessRuleException.java
            GlobalExceptionHandler.java
      resources/
        application.properties
        db/migration/
          V001__create_book_table.sql
          V002__create_member_table.sql
          V003__create_loan_table.sql
    test/
      java/
        com/bomos/library/
          book/ (BookServiceTest.java, BookControllerTest.java, BookRepositoryTest.java)
          member/ (MemberServiceTest.java, MemberControllerTest.java, MemberRepositoryTest.java)
          loan/ (LoanServiceTest.java, LoanControllerTest.java, LoanRepositoryTest.java)
  Dockerfile
  docker-compose.yml
  .dockerignore
  pom.xml
  README.md
  SELF-CHECK.md
  DESIGN.md
  PLAN.md
```

Use **Flyway** para as migrations (é o dono do schema; não use `ddl-auto=update` em
produção — pode usar `validate` com Flyway aplicando o schema).

---

## 4. Regras de design

* SOLID, DRY, Clean Code, KISS, YAGNI, baixo acoplamento, alta coesão.
* Métodos pequenos, nomes claros, exceções específicas, mensagens amigáveis.
* Sem lógica de negócio em Controllers.
* Sem serviços anêmicos, sem God classes.

---

## 5. Endpoints obrigatórios

### Livros

* `POST /api/books` — cria livro (`quantidadeDisponivel` = `quantidadeTotal` na criação)
* `GET /api/books` — lista livros
* `GET /api/books/{id}` — obtém livro por id
* `GET /api/books?isbn={isbn}` — busca por ISBN (opcional, mas recomendado)

### Membros

* `POST /api/members` — cria membro
* `GET /api/members` — lista membros
* `GET /api/members/{id}` — obtém membro por id

### Empréstimos

* `POST /api/loans` — cria empréstimo:
  * valida que o livro existe e tem `quantidadeDisponivel > 0`;
  * decrementa `quantidadeDisponivel` do livro em 1;
  * define `status = ATIVO`.
* `GET /api/loans/{id}` — obtém empréstimo por id
* `GET /api/loans?membroId={id}` — lista empréstimos de um membro
* `PUT /api/loans/{id}/return` — registra devolução:
  * define `dataEfetivaDevolucao` = data atual;
  * define `status` como `DEVOLVIDO_NO_PRAZO` ou `DEVOLVIDO_COM_ATRASO` (comparando com
    `dataPrevistaDevolucao` — uso da lógica mínima local, sem invocar a Tarefa B);
  * incrementa `quantidadeDisponivel` do livro em 1.

## 6. Regras de validação (Bean Validation + regra de serviço)

* Campos obrigatórios validados via anotações (`@NotBlank`, `@NotNull`, `@Positive` etc).
* `isbn` e `matricula` únicos — violação deve retornar `409 Conflict` com mensagem clara.
* Criar empréstimo para livro sem exemplar disponível deve retornar `409 Conflict`
  (`BusinessRuleException`).
* Recurso não encontrado (`livroId`, `membroId`, `loanId` inexistente) deve retornar
  `404 Not Found` (`ResourceNotFoundException`).
* Use um `GlobalExceptionHandler` (`@RestControllerAdvice`) para padronizar o corpo de
  erro (ex.: `{ "status": 409, "message": "..." }`).

---

## 7. Testes

Implemente os testes antes do código de produção (fase TDD da seção 0).

* **Services**: JUnit 5 + Mockito, cobrindo caminho feliz e cada regra de erro.
* **Controllers**: `@WebMvcTest` ou `MockMvc` + Spring Test, validando status HTTP e
  corpo de resposta.
* **Repositories**: Testcontainers (Postgres), validando queries customizadas
  (ex.: `findByIsbn`, `findByMembroId`) e unicidade.

Não há número mínimo de testes. O critério objetivo é a cobertura da seção 9. Cubra ao
menos:

* criação de livro/membro válida e com dados inválidos;
* criação de empréstimo com sucesso, sem exemplar disponível, com livro/membro
  inexistente;
* devolução no prazo e com atraso;
* violação de unicidade de ISBN/matrícula.

---

## 8. Testcontainers

Use Testcontainers com a imagem `postgres:16-alpine` (ou LTS equivalente) para os testes
de repositório. Se o socket Docker não estiver disponível no ambiente de execução, os
testes de Testcontainers devem **pular explicitamente**
(`Assumptions.assumeTrue(dockerDisponivel())`), nunca falhar a suíte inteira — registre
o skip e o motivo em `SELF-CHECK.md`.

---

## 9. Cobertura Jacoco

Configure Jacoco no `pom.xml`. A cobertura mínima é:

```text
80% de linhas de cobertura de testes unitários no total
```

Configure `jacoco:check` ligado à fase `verify` para o build falhar automaticamente
abaixo do limite. Registre a cobertura total e por pacote em `SELF-CHECK.md`.

---

## 10. Docker

Crie `Dockerfile` multi-stage (build com `maven:3.9-eclipse-temurin-17`, runtime com
`eclipse-temurin:17-jre`), `docker-compose.yml` com os serviços `backend` + `postgres`,
e `.dockerignore`. Use **Docker** (não Podman):

```bash
docker build -t bomos-library-task-a .
docker compose up
```

O `docker-compose.yml` deve permitir `docker compose up` sem intervenção manual, com o
backend acessível em uma porta configurável (ex.: `8080`) e o Postgres inicializando
banco/usuário automaticamente.

---

## 11. Comandos obrigatórios de validação

Execute e registre evidências reais (não descreva de memória) em `SELF-CHECK.md`:

```bash
docker run --rm -v "$PWD:/app" -w /app maven:3.9-eclipse-temurin-17 mvn clean test jacoco:report
docker run --rm -v "$PWD:/app" -w /app maven:3.9-eclipse-temurin-17 mvn clean package
docker build -t bomos-library-task-a .
docker compose up -d
docker compose down
```

---

## 12. Documentação obrigatória

* `README.md` — como subir via `docker compose up`, endpoints disponíveis, exemplos de
  request/response.
* `DESIGN.md` — saída da fase brainstorming (seção 0.1).
* `PLAN.md` — saída da fase writing-plans (seção 0.2).
* `SELF-CHECK.md` — evidências reais de execução (build, testes, cobertura, docker),
  autorrevisão da fase requesting-code-review, limitações conhecidas, e o **horário
  de início/término e a duração total da sessão** (seção 0.1).

## 13. Critérios de aceite

* `SELF-CHECK.md` registra horário de início, horário de término e duração total da
  sessão (seção 0.1).
* `docker compose up` sobe backend + postgres sem intervenção manual.
* `mvn clean test jacoco:report` — todos os testes passam, cobertura ≥ 80% (enforced via
  `jacoco:check`).
* `mvn clean package` — build bem-sucedido.
* Endpoints da seção 5 implementados e cobertos por teste.
* `DESIGN.md`, `PLAN.md` e `SELF-CHECK.md` presentes com conteúdo real (não vazios).
