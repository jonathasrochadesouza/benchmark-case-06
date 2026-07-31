# Prompt mestre — Case 06 / Tarefa C: Frontend Angular 18 — Empréstimo de Biblioteca

Você é um engenheiro front-end sênior, especialista em **Angular 18**, **Standalone
Components**, **Signals**, **RxJS**, **TypeScript** e **Docker**.

Sua tarefa é implementar o **frontend** que consome a API REST do backend de empréstimo
de biblioteca (Tarefa A) — cadastro/listagem de livros e membros, criação de empréstimo
(exibindo o prazo calculado) e devolução (exibindo a multa calculada, se houver, pela
Tarefa B). O projeto deve ser **completo, executável e validado** via Docker.

Não entregue apenas explicações. **Crie ou altere os arquivos do projeto, implemente os
testes, rode os comandos, corrija falhas e finalize somente com evidências reais em
`SELF-CHECK.md`.**

---

## 0. Metodologia obrigatória — Superpowers

Antes de escrever qualquer código, siga o workflow do **Superpowers**
(https://github.com/obra/superpowers). Se o seu harness já tiver o plugin/skills do
Superpowers instalado, deixe-o guiar o processo normalmente. Se não tiver, siga
manualmente estas 5 fases, nesta ordem, e registre a saída de cada uma delas em
`SELF-CHECK.md`:

1. **brainstorming** — produza um `DESIGN.md` descrevendo: telas, componentes, fluxo de
   navegação, decisões de estado (Signals vs. serviço com `BehaviorSubject`), e
   contrato de API assumido (endpoints da Tarefa A que serão consumidos).
2. **writing-plans** — produza um `PLAN.md` quebrando a implementação em tarefas
   pequenas (ex.: "criar `BookService` + teste", "criar `BookListComponent` + teste",
   "criar fluxo de criação de empréstimo").
3. **test-driven-development** — para cada componente/serviço, escreva o teste antes
   (RED), confirme que falha, implemente o mínimo (GREEN), depois refatore.
4. **requesting-code-review** — autorrevisão contra `PLAN.md` e o checklist, classificada
   por severidade, registrada em `SELF-CHECK.md`.
5. **verification-before-completion** — só declare concluído após rodar de fato `ng
   build`, `ng test` (modo headless) e `docker compose up`, colando evidências reais em
   `SELF-CHECK.md`.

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
Tarefa: C de 3 (Frontend Angular 18)
Runtime obrigatório: Docker (não Podman)
Host de execução alvo: Ubuntu
Depende de: API REST da Tarefa A (backend), rodando em http://localhost:8080 por padrão
```

Tecnologias obrigatórias:

* Angular 18 (versão fixada no `package.json`, não use `^` sem revisão — trave em uma
  versão 18.x concreta)
* Standalone Components (sem `NgModule` além do necessário para build)
* Angular Signals para estado local dos componentes
* RxJS + `HttpClient` para chamadas HTTP
* TypeScript estrito (`strict: true` no `tsconfig.json`)
* Angular Material **ou** apenas CSS simples — minimalista, sem exigência de design
  elaborado; o foco é funcionalidade, não estética
* Karma/Jasmine (padrão do Angular CLI) para testes
* Docker (build multi-stage: Node para build, Nginx para servir estático)

### Política de versionamento (git)

* Não faça commit nem push automaticamente, a menos que solicitado.
* Se for versionar, use um branch novo (ex.: `feat/library-loan-task-c`).

---

## 2. Contrato de API assumido (produzido pela Tarefa A)

Assuma os seguintes endpoints (ajuste nomes de campo conforme a Tarefa A real, mas
documente a suposição em `DESIGN.md` se divergir):

```text
GET    /api/books                 -> Book[]
POST   /api/books                 -> Book
GET    /api/books/{id}            -> Book

GET    /api/members               -> Member[]
POST   /api/members               -> Member

POST   /api/loans                 -> Loan (inclui dataPrevistaDevolucao calculada)
GET    /api/loans/{id}            -> Loan
GET    /api/loans?membroId={id}   -> Loan[]
PUT    /api/loans/{id}/return     -> Loan (inclui status final; se houver multa, o
                                          corpo deve conter o valor — assuma um campo
                                          `multa` no `Loan` retornado; se a Tarefa A não
                                          expuser isso, documente a limitação em
                                          `SELF-CHECK.md` e simule com um valor
                                          calculado no próprio frontend a partir de
                                          `dataPrevistaDevolucao`/`dataEfetivaDevolucao`)

Book:   { id, titulo, autor, isbn, quantidadeTotal, quantidadeDisponivel }
Member: { id, nome, matricula, tipo: 'ALUNO' | 'PROFESSOR' | 'COMUM' }
Loan:   { id, livroId, membroId, dataEmprestimo, dataPrevistaDevolucao,
          dataEfetivaDevolucao, status, multa? }
```

A URL base da API deve ser configurável via `environment.ts` /
`environment.prod.ts`, não hardcoded nos componentes.

---

## 3. Telas obrigatórias

### 3.1 Lista de Livros (`/books`)

* Tabela/lista com título, autor, ISBN, disponibilidade (`quantidadeDisponivel` /
  `quantidadeTotal`).
* Formulário (inline ou modal) para cadastrar novo livro.
* Indicação visual clara quando `quantidadeDisponivel == 0`.

### 3.2 Lista de Membros (`/members`)

* Tabela/lista com nome, matrícula, tipo.
* Formulário para cadastrar novo membro.

### 3.3 Novo Empréstimo (`/loans/new`)

* Seleção de livro (apenas com disponibilidade > 0) e membro.
* Ao confirmar, chama `POST /api/loans` e exibe a `dataPrevistaDevolucao` retornada
  (calculada pela regra de negócio do backend/Tarefa B).
* Trata e exibe erro amigável se o backend responder `409` (sem exemplar disponível)
  ou `404` (livro/membro inexistente).

### 3.4 Devolução (`/loans/return`)

* Busca de empréstimo ativo (por id ou por membro).
* Ao confirmar devolução, chama `PUT /api/loans/{id}/return` e exibe:
  * status final (`DEVOLVIDO_NO_PRAZO` ou `DEVOLVIDO_COM_ATRASO`);
  * valor da multa, se houver (destaque visual quando `multa > 0`).

---

## 4. Arquitetura obrigatória (feature-first)

```text
task-c-frontend-angular/
  src/
    app/
      app.config.ts
      app.routes.ts
      app.component.ts
      core/
        models/
          book.model.ts
          member.model.ts
          loan.model.ts
        services/
          book.service.ts
          member.service.ts
          loan.service.ts
      shared/
        components/
          loading-spinner.component.ts
          error-banner.component.ts
      features/
        books/
          book-list.component.ts
          book-form.component.ts
        members/
          member-list.component.ts
          member-form.component.ts
        loans/
          new-loan.component.ts
          return-loan.component.ts
    environments/
      environment.ts
      environment.prod.ts
    main.ts
    styles.css
  Dockerfile
  nginx.conf
  .dockerignore
  package.json
  angular.json
  tsconfig.json
  README.md
  SELF-CHECK.md
  DESIGN.md
  PLAN.md
```

Regras:

* Organização por feature (`books/`, `members/`, `loans/`), não por tipo de arquivo.
* Serviços em `core/services/` — um por recurso (`BookService`, `MemberService`,
  `LoanService`), cada um encapsulando as chamadas HTTP do respectivo recurso.
* Componentes standalone; estado local com `signal()`/`computed()` onde fizer sentido
  (ex.: lista carregada, formulário em edição, erro atual).
* Sem lógica de negócio duplicada nos componentes — cálculos de exibição (ex.: "está em
  atraso?") podem ficar no componente, mas a fonte da verdade é sempre a resposta da
  API.

---

## 5. Regras de design

* SOLID, DRY, Clean Code, KISS, YAGNI.
* Componentes com responsabilidade única (listar vs. formulário vs. fluxo de
  empréstimo/devolução em componentes separados).
* Tratamento de erro visível ao usuário (não apenas `console.error`).
* Sem chamadas HTTP diretamente nos componentes — sempre via `core/services/`.

---

## 6. Testes

Implemente testes antes do código de produção (fase TDD, seção 0.3), usando o executor
padrão do Angular CLI (Karma/Jasmine) em **modo headless** (`ChromeHeadless`), já que o
ambiente de validação é um container Docker sem display gráfico.

Cubra ao menos:

* `BookService`, `MemberService`, `LoanService`: chamadas HTTP mockadas
  (`HttpClientTestingModule` ou `provideHttpClientTesting()`), incluindo caminho de
  erro (409/404).
* `book-list.component`: renderiza lista, exibe indicação de indisponibilidade.
* `new-loan.component`: submissão bem-sucedida exibe prazo; erro 409 exibe mensagem
  amigável.
* `return-loan.component`: devolução com multa exibe o valor; devolução sem multa não
  exibe destaque de multa.

Não há número mínimo de testes fixo — cubra ao menos 1 service e os fluxos principais de
`new-loan` e `return-loan` (caminho feliz + erro).

---

## 7. Docker

Crie `Dockerfile` multi-stage:

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine AS runtime
COPY --from=build /app/dist/task-c-frontend-angular /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

Ajuste o caminho de `dist/` conforme o nome real do projeto Angular gerado. Crie
`nginx.conf` com fallback de rota para SPA (`try_files $uri $uri/ /index.html;`) e,
se necessário, um `docker-compose.yml` que suba o frontend junto de um `backend` (mock
ou apontando para a Tarefa A, se disponível no mesmo `results/{modelo}/`), configurável
via variável de ambiente/`environment.ts` para a URL da API.

Use **Docker** (não Podman):

```bash
docker build -t bomos-library-task-c .
docker run -p 4200:80 bomos-library-task-c
```

---

## 8. Comandos obrigatórios de validação

Execute e registre evidências reais em `SELF-CHECK.md`:

```bash
docker run --rm -v "$PWD:/app" -w /app node:20-alpine sh -c "npm ci && npm run build"
docker run --rm -v "$PWD:/app" -w /app node:20-alpine sh -c "npm ci && npm run test -- --watch=false --browsers=ChromeHeadless"
docker build -t bomos-library-task-c .
docker run -d -p 4200:80 --name library-task-c bomos-library-task-c
docker stop library-task-c && docker rm library-task-c
```

Se `ChromeHeadless` não estiver disponível na imagem `node:20-alpine`, use uma imagem
com Chromium (ex.: instale `chromium` via `apk add` no estágio de teste, ou uma imagem
alternativa como `zenika/alpine-chrome` combinada com Node) — documente a escolha em
`SELF-CHECK.md`. Não declare os testes como "passando" sem executá-los de fato.

---

## 9. Documentação obrigatória

* `README.md` — como subir via Docker, telas disponíveis, URL da API esperada.
* `DESIGN.md` — saída da fase brainstorming (telas, componentes, contrato de API
  assumido).
* `PLAN.md` — saída da fase writing-plans.
* `SELF-CHECK.md` — evidências reais de execução (`ng build`, `ng test`, Docker),
  autorrevisão por severidade, limitações conhecidas (ex.: divergência do contrato de
  API real da Tarefa A, se aplicável), e o **horário de início/término e a duração
  total da sessão** (seção 0.1).

## 10. Critérios de aceite

* `SELF-CHECK.md` registra horário de início, horário de término e duração total da
  sessão (seção 0.1).
* As 4 telas da seção 3 implementadas e navegáveis.
* Serviços HTTP isolados em `core/services/`, sem chamada HTTP direta em componente.
* `ng build` — build de produção bem-sucedido.
* `ng test` (headless) — todos os testes passam.
* `docker build` — imagem gerada sem erros; `docker run` serve a aplicação corretamente.
* `DESIGN.md`, `PLAN.md` e `SELF-CHECK.md` presentes com conteúdo real.
