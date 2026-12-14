# ADR-006: Reuso dos Padrões Existentes do Projeto

**Status:** Aceito
**Data:** 2026-12-14
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-backoff-e-dlq.md)
- [ADR-005: Autenticação HMAC-SHA256 e Secret por Endpoint](./ADR-005-hmac-sha256-e-secret-por-endpoint.md)

## Contexto

O repositório base já estabelece uma arquitetura modular consistente em `src/modules/` (separando rotas, controladores, serviços, repositórios e schemas) e centraliza componentes transversais maduros: hierarquia `AppError` (`src/shared/errors/app-error.ts`), tratamento de erros em `errorMiddleware` (`src/middlewares/error.middleware.ts`), validação com Zod (`src/middlewares/validate.middleware.ts`), autenticação e RBAC (`authenticate` e `requireRole` em `src/middlewares/auth.middleware.ts`) e logging estruturado com Pino (`src/shared/logger/index.ts`).

Para incorporar o domínio de webhooks sem fragmentar a base de código, era necessário decidir entre seguir integralmente esses padrões ou adotar mecanismos novos específicos para a feature.

## Decisão

Adotar **reuso máximo dos padrões já existentes no repositório**, estruturando o domínio de webhooks como mais um módulo em `src/modules/` seguindo a mesma organização dos demais domínios.

A feature reutilizará `AppError` com códigos de erro padronizados pelo **prefixo `WEBHOOK_`**, `errorMiddleware` centralizado, schemas Zod via `validate`, logger `Pino` (sem nova biblioteca de logging) e `authenticate`/`requireRole` (com qualquer role autenticada no CRUD de configuração nesta fase e `ADMIN` obrigatório no replay da DLQ).

## Alternativas Consideradas

- **Introduzir novas bibliotecas de logging ou mecanismos próprios de tratamento de erros e organização para webhooks (descartada):** a reunião decidiu explicitamente não introduzir nada novo onde a codebase já possui Pino, `AppError`, `errorMiddleware`, Zod e padrão modular consolidados.

## Consequências

### Positivas

- Reaproveita o tratamento centralizado de erros (`AppError`, Zod e Prisma), o logging com Pino, a validação e o controle de acesso já presentes na aplicação, mantendo consistência entre todos os módulos.
- Evita novas dependências de infraestrutura de aplicação para logging ou tratamento de erros.

### Negativas e Trade-offs

- Herda restrições atuais dos componentes compartilhados — em especial a ausência de vínculo entre `User` e `Customer` no modelo de autenticação vigente (`src/middlewares/auth.middleware.ts` e `prisma/schema.prisma`), o que leva o CRUD de webhooks a aceitar qualquer role autenticada nesta primeira fase, adiando o endurecimento de autorização por cliente.
- Reuso de utilitários compartilhados (erros, logger e roteamento) demandará ajustes pontuais de extensibilidade durante a implementação detalhada.
