# Checklist de Validação — Case 06 / Tarefa C: Frontend Angular 18

## Metodologia (Superpowers)

- [ ] `DESIGN.md` presente com telas, componentes e contrato de API assumido (fase brainstorming)
- [ ] `PLAN.md` presente com tarefas pequenas (fase writing-plans)
- [ ] `SELF-CHECK.md` inclui autorrevisão por severidade (fase requesting-code-review)
- [ ] `SELF-CHECK.md` inclui evidências reais de execução (fase verification-before-completion)
- [ ] `SELF-CHECK.md` registra horário de início, horário de término e duração total da sessão

## Estrutura do projeto

- [ ] `package.json` com Angular 18.x (versão fixada)
- [ ] `angular.json`, `tsconfig.json` (`strict: true`)
- [ ] `Dockerfile` (multi-stage: node build + nginx runtime)
- [ ] `nginx.conf` com fallback de rota SPA
- [ ] `.dockerignore`
- [ ] `environments/environment.ts` e `environment.prod.ts` (URL da API configurável)
- [ ] `README.md`

## Core

- [ ] `core/models/book.model.ts`, `member.model.ts`, `loan.model.ts`
- [ ] `core/services/book.service.ts`
- [ ] `core/services/member.service.ts`
- [ ] `core/services/loan.service.ts`

## Features — Books

- [ ] `features/books/book-list.component.ts` — lista + indicação de indisponibilidade
- [ ] `features/books/book-form.component.ts` — cadastro de livro

## Features — Members

- [ ] `features/members/member-list.component.ts`
- [ ] `features/members/member-form.component.ts`

## Features — Loans

- [ ] `features/loans/new-loan.component.ts` — cria empréstimo, exibe prazo, trata 409/404
- [ ] `features/loans/return-loan.component.ts` — devolução, exibe status final e multa

## Shared

- [ ] `shared/components/loading-spinner.component.ts` (ou equivalente)
- [ ] `shared/components/error-banner.component.ts` (ou equivalente)

## Roteamento

- [ ] `/books`, `/members`, `/loans/new`, `/loans/return` navegáveis

## Design e princípios

- [ ] Standalone Components (sem NgModule além do necessário)
- [ ] Signals usados para estado local relevante
- [ ] Sem chamada HTTP direta em componente (sempre via `core/services/`)
- [ ] Tratamento de erro visível ao usuário (não apenas console)

## Testes

- [ ] `book.service.spec.ts` (ou equivalente) — HTTP mockado, inclui caminho de erro
- [ ] `member.service.spec.ts` ou `loan.service.spec.ts`
- [ ] `book-list.component.spec.ts` — renderiza lista e indisponibilidade
- [ ] `new-loan.component.spec.ts` — sucesso exibe prazo; erro 409 exibe mensagem
- [ ] `return-loan.component.spec.ts` — exibe multa quando houver, oculta quando não houver

## Métricas de qualidade (coletadas automaticamente)

- [ ] `ng build` (ou `npm run build`) — build de produção bem-sucedido
- [ ] `ng test --watch=false --browsers=ChromeHeadless` — todos os testes passando
- [ ] `docker build` — imagem gerada sem erros
- [ ] `docker run` — aplicação servida corretamente na porta configurada
