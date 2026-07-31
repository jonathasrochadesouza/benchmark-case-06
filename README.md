# Case 06 — Sistema de Empréstimo de Biblioteca (modelos locais)

## Por que este case existe

Os cases 01–05 foram desenhados para comparar modelos **via API** (OpenRouter/provedores
pagos), medindo custo por token além de qualidade. Ao planejar testar modelos **rodando
localmente** — `Allenai Olmo 3 Instructions 32B` e `Google Gemma 4 31B` — em uma estação
com **128GB RAM, GPU 32GB e CPU de alto desempenho (Ubuntu)**, surgiram duas limitações
dos cases existentes para esse cenário:

1. **Tamanho/duração**: cases como o 01/03/05 (SDL completo ou full-stack com Postgres +
   Flyway + Angular) são longos demais para uma primeira rodada de comparação local —
   modelos locais menores tendem a degradar mais em tarefas longas (context rot,
   inconsistência entre arquivos), o que confunde "o modelo é ruim" com "a tarefa é longa
   demais para qualquer modelo nessa faixa de parâmetros".
2. **Runtime**: os cases existentes assumem Windows/PowerShell/Podman. O ambiente de
   teste local é **Ubuntu com Docker** — não há necessidade das ressalvas de Podman
   (case 02) nem do pipeline PowerShell completo.

O **Case 06** resolve isso com um domínio pequeño e familiar (empréstimo de biblioteca),
**dividido em 3 tarefas pequenas e independentes**, cada uma validável isoladamente,
permitindo comparar os modelos locais em **três tipos de raciocínio diferentes** sem
depender de uma única tarefa monolítica:

| Tarefa | O que testa | Por que separar |
|---|---|---|
| **A — Backend CRUD** | Modelagem de entidades, persistência, validação, testes de integração | Ponto fraco comum em modelos menores: relações JPA, DTOs, Bean Validation |
| **B — Motor de regras de empréstimo** | Raciocínio lógico puro, sem I/O (prazos, multas, renovações, bloqueios) | Mais fácil de auditar manualmente linha a linha; expõe erros de lógica que passam despercebidos em CRUD |
| **C — Frontend Angular 18** | Integração full-stack, consumo de API, Signals, UI | Costuma degradar mais em modelos locais (contexto maior, duas linguagens no mesmo raciocínio) |

Cada tarefa é pequena o suficiente para caber no orçamento de contexto de um modelo
local de ~30B parâmetros, mas realista o suficiente para expor diferenças de qualidade.

## Metodologia — Superpowers (obra/superpowers)

Diferente dos cases anteriores (que descrevem só o "o quê" em um prompt único), as
3 tarefas deste case pedem explicitamente ao modelo para seguir o **workflow oficial do
Superpowers** (https://github.com/obra/superpowers) durante a execução:

```text
1. brainstorming              -> refina o problema em um design document curto
2. writing-plans               -> quebra o design em tarefas pequenas (2-5 min cada)
3. test-driven-development     -> RED-GREEN-REFACTOR: teste falha -> código mínimo -> teste passa
4. requesting-code-review      -> revisão própria contra o plano, por severidade
5. verification-before-completion -> só declara "feito" com evidência real de execução
```

Isso é pedido **dentro do próprio `prompt.md`** de cada tarefa (seção "Metodologia
obrigatória"), para que o `SELF-CHECK.md` final registre não só o código gerado, mas
também o **design document** e o **plano de implementação** produzidos pelo modelo antes
de codificar — dados extras úteis para julgar a qualidade de raciocínio dos modelos
locais, além do código final.

> Se o harness usado para rodar o modelo local já tiver o plugin Superpowers instalado,
> as skills disparam automaticamente. Se não tiver, o próprio prompt descreve o
> mini-workflow (brainstorm → plano → TDD → review → verificação) para ser seguido
> manualmente, sem depender da instalação do plugin.

## Domínio (compartilhado pelas 3 tarefas)

- **Livro**: título, autor, ISBN, quantidade total, quantidade disponível.
- **Membro**: nome, matrícula, tipo (`ALUNO`, `PROFESSOR`, `COMUM` — afeta prazo/multa).
- **Empréstimo**: livro, membro, data do empréstimo, data prevista de devolução, data
  efetiva de devolução, status (`ATIVO`, `DEVOLVIDO_NO_PRAZO`, `DEVOLVIDO_COM_ATRASO`,
  `PERDIDO`).

## Estrutura das tarefas

```text
case-06-library-loan-system/
├── README.md                          # este arquivo
├── task-a-backend-crud/
│   ├── prompt.md                      # CRUD de Livro/Membro/Empréstimo (Java 17 + Docker)
│   └── expected-checklist.md
├── task-b-loan-policy-engine/
│   ├── prompt.md                      # Motor de regras puro (prazos, multas, renovação)
│   └── expected-checklist.md
├── task-c-frontend-angular/
│   ├── prompt.md                      # UI Angular 18 consumindo a API das tarefas A+B
│   └── expected-checklist.md
└── results/{modelo}/                  # saída gerada por modelo (task-a/, task-b/, task-c/)
```

## Stack

- **Java 17** (LTS, igual ao case-01/03/04) — Tarefa A e B.
- **Spring Boot 3** + Spring Data JPA + Bean Validation — Tarefa A.
- **Java 17 puro** (sem framework) — Tarefa B, para isolar raciocínio de regra de negócio
  de qualquer boilerplate de infraestrutura.
- **Angular 18** (Standalone Components + Signals) — Tarefa C.
- **Docker** (não Podman — o host de teste é **Ubuntu**, sem as ressalvas específicas de
  Podman do case-02): `Dockerfile` multi-stage + `docker-compose.yml` por tarefa, e um
  `docker-compose.yml` de topo (a criar quando as 3 tarefas forem integradas) unindo
  `postgres` + `backend` + `frontend`.

## Ordem recomendada de execução

`Tarefa A → Tarefa B → Tarefa C`. A Tarefa C depende dos endpoints da A (e indiretamente
da B, já que os prazos/multas calculados pela B aparecem na UI). A Tarefa B pode ser
executada em paralelo à A por ser desacoplada (não depende de banco), mas a integração
final assume que A já existe.

## Como isso se compara aos outros cases

Diferente do case-02 (Podman, Windows) e do case-05 (Docker, mas monolítico e longo),
o case-06 é o primeiro a:

- assumir **Ubuntu + Docker puro** como ambiente de execução;
- ser **explicitamente fragmentado em 3 sub-cases pequenos** em vez de 1 prompt grande;
- exigir o **workflow Superpowers** como parte do prompt, não apenas o resultado final.
