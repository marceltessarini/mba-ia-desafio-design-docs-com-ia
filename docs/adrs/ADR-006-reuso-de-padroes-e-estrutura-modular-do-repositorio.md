# ADR-006: Reuso dos Padrões Arquiteturais e Estrutura Modular do Repositório

**Status:** Aceito
**Data:** 2026-12-10
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-005: Assinatura HMAC-SHA256 e Rotação de Secret por Endpoint](./ADR-005-assinatura-hmac-sha256-e-rotacao-de-secret-por-endpoint.md)

## Contexto e Declaração do Problema

O repositório base (`Order Management System`) já possui uma arquitetura modular consolidada em `src/modules/` (`auth`, `users`, `customers`, `products` e `orders`), com separação consistente entre rotas, controladores, serviços, repositórios e schemas Zod, além de componentes transversais maduros: hierarquia `AppError`, `errorMiddleware` centralizado, `authenticate`/`requireRole`, paginação padronizada e logger estruturado Pino.

Com a introdução do Sistema de Webhooks de Notificação de Pedidos — que envolve novos endpoints de gestão, histórico de entregas, replay administrativo de DLQ e um processo worker dedicado — é necessário definir se a feature será construída reutilizando integralmente a arquitetura e os padrões existentes do monolito modular ou se introduzirá bibliotecas, convenções ou serviços separados. O prazo acordado de três sprints e o porte reduzido do time tornam a consistência interna e a velocidade de manutenção fatores críticos.

## Fatores de Decisão

- Reduzir curva de aprendizado, tempo de implementação e custo de manutenção para um time pequeno dentro do prazo de três sprints.
- Preservar previsibilidade operacional e contratual da API (formato de respostas de erro, validação, autenticação, RBAC e logging estruturado).
- Evitar fragmentação de bibliotecas e proliferação de padrões divergentes dentro da mesma base de código.
- Garantir compatibilidade com a estrutura de injeção manual de dependências (`src/app.ts`) e roteamento centralizado (`src/routes/index.ts`).

## Opções Consideradas

1. **Reuso máximo dos padrões existentes em um novo módulo `src/modules/webhooks/`** — Seguir a mesma organização modular (`routes`, `controller`, `service`, `repository`, `schemas`), reutilizando `AppError` (com prefixo `WEBHOOK_`), `errorMiddleware`, `Pino`, `Zod`, `paginated` e `authenticate`/`requireRole`.
2. **Introduzir novas bibliotecas ou convenções próprias exclusivas para webhooks** — Adotar biblioteca alternativa de logging, tratamento de erros customizado ou arquitetura diferenciada apenas no novo domínio.
3. **Construir o sistema de webhooks como microserviço separado com stack/base próprias** *(alternativa plausível de arquitetura para comparação)* — Isolar cadastro, outbox e worker em um repositório e serviço independentes do OMS.

## Decisão

Decidimos implementar a feature como um **novo módulo em `src/modules/webhooks/`** seguindo estritamente os padrões já consolidados no repositório: divisão em `routes`, `controller`, `service`, `repository` e `schemas` (acrescida do arquivo de processamento do worker, `webhook.worker.ts` ou `webhook.processor.ts`), composição em `src/app.ts` e montagem de rotas em `src/routes/index.ts`.

Todos os mecanismos transversais existentes serão reutilizados: validação de entrada via `validate` com Zod (`src/middlewares/validate.middleware.ts`), paginação via `paginated` (`src/shared/http/response.ts`), logging estruturado via Pino (`src/shared/logger/index.ts`) sem adição de nova biblioteca, autenticação/RBAC via `authenticate` e `requireRole` (`src/middlewares/auth.middleware.ts`) e tratamento centralizado pelo `errorMiddleware` (`src/middlewares/error.middleware.ts`). Todos os erros específicos do módulo herdarão de `AppError` (`src/shared/errors/app-error.ts`) adotando obrigatoriamente o **prefixo `WEBHOOK_`** em `UPPER_SNAKE_CASE` (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`), alinhado às convenções existentes (`INVALID_STATUS_TRANSITION`, `INSUFFICIENT_STOCK`).

## Prós e Contras das Opções

### Opção 1: Novo módulo `src/modules/webhooks/` com reuso máximo dos padrões (Escolhida)

**Prós:**

- Elimina retrabalho de infraestrutura transversal: `errorMiddleware`, `validate`, `authenticate`, `requireRole` e `Pino` já estão testados e integrados.
- Mantém uniformidade arquitetural entre todos os módulos de `src/modules/`, facilitando revisões de código, onboarding e testes ponta a ponta.
- Garante contratos consistentes para consumidores da API (mesmo envelope de erro JSON, mesma convenção de códigos e mesma autenticação JWT).
- Viabiliza a entrega dentro da estimativa de três sprints sem introduzir novas dependências de runtime.

**Contras:**

- Exige pequenas adaptações pontuais em componentes compartilhados existentes para suportar requisitos novos (como `NotFoundError`, `redactPaths` no Pino e rotas administrativas).
- Herda limitações atuais do modelo de autenticação do repositório, como a ausência de vínculo `User <-> Customer` no JWT (exigindo passagem explícita de `customer_id` no CRUD).
- Mantém API e worker acoplados ao mesmo repositório e ciclo de build TypeScript/Prisma.

### Opção 2: Novas bibliotecas ou convenções próprias no módulo de webhooks (Descartada)

**Prós:**

- Permitiria experimentar ferramentas ou estilos arquiteturais sem tocar em utilitários compartilhados do projeto.
- Evitaria adaptar classes existentes como `NotFoundError` ou configurações do logger atual.
- Daria liberdade local para escolhas específicas do subdomínio de notificações.

**Contras:**

- Introduz inconsistência de logs, formatos de erro e validação dentro da mesma aplicação, dificultando observabilidade e suporte em produção.
- Aumenta o peso de dependências e a sobrecarga cognitiva do time ao manter múltiplos padrões simultâneos.
- Desperdiça infraestrutura já consolidada e eleva o risco de atraso no cronograma.

### Opção 3: Microserviço independente para webhooks (Alternativa Plausível Não Adotada)

**Prós:**

- Permite deploy, escalabilidade e ciclo de vida completamente independentes do OMS.
- Isola totalmente o banco de dados e o domínio de entregas do banco transacional de pedidos.
- Facilita eventual adoção de tecnologias especializadas no futuro.

**Contras:**

- Inviabiliza o *Transactional Outbox* direto na mesma transação MySQL de `OrderService.changeStatus` (ADR-001), exigindo CDC ou broker distribuído.
- Multiplica custo operacional (novo pipeline CI/CD, observabilidade, autenticação entre serviços e contratos de sincronização) para um time pequeno.
- Incompatível com a restrição de prazo de três sprints.

## Consequências

### Positivas

- Alta coesão arquitetural no repositório e entrega acelerada sobre fundações já validadas em produção.
- Padronização clara dos códigos de erro com prefixo `WEBHOOK_` integrada nativamente ao `errorMiddleware`.
- Facilidade de estender a suíte de testes existente (`tests/setup.ts`) mantendo o mesmo modelo de execução e banco de dados.

### Negativas / Trade-offs

- A auditoria do código atual revelou três extensões pontuais indispensáveis para esse reuso funcionar sem divergências:
  - `NotFoundError` (`src/shared/errors/http-errors.ts`) hoje fixa o código `NOT_FOUND`, exigindo subclasses dedicadas de `AppError` (ou extensão da classe) para emitir códigos como `WEBHOOK_NOT_FOUND`.
  - `src/shared/logger/index.ts` fixa o identificador base de serviço para a API e não inclui secrets de webhook em `redactPaths`, requerendo ajuste para atender ao worker e aos requisitos de segurança do ADR-005.
  - `src/routes/index.ts` monta todas as rotas sob `/api/v1` e ainda não possui namespace `/admin`, exigindo definição explícita das rotas de gestão e replay no RFC/FDD.
- A ausência de vínculo entre `User` e `Customer` no modelo atual (`prisma/schema.prisma` e `src/middlewares/auth.middleware.ts`) obriga a passagem de `customer_id` no body ou path do CRUD de webhooks, deixando o isolamento de acesso entre clientes como ponto de atenção para evolução futura.

## Referências

- `src/app.ts` e `src/routes/index.ts`
- `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`
- `src/middlewares/error.middleware.ts` e `src/middlewares/auth.middleware.ts`
- `src/shared/logger/index.ts` e `src/middlewares/validate.middleware.ts`
- `TRANSCRICAO.md` (`[09:27] Bruno`, `[09:28] Bruno`, `[09:29] Larissa`, `[09:30] Larissa`, `[09:36] Larissa`)
