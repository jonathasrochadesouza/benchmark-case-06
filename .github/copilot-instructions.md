# Instruções do projeto — Case 06: Sistema de Empréstimo de Biblioteca

Case dividido em **3 tarefas independentes**, cada uma com seu próprio `prompt.md` e
`expected-checklist.md`, pensado para comparar **modelos locais** (ex.: Allenai Olmo 3
Instructions 32B, Google Gemma 4 31B) em uma estação Ubuntu com Docker.

## Fontes da verdade (não duplicar aqui)

- **`README.md`** (raiz do case) = motivação, domínio compartilhado, metodologia
  Superpowers e estrutura das 3 tarefas.
- **`task-a-backend-crud/prompt.md`** = o quê da Tarefa A (CRUD Java 17 + Spring Boot).
- **`task-b-loan-policy-engine/prompt.md`** = o quê da Tarefa B (motor de regras puro).
- **`task-c-frontend-angular/prompt.md`** = o quê da Tarefa C (Angular 18).

## Comportamento

- Ambiente alvo de execução: **Ubuntu + Docker** (não Podman, não Windows/PowerShell).
- Cada tarefa é validada isoladamente pelo seu próprio `expected-checklist.md`.
- Os 3 prompts exigem o workflow do **Superpowers** (brainstorming → writing-plans →
  TDD → code review → verification) com evidência em `DESIGN.md`, `PLAN.md` e
  `SELF-CHECK.md` por tarefa.
