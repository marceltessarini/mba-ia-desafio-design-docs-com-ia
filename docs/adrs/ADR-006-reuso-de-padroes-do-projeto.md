# ADR-006: Reuso dos Padrões Existentes do Projeto

**Status:** Aceito
**Data:** 2026-12-10
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-backoff-e-dlq.md)
- [ADR-005: Autenticação HMAC-SHA256 e Secret por Endpoint](./ADR-005-hmac-sha256-e-secret-por-endpoint.md)

## Contexto

O repositório atual já segue uma organização modular clara em `src/modules/` (`auth`, `users`, `customers`, `products` e `orders`), estruturando cada domínio com `controller`, `service`, `repository`, `routes` e `schemas`. A codebase também já centraliza o tratamento de erros (`AppError`, subclasses específicas e `errorMiddleware`), a validação com Zod (`validate`), o logging estruturado com Pino (`logger` e `requestLogger`), a paginação (`paginated`) e o controle de acesso por JWT e perfil (`authenticate` e `requireRole`).

Para adicionar o módulo de webhooks (CRUD de configuração, histórico de entregas, replay administrativo de DLQ e lógica do worker) dentro da estimativa de três sprints, era necessário definir se o novo domínio seguiria integralmente essas convenções ou introduziria novos mecanismos próprios.

## Decisão

Adotar **reuso máximo dos padrões já existentes no repositório**, implementando o novo domínio em **`src/modules/webhooks/`** com a mesma estrutura modular dos demais módulos (`controller`, `service`, `repository`, `routes` e `schemas`, acrescida da lógica do worker em `webhook.worker.ts` ou `webhook.processor.ts`), montado em `src/app.ts` e `src/routes/index.ts`.

O módulo reutilizará integralmente:
- **Erros:** hierarquia baseada em `AppError` (`src/shared/errors/app-error.ts`) e tratamento centralizado pelo `errorMiddleware` (`src/middlewares/error.middleware.ts`), adotando o **prefixo `WEBHOOK_`** para todos os códigos de erro do módulo (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`), no mesmo padrão de `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION`.
- **Logging:** logger Pino já presente em `src/shared/logger/index.ts`, sem adicionar nova biblioteca de logging.
- **Validação e controle de acesso:** schemas Zod com `validate` (`src/middlewares/validate.middleware.ts`), autenticação JWT com `authenticate` no CRUD (recebendo `customer_id` no body ou path, pois o JWT atual não contém `customerId`) e `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`) no replay manual de DLQ.

## Alternativas Consideradas

- **Introduzir novas bibliotecas de logging ou mecanismos próprios de erro/estrutura para webhooks (descartada):** a reunião decidiu explicitamente não adicionar nada novo onde o projeto já possui `Pino`, `AppError`, `errorMiddleware`, schemas Zod e organização modular estabelecidos.

## Consequências

### Positivas

- Reaproveita o `errorMiddleware` centralizado (que já trata `AppError`, `ZodError` e erros do Prisma), o logger `Pino`, o middleware `validate` e o `requireRole` já existentes na aplicação.
- Mantém o módulo `src/modules/webhooks/` alinhado à organização e convenção de códigos de erro dos demais módulos do repositório.
- Evita adicionar novas dependências de logging ou tratamento de erros ao projeto.

### Negativas e Trade-offs

- **Adaptações pontuais necessárias no código compartilhado (identificadas na análise do repositório):**
  - `NotFoundError` em `src/shared/errors/http-errors.ts` hoje fixa o código `NOT_FOUND` sem parâmetro de código customizado; emitir `WEBHOOK_NOT_FOUND` exigirá criar subclasse específica de `AppError` (como `InvalidStatusTransitionError`) ou estender `NotFoundError`.
  - `src/shared/logger/index.ts` fixa o nome do serviço para a API e ainda não mascara secrets de webhook nem `X-Signature` em `redactPaths`, exigindo ajustes para suportar o worker e os requisitos de segurança (ADR-005).
  - `src/routes/index.ts` concentra todas as rotas sob `/api/v1` e ainda não possui namespace `/admin`, exigindo fechamento explícito das rotas no RFC/FDD.
- Como o modelo atual de autenticação (`src/middlewares/auth.middleware.ts` e `prisma/schema.prisma`) não vincula `User` a `Customer`, o CRUD de webhooks inicialmente aceita qualquer role autenticada informando `customer_id` no body ou path, deixando o endurecimento de autorização por cliente para etapa posterior.

## Referências

- **Código:** `src/app.ts`, `src/routes/index.ts`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts` (`authenticate`, `requireRole`), `src/middlewares/validate.middleware.ts` (`validate`), `src/shared/logger/index.ts`, `src/shared/http/response.ts` (`paginated`), `prisma/schema.prisma`.
- **Transcrição:** `[09:27] Bruno`, `[09:28] Bruno`, `[09:28] Diego`, `[09:29] Larissa`, `[09:29] Bruno`, `[09:30] Larissa`, `[09:32] Bruno`, `[09:32] Larissa`, `[09:36] Larissa`, `[09:36] Marcos`, `[09:37] Sofia`, `[09:46] Larissa`.

