# Contexto Inicial — Sistema de Webhooks de Notificação de Pedidos

> **Escopo do Diagnóstico:** Mapeamento técnico e arquitetural do repositório base (`order-management-api`) cruzado com `TRANSCRICAO.md`, sem alterações de código-fonte nem definição antecipada de ADRs/RFC/FDD/PRD.  
> **Data de geração:** `2026-12-09T11:15:04-03:00`

---

## 1. Mapa da Arquitetura Atual (Pontos de Gancho no Código)

### 1.1 Estrutura e Dados

- **Stack e Runtime (`package.json`, `tsconfig.json`, `docker-compose.yml`):**
  - Aplicação Node.js (`engines.node >= 20`, `"type": "module"`) em TypeScript `5.6.3` (`strict: true`, `noUncheckedIndexedAccess: true`), Express `4.21.1`, Prisma `@prisma/client` `5.22.0` sobre MySQL `8.0`, Zod `3.23.8`, `jsonwebtoken` `9.0.2`, `bcrypt` `5.1.1`, `uuid` `11.0.3` e `pino` `9.5.0`.
  - Não há biblioteca de cliente HTTP de terceiros instalada em `package.json` (Node `>=20` oferece `fetch` nativo). `pino-http` está em `package.json`, mas não é importado no código; o logging HTTP é manual via `src/middlewares/request-logger.middleware.ts`.
  - Scripts atuais em `package.json`: `dev` (`tsx watch --env-file=.env src/server.ts`), `build` (`tsc -p tsconfig.build.json`), `start` (`node --env-file=.env dist/server.js`), `db:migrate`, `db:reset`, `db:seed`, `test` (`vitest run`). Ainda **não** existe script `worker` nem `src/worker.ts`.

- **Organização Modular e Composição (`src/`):**
  - **Bootstrap HTTP (`src/server.ts`):** chama `buildApp({ prisma })`, escuta em `env.PORT` e implementa graceful shutdown para `SIGINT`/`SIGTERM` fechando o servidor HTTP e executando `prisma.$disconnect()`.
  - **Injeção de Dependências e Express (`src/app.ts`):** `buildControllers(prisma)` instancia manualmente repositories, services e controllers (`auth`, `users`, `customers`, `products`, `orders`). `buildApp({ prisma })` registra `express.json({ limit: '1mb' })`, `requestLogger`, `GET /health`, monta todas as rotas de negócio sob o prefixo **`/api/v1`** via `buildApiRouter(controllers)`, adiciona fallback 404 (`NotFoundError`) e finaliza com `errorMiddleware`.
  - **Roteamento raiz (`src/routes/index.ts`):** `buildApiRouter(controllers)` monta `/auth`, `/users`, `/customers`, `/products` e `/orders`. Não existe ainda router `/webhooks` nem namespace `/admin`.
  - **Padrão por domínio (`src/modules/<domínio>/`):** todos os módulos seguem estritamente a separação `<entidade>.routes.ts`, `<entidade>.controller.ts`, `<entidade>.service.ts`, `<entidade>.repository.ts` e `<entidade>.schemas.ts` (com exceção de `src/modules/auth/`, que reutiliza `UserRepository` e `UserService`, e `src/modules/orders/`, que adiciona `order.status.ts` para a máquina de estados).
  - **Configuração e Banco (`src/config/env.ts`, `src/config/database.ts`):**
    - `envSchema` (`src/config/env.ts`) valida via Zod `NODE_ENV`, `PORT` (default `3000`), `LOG_LEVEL` (default `'info'`), `DATABASE_URL` (obrigatória), `JWT_SECRET` (obrigatória, mín. 16 caracteres) e `JWT_EXPIRES_IN` (default `'8h'`), encerrando o processo (`process.exit(1)`) se inválido.
    - `src/config/database.ts` exporta `createPrismaClient()` e o singleton `prisma`.
  - **Paginação padronizada (`src/shared/http/response.ts`):** helper `paginated<T>(data, page, pageSize, total)` retornando `{ data, pagination: { page, pageSize, total, totalPages } }`.
  - **Testes (`vitest.config.ts`, `tests/setup.ts`):** suíte Vitest + Supertest rodando em `singleFork: true` com limpeza completa do banco em `beforeEach` (`tests/setup.ts:8-16`), apagando tabelas na ordem `orderStatusHistory` -> `orderItem` -> `order` -> `orderNumberSequence` -> `product` -> `customer` -> `user`.

- **Modelagem Relevante em `prisma/schema.prisma`:**
  - **Datasource:** MySQL (`DATABASE_URL` + `SHADOW_DATABASE_URL`).
  - **Enums existentes:**
    - `UserRole`: `ADMIN`, `OPERATOR` (`prisma/schema.prisma:11-14`).
    - `OrderStatus`: `PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED` (`prisma/schema.prisma:16-23`).
  - **Entidades principais e padrão de chaves:**
    - Todas as entidades de domínio usam chave primária UUID `String @id @default(uuid()) @db.Char(36)` (a única exceção técnica é `OrderNumberSequence` com `id Int @id @default(1)` em `prisma/schema.prisma:133-138`).
    - `User` (`users`): credenciais e `role` (`UserRole`); **não** possui `customerId` nem vínculo direto com `Customer`.
    - `Customer` (`customers`): `id`, `name`, `email` (`@unique`), `phone`, `document` (`@@index`), `address` (`Json`), relação `orders Order[]`. É a entidade âncora para associação de configurações de webhook.
    - `Order` (`orders`): `id`, `orderNumber` (`@unique`, `VarChar(20)`), `customerId`, `status` (`OrderStatus`, default `PENDING`), `subtotalCents`, `discountCents`, `totalCents`, `notes?`, `createdById`, `createdAt`, `updatedAt`. Índices em `customerId`, `status`, `createdAt`, `createdById`.
    - `OrderStatusHistory` (`order_status_history`): `id`, `orderId` (`onDelete: Cascade`), `fromStatus` (`OrderStatus?`), `toStatus` (`OrderStatus`), `changedAt`, `changedById`, `reason?` (`VarChar(500)`).
    - `Product` (`products`) e `OrderItem` (`order_items`): suportam o controle de `stockQuantity` durante transições de status.

### 1.2 Fluxo Crítico de Pedidos

- **Ponto de entrada HTTP (`src/modules/orders/order.routes.ts`, `src/modules/orders/order.controller.ts`):**
  - Todas as rotas de `/api/v1/orders` usam `router.use(authenticate)` (`src/modules/orders/order.routes.ts:14`), sem `requireRole` (acessíveis a `ADMIN` e `OPERATOR`).
  - A mudança de status ocorre em `PATCH /api/v1/orders/:id/status`, validada por `orderIdParamSchema` (`id: uuid`) e `updateOrderStatusSchema` (`{ toStatus: OrderStatus, reason?: string }`) em `src/modules/orders/order.schemas.ts`, delegando para `OrderController.changeStatus` -> `OrderService.changeStatus(req.params.id!, req.body, req.user.id)`.

- **Máquina de Estados e Regras de Estoque (`src/modules/orders/order.status.ts`):**
  - Transições válidas (`transitions`, `canTransition`):
    - `PENDING` -> `PAID` | `CANCELLED`
    - `PAID` -> `PROCESSING` | `CANCELLED`
    - `PROCESSING` -> `SHIPPED` | `CANCELLED`
    - `SHIPPED` -> `DELIVERED`
    - `DELIVERED` e `CANCELLED` -> estados terminais (`isTerminal`).
  - **Controle de estoque condicional:**
    - `shouldDebitStock(from, to)`: `true` **somente** em `PENDING -> PAID` (`STOCK_DEBIT_TRANSITION`).
    - `shouldReplenishStock(from, to)`: `true` **somente** em `PAID -> CANCELLED` ou `PROCESSING -> CANCELLED`.

- **Execução Transacional em `OrderService.changeStatus` (`src/modules/orders/order.service.ts:126-179`):**
  - `OrderService` recebe `(orderRepository, prisma)` via construtor (`src/app.ts:43`).
  - Todo o método `changeStatus` executa dentro de `this.prisma.$transaction(async (tx) => { ... })` (usando nível de isolamento padrão do MySQL/Prisma, sem `SELECT ... FOR UPDATE` explícito):
    1. Carrega o pedido com `items` (`tx.order.findUnique`). Se ausente, lança `NotFoundError('Order')`.
    2. Valida idempotência/transição: se `from === to`, lança `ConflictError` (`INVALID_STATUS_TRANSITION`); se `!canTransition(from, to)`, lança `InvalidStatusTransitionError(from, to)`.
    3. Executa `debitStock(tx, order.items)` (verifica estoque e aplica `{ decrement }` em loop, lançando `InsufficientStockError` com lista `unavailable` se faltar) ou `replenishStock(tx, order.items)` (`{ increment }` em loop).
    4. Atualiza `tx.order.update({ where: { id }, data: { status: to } })`.
    5. Insere auditoria em `tx.orderStatusHistory.create({ orderId, fromStatus, toStatus, changedById, reason })`.
    6. **Ponto de gancho exato para o Outbox:** imediatamente após os passos 4 e 5 (ainda dentro do mesmo `tx`), é onde a chamada proposta `publishWebhookEvent(tx, order, from, to)` deve ocorrer para garantir atomicidade (commit ou rollback conjunto).
    7. Recarrega e retorna `OrderWithRelations`.
  - **Observação sobre `OrderService.create` (`src/modules/orders/order.service.ts:50-124`):** a criação de pedido também ocorre em `this.prisma.$transaction` e grava o primeiro registro em `orderStatusHistory` (`fromStatus: null`, `toStatus: OrderStatus.PENDING`, `reason: 'order created'`). Esse fluxo não foi abordado na transcrição como gatilho de webhook (registrado em Questões em Aberto).
  - **Observação sobre `OrderService.delete` (`src/modules/orders/order.service.ts:181-192`):** permite exclusão física do pedido se `status` for `PENDING` ou `CANCELLED` (senão lança `ConflictError` `INVALID_ORDER_STATE_FOR_DELETE`).

### 1.3 Padrões Transversais Reutilizáveis

- **Hierarquia e Códigos de Erro (`src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/shared/errors/index.ts`):**
  - Classe base `AppError(message, statusCode, errorCode, details?)`.
  - Subclasses HTTP genéricas: `BadRequestError` (400, `code` customizável, default `BAD_REQUEST`), `ValidationError` (400, fixo `VALIDATION_ERROR`), `UnauthorizedError` (401, fixo `UNAUTHORIZED`), `ForbiddenError` (403, fixo `FORBIDDEN`), `NotFoundError` (404, fixo `NOT_FOUND`), `ConflictError` (409, `code` customizável, default `CONFLICT`), `UnprocessableEntityError` (422, `code` customizável, default `UNPROCESSABLE_ENTITY`).
  - Subclasses de domínio: `InvalidStatusTransitionError` (estende `ConflictError`, `INVALID_STATUS_TRANSITION`), `InsufficientStockError` (estende `UnprocessableEntityError`, `INSUFFICIENT_STOCK`).
  - Códigos de domínio em `UPPER_SNAKE_CASE` já usados nos services: `EMAIL_ALREADY_USED`, `SKU_ALREADY_USED`, `INACTIVE_PRODUCT`, `INVALID_ORDER_STATE_FOR_DELETE`.
  - **Divergência técnica observada:** `NotFoundError` (`src/shared/errors/http-errors.ts:27-31`) **não** aceita `code` customizado (sempre emite `'NOT_FOUND'`), e `validate` (`src/middlewares/validate.middleware.ts:26-32`) sempre converte `ZodError` em `ValidationError` com código fixo `'VALIDATION_ERROR'`. Para emitir códigos com prefixo `WEBHOOK_` (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`), será preciso criar subclasses próprias de `AppError` (ou estender `NotFoundError`) e/ou tratar validações de domínio com códigos específicos.

- **Middleware de Erro Centralizado (`src/middlewares/error.middleware.ts`):**
  - Envelope padronizado `{ error: { code, message, details? } }`.
  - Trata automaticamente `AppError`, `ZodError` (400 `VALIDATION_ERROR`), `Prisma.PrismaClientKnownRequestError` (`P2002` -> 409 `CONFLICT`, `P2025` -> 404 `NOT_FOUND`) e erros não tratados (500 `INTERNAL_SERVER_ERROR` com `logger.error`).

- **Validação de Entrada (`src/middlewares/validate.middleware.ts`):**
  - Middleware `validate({ body?, query?, params? })` usando schemas Zod, reatribuindo `req.body`, `req.params` e fazendo `Object.assign(req.query, parsedQuery)`.

- **Autenticação e Controle de Acesso (`src/middlewares/auth.middleware.ts`, `src/modules/auth/auth.service.ts`):**
  - `authenticate`: valida header `Authorization: Bearer <token>` via `jwt.verify(token, env.JWT_SECRET)` com payload `{ sub, email, role }` e popula `req.user: AuthUser` (`{ id, email, role: 'ADMIN' | 'OPERATOR' }`).
  - `requireRole(...roles)`: verifica `req.user` (401 se ausente) e `roles.includes(req.user.role)` (403 `ForbiddenError('Insufficient permissions')`). Já em uso em `src/modules/users/user.routes.ts:15` (`requireRole('ADMIN')`).

- **Logger Estruturado Pino (`src/shared/logger/index.ts`, `src/middlewares/request-logger.middleware.ts`):**
  - `createLogger()` e singleton `logger` com `timestamp: pino.stdTimeFunctions.isoTime`, `base: { service: 'order-management-api', env: env.NODE_ENV }` e `pino-pretty` apenas em `development`.
  - `redactPaths` atual censura: `req.headers.authorization`, `req.headers.cookie`, `*.password`, `*.passwordHash`, `*.token`, `*.accessToken`.
  - **Ponto de atenção de segurança:** `redactPaths` **não** inclui campos de segredo de webhook (ex.: `*.secret`, `*.previousSecret`, `x-signature`), e `base.service` está fixo como `'order-management-api'` (relevante para diferenciar logs do processo `src/worker.ts`).
  - `requestLogger` gera/propaga `X-Request-Id` (`req.id`) e loga `http_request` com `userId: req.user?.id` no `res.on('finish')`.

---

## 2. Síntese da Reunião (`TRANSCRICAO.md`) — O que Entra vs. O que Não Entra

### 2.1 Problema de Negócio e Metas

- **Dor motivadora (`[09:00] Marcos`):** Três clientes B2B — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — solicitaram formalmente notificações em tempo real quando o status de seus pedidos mudar. Atualmente realizam polling periódico em `GET /orders`, tornando a integração lenta e custosa.
- **Risco comercial e prazo (`[09:00] Marcos`, `[09:45] Marcos`, `[09:46]-[09:47] Larissa`, `[09:46] Sofia`):**
  - A Atlas Comercial sinalizou risco de migração para concorrente caso a entrega não ocorra até o fim do trimestre (prazo desejado: **fim de novembro**).
  - Estimativa acordada: **3 sprints**, incluindo reserva obrigatória de pelo menos **2 dias úteis** para revisão de segurança pela Sofia (HMAC e geração de secret) antes do deploy.
- **SLA / Latência aceitável (`[09:02] Marcos`, `[09:09] Diego`, `[09:10] Marcos`, `[09:10] Larissa`):**
  - Para os clientes, qualquer entrega **abaixo de 10 segundos** atende ao requisito de "tempo real".
  - O polling de **2 segundos** no worker foi aceito formalmente (latência mínima de até 2s no pior caso do ciclo de polling).

### 2.2 Decisões Técnicas Fechadas

1. **Escopo de direção:** Apenas **outbound webhooks** (da plataforma para os clientes) (`[09:02] Marcos`, `[09:03] Sofia`).
2. **Padrão Transactional Outbox no MySQL existente:** Inserir eventos numa tabela `webhook_outbox` dentro da **mesma transação SQL/Prisma** de `OrderService.changeStatus`, garantindo consistência atômica (commit ou rollback conjunto) (`[09:06] Diego`, `[09:08] Larissa`, `[09:40] Bruno`, `[09:41] Diego`).
3. **Ponto de acoplamento no código de pedidos:** Criar função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` recebendo o `tx` da transação ativa do Prisma, invocada por `OrderService.changeStatus` sem injetar o repository inteiro de webhooks (`[09:41] Bruno`, `[09:41] Diego`).
4. **Identificadores e snapshot na Outbox:** Chave primária em **UUID** seguindo o padrão do projeto (`[09:51] Larissa`) e **payload já renderizado como snapshot** no momento da inserção na outbox, preservando o estado exato da mudança de status (`[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`).
5. **Indexação e estados na Outbox:** Tabela com índices no campo de status (`pendente`, `processando`, `falhou`, `entregue`) e em `created_at` (`[09:08] Diego`).
6. **Filtro de eventos na inserção:** Cada endpoint de webhook configura a lista de `OrderStatus` que deseja assinar; a filtragem ocorre **na inserção da outbox** (se nenhum webhook do customer assina o status, nada é inserido) (`[09:33] Marcos`, `[09:34] Bruno`, `[09:34] Diego`).
7. **Worker em processo separado com polling de 2s:** Entry-point dedicado `src/worker.ts` com script `npm run worker` e lógica no módulo (`src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`), conectando no mesmo MySQL (`DATABASE_URL`) com instância separada de `PrismaClient`, fazendo polling a cada 2 segundos em batches pequenos (`[09:08]-[09:11] Diego/Larissa`, `[09:28] Bruno`, `[09:30] Bruno`).
8. **Ordenação (limitação conhecida):** Operação `single-worker` oferecendo ordenação implícita por `order_id` (via `created_at` da outbox), sem garantia de ordenação global (`[09:12] Diego`, `[09:13] Larissa`).
9. **Semântica de entrega e idempotência:** Garantia **`at-least-once`**, enviando UUID único no header `X-Event-Id` (gerado na entrada da outbox) para deduplicação do lado do cliente (`[09:24]-[09:25] Diego`, `[09:26] Larissa`).
10. **Timeout HTTP do worker:** **10 segundos** por tentativa de entrega; respostas que excedam 10s são tratadas como falha e agendadas para retry (`[09:42] Sofia`, `[09:42] Diego`).
11. **Política de Retry e Backoff Exponencial:** **5 tentativas** com progressão **`1m / 5m / 30m / 2h / 12h`** (~15 horas de janela total) (`[09:15]-[09:17] Diego`, `[09:17] Larissa`).
12. **Dead Letter Queue (DLQ) e Replay Manual:** Tabela separada `webhook_dead_letter` armazenando payload, motivo da falha e timestamp (`[09:18] Diego`), com reprocessamento manual via endpoint admin `POST /admin/webhooks/dead-letter/:id/replay` que recoloca o evento na outbox como pendente (`[09:18] Diego`, `[09:35] Diego`).
13. **Segurança — Assinatura e Gestão de Secrets:**
    - Assinatura **`HMAC-SHA256`** sobre o corpo do request enviada no header `X-Signature` (`[09:20] Sofia`, `[09:22] Sofia`).
    - **Secret única por endpoint** de webhook, gerada pelo sistema e devolvida na criação (`[09:21] Sofia`, `[09:31] Marcos`).
    - **Rotação de secret via API** com **grace period de 24 horas** (secret antiga e nova válidas em paralelo durante a janela) (`[09:21]-[09:22] Sofia`).
14. **Segurança — Transporte e Tamanho de Payload:**
    - **TLS obrigatório (`https://`)**, validado via Zod (rejeitar `http://` com erro de validação) (`[09:23] Sofia`).
    - **Limite máximo de payload de 64KB**, retornando/registrando erro caso ultrapasse (sem truncar) (`[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`).
15. **Contrato base de Headers e Payload:**
    - Headers obrigatórios no envio: `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` (`[09:44] Diego`, `[09:44] Sofia`, `[09:45] Diego`).
    - Payload JSON enxuto **sem `items`** (incluindo `event_id`, `event_type` como `"order.status_changed"`, timestamp ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos como `total_cents`) (`[09:43] Diego`, `[09:44] Bruno`).
16. **Endpoints Funcionais e Controle de Acesso:**
    - CRUD de configuração de webhooks autenticado via JWT existente (`POST`, `PATCH`, `DELETE`, `GET` por customer + endpoint de rotação de secret), com `customer_id` passado explicitamente no body ou path (não extraído do JWT), acessível a qualquer role autenticada por enquanto (`[09:21] Sofia`, `[09:31]-[09:33] Marcos/Bruno/Larissa`, `[09:36]-[09:37] Marcos/Sofia`).
    - Histórico de entregas: `GET /webhooks/:id/deliveries` retornando os últimos 100 envios (sucesso/falha, payload, response, tempo de resposta) (`[09:34] Marcos`).
    - Replay de DLQ: `POST /admin/webhooks/dead-letter/:id/replay` exigindo role **`ADMIN`** via `requireRole` existente e registrando log de auditoria de quem executou o replay (`[09:35]-[09:36] Diego/Larissa/Sofia`).
17. **Reuso Arquitetural e Convenções de Código:** Novo módulo em `src/modules/webhooks` seguindo o padrão `controller / service / repository / routes / schemas`, reutilizando `AppError`, `Pino`, `errorMiddleware`, `Zod`, `authenticate`, `requireRole` e adotando prefixo **`WEBHOOK_`** nos códigos de erro do módulo (`[09:27]-[09:30] Bruno/Larissa`).

### 2.3 Questões em Aberto

1. **Convenção de URLs e posição do `customer_id` no CRUD (`[09:32] Larissa`):** Ficou em aberto se `customer_id` será passado no **body** ou no **path** (ex.: `/api/v1/customers/:customerId/webhooks` vs. `/api/v1/webhooks`), bem como a confirmação de que todas as novas rotas (incluindo `/admin/webhooks/...` e `/webhooks/...`) ficarão sob o prefixo `/api/v1` existente em `src/app.ts:67`.
2. **Gatilho na criação de pedidos (`PENDING`) vs. apenas `changeStatus` (`[09:40] Bruno`):** A integração foi especificada em `OrderService.changeStatus`, mas `OrderService.create` (`src/modules/orders/order.service.ts:95-114`) também cria registro inicial em `order_status_history` (`null -> PENDING`). Falta confirmar se criação de pedido deve disparar webhook ou apenas transições em `changeStatus`.
3. **Lista exaustiva de campos e convenção de case do payload JSON (`[09:43] Diego`):** Diego citou *"campos básicos da order tipo total_cents"* usando nomes em `snake_case`, enquanto a API atual expõe modelos Prisma em `camelCase` (`subtotalCents`, `discountCents`, `totalCents`, `notes`). Falta fechar o schema exato do payload (quais campos entram e se inclui `reason`).
4. **Especificação detalhada da assinatura HMAC e grace period de 24h (`[09:20]-[09:22] Sofia`, `[09:44] Diego`):** Não foi definido: (a) formato/encoding de `X-Signature` (ex.: `sha256=<hex>` vs. `<hex>` puro vs. base64); (b) se `X-Timestamp` entra na string assinada pelo HMAC ou apenas o raw body; (c) como o worker assina entregas durante as 24h de rotação (ex.: enviar dupla assinatura no header para compatibilidade simultânea com secret antiga e nova).
5. **Armazenamento seguro da secret no banco e contrato do endpoint de rotação (`[09:21] Bruno`, `[09:21] Sofia`, `[09:46] Sofia`):** Como o worker precisa da secret para gerar o HMAC em cada envio (não podendo usar hash irreversível como `bcrypt`), falta definir se a secret será criptografada em repouso (ex.: AES-256-GCM com chave mestra em env) e qual o método/path exato do endpoint de rotação.
6. **Política de retry por código de status HTTP (`[09:15] Diego`, `[09:42] Diego`):** Falta definir quais códigos HTTP contam como sucesso (ex.: qualquer `2xx`), se redirecionamentos `3xx` são seguidos ou tratados como erro (relevante para SSRF), e se erros `4xx` definitivos (ex.: `400`, `404`, `410`) entram na fila de 5 retries ou vão direto para a DLQ.
7. **Tamanho do batch de polling e recuperação de eventos presos em `processando` (`[09:08] Diego`, `[09:09] Diego`):** Foi citado *"batch pequeno"* e status `processando`, sem definir o tamanho do lote nem o mecanismo de timeout/recuperação (stuck job recovery) caso o processo do worker sofra crash no meio do processamento.
8. **Cardinalidade Outbox × Múltiplos Webhooks por Cliente (`[09:21] Sofia`, `[09:44] Sofia`):** Um mesmo cliente pode ter vários endpoints de webhook cadastrados. Não foi fechado se cada transição gera 1 linha na `webhook_outbox` **por webhook elegível** (com retry/DLQ independentes e `X-Event-Id` próprio) ou 1 evento lógico que gera N entregas, nem se existe limite máximo de webhooks por cliente.
9. **Modelagem, truncamento e retenção de `GET /webhooks/:id/deliveries` (`[09:34] Marcos`, `[09:08] Diego`):** Falta definir se o histórico de entregas (últimas 100, com `payload`, `response` e tempo de resposta) será persistido em tabela própria (`webhook_deliveries`, registrando cada tentativa de retry) ou lido da outbox/DLQ, qual limite de tamanho para o body de `response` armazenado, e qual política de retenção/limpeza será adotada posteriormente (Diego mencionou *"30 dias ou assim"* sem fechar).
10. **Isolamento multi-tenant no CRUD de webhooks (`[09:32] Marcos`, `[09:32] Bruno`, `[09:37] Sofia`):** Como `User` não possui vínculo com `Customer` em `prisma/schema.prisma` e qualquer role autenticada pode operar o CRUD por enquanto, falta validar se há necessidade imediata de algum controle para evitar que um operador visualize/edite webhooks de outro cliente B2B.
11. **Aplicabilidade do erro `WEBHOOK_SECRET_REQUIRED` (`[09:28] Bruno` vs. `[09:31] Marcos`):** Bruno exemplificou `WEBHOOK_SECRET_REQUIRED`, mas Marcos definiu que a secret é **gerada pelo sistema** na criação. Falta confirmar em qual operação esse código de erro faria sentido (ou descartá-lo).
12. **Formato de auditoria do replay de DLQ (`[09:36] Sofia`):** Falta definir se log estruturado via Pino (com `userId`, `deadLetterId`, timestamp) satisfaz a exigência de auditoria ou se requer persistência em banco (ex.: `replayedById`, `replayedAt`).
13. **Rate limiting de saída por cliente (`[09:38] Diego`, `[09:39] Larissa`):** Explicitamente registrado como ponto em aberto (*"observar e decidir depois"*), sem critério ou limiar definido de quando acionar a implementação.
14. **Integridade referencial quando um pedido em `CANCELLED` é deletado (`src/modules/orders/order.service.ts:181-192`):** `OrderService.delete` permite exclusão física de pedidos `CANCELLED`. Falta definir o comportamento da FK (se houver) de `webhook_outbox`/`webhook_dead_letter` para `orders` (ex.: `onDelete: SetNull` ou sem FK rígida) para não perder eventos de cancelamento pendentes/em DLQ.

### 2.4 Fora de Escopo (Descartados ou Adiados)

| Item | Classificação | Origem (Transcrição) | Justificativa Dada na Reunião |
| :--- | :--- | :--- | :--- |
| **Webhooks inbound (clientes enviando eventos para a plataforma)** | Descartado | `[09:02] Sofia`, `[09:02] Marcos`, `[09:03] Sofia` | Clientes querem apenas receber notificações, não enviar. |
| **Disparo HTTP síncrono dentro de `OrderService.changeStatus`** | Descartado | `[09:03] Larissa`, `[09:04] Bruno`, `[09:06] Diego` | Transação já é pesada; cliente lento travaria outros pedidos e falha externa não pode causar rollback do status. |
| **Infraestrutura de fila/broker externo (ex.: Redis Streams / Redis Cluster)** | Descartado | `[09:07] Larissa`, `[09:07] Diego` | Exigiria subir nova infra; overengineering para um time pequeno quando Outbox no MySQL existente resolve. |
| **Arquivamento/expurgo automático da outbox (ex.: após 30 dias)** | Fora de escopo desta feature | `[09:08] Diego` | Explicitamente declarado fora do escopo desta feature. |
| **Reatividade via Triggers ou NOTIFY/LISTEN no MySQL** | Descartado | `[09:09] Bruno`, `[09:09] Diego` | MySQL não tem `NOTIFY/LISTEN` nativo e trigger não notifica processo externo sem improvisos; polling de 2s atende SLA `< 10s`. |
| **Worker embutido no mesmo processo da API (`src/server.ts`)** | Descartado | `[09:11] Diego`, `[09:11] Larissa` | Reinício da API derrubaria o worker; deve rodar em processo separado. |
| **Ordenação global e escalonamento multi-worker (particionamento / lock pessimista)** | Adiado (limitação conhecida) | `[09:12]-[09:13] Diego`, `[09:13] Larissa`, `[09:14] Marcos` | Clientes não pediram ordering global; escalar para múltiplos workers é problema futuro. |
| **Retry indefinido ou retry agressivo de apenas 3 tentativas** | Descartado | `[09:15]-[09:16] Diego`, `[09:16] Bruno` | Indefinido deixa eventos pendurados para sempre; 3 tentativas (~30 min) não cobrem janelas de manutenção planejada de ~2h. |
| **Garantia `exactly-once`** | Descartado | `[09:24]-[09:25] Diego`, `[09:26] Larissa` | Exigiria coordenação complexa nos dois lados; `at-least-once` + `X-Event-Id` é padrão de mercado. |
| **Secret global única da plataforma** | Descartado | `[09:21] Sofia` | Vazamento de uma secret comprometeria todos os clientes; cada endpoint precisa de secret própria. |
| **Truncamento de payloads maiores que 64KB** | Descartado | `[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa` | Se ultrapassar 64KB há anomalia; deve falhar com erro, não truncar. |
| **Incluir `items` do pedido no payload do webhook** | Descartado | `[09:43] Diego`, `[09:44] Bruno` | Evitar inflar o payload; cliente consulta `GET /orders/:id` se precisar de detalhes. |
| **Fallback por e-mail quando webhook falhar repetidamente** | Adiado (próxima fase) | `[09:37] Marcos`, `[09:37] Larissa`, `[09:38] Marcos`, `[09:48] Larissa` | Avaliar apenas na próxima fase, após medir impacto. |
| **Rate limiting de envio (saída) para clientes** | Adiado (observar depois) | `[09:38] Diego`, `[09:39] Larissa`, `[09:48] Larissa` | Observar comportamento em produção e implementar somente se virar problema. |
| **Dashboard / painel visual de webhooks para clientes** | Fora de escopo | `[09:39] Marcos`, `[09:40] Larissa`, `[09:48] Larissa` | Escopo restrito a endpoints REST; painel visual é projeto separado do time de frontend. |
| **Endurecimento de roles no CRUD de configuração de webhooks** | Adiado | `[09:36] Marcos`, `[09:37] Sofia` | Por enquanto qualquer role autenticada pode operar o CRUD; endurecer depois. |
| **ID auto-incremental na outbox** | Descartado | `[09:51] Diego`, `[09:51] Larissa` | Manter padrão UUID do projeto. |
| **Renderização tardia (lazy) do payload pelo worker** | Descartado | `[09:51] Bruno`, `[09:52] Larissa`, `[09:52] Diego` | Alterações posteriores no pedido tornariam o payload inconsistente; usar snapshot na inserção. |

---

## 3. Matriz de Endereçamento (Cruzamento Código × Transcrição)

| Demanda da Feature | Origem (Transcrição) | Componente / Arquivo Real no Código | Ação (Estender / Reutilizar / Criar) | Risco Técnico Imediato |
| :--- | :--- | :--- | :--- | :--- |
| **Modelagem de webhooks, outbox, DLQ e histórico de entregas no MySQL (UUIDs e índices em `status` e `created_at`)** | `[09:06]` `[09:08]` `[09:18]` `[09:51]` Diego; `[09:21]` Bruno; `[09:34]` Marcos; `[09:51]` Larissa | `prisma/schema.prisma`, `prisma/migrations/` | **Estender** (`prisma/schema.prisma`) e **Criar** (nova migration) | Definir FKs com `Customer`/`Order` sem quebrar `OrderService.delete` (`src/modules/orders/order.service.ts:181-192`) em pedidos `CANCELLED`, nem os `deleteMany()` em `tests/setup.ts:8-16`. |
| **Enfileiramento atômico na Outbox com snapshot do payload, filtro por status e limite de 64KB** | `[09:06]` `[09:41]` `[09:43]` `[09:52]` Diego; `[09:34]` `[09:40]` `[09:41]` Bruno; `[09:23]` Sofia; `[09:24]` `[09:52]` Larissa | `src/modules/orders/order.service.ts` (`changeStatus`), `src/modules/webhooks/` | **Estender** (`OrderService.changeStatus`) e **Criar** (`publishWebhookEvent(tx, order, fromStatus, toStatus)`) | Transação `this.prisma.$transaction` em `order.service.ts:131` já executa leitura, débito/estorno de estoque e histórico; queries extras por webhook elevam tempo de lock. Se payload `> 64KB` lançar erro dentro do `tx`, fará rollback da mudança de status do pedido. |
| **Módulo de Webhooks (CRUD de endpoints, validação HTTPS via Zod, rotação de secret com grace period 24h e histórico de entregas)** | `[09:21]` `[09:23]` Sofia; `[09:27]` `[09:33]` Bruno; `[09:31]` `[09:34]` Marcos; `[09:30]` `[09:32]` Larissa | `src/modules/webhooks/` (`routes`, `controller`, `service`, `repository`, `schemas`), `src/app.ts`, `src/routes/index.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/http/response.ts` | **Criar** (módulo `src/modules/webhooks/`), **Estender** (`src/app.ts`, `src/routes/index.ts`), **Reutilizar** (`validate`, `paginated`) | Inexistência de vínculo `User -> Customer` em `prisma/schema.prisma` impede isolamento multi-tenant nativo; validação de URL apenas por `https://` não protege contra SSRF (IPs internos/loopback) sem mitigação adicional. |
| **Autenticação JWT no CRUD e autorização `ADMIN` com auditoria no replay de DLQ** | `[09:18]` `[09:35]` Diego; `[09:32]` `[09:36]` Larissa; `[09:36]` `[09:37]` Sofia | `src/middlewares/auth.middleware.ts` (`authenticate`, `requireRole`), `src/routes/index.ts`, `src/modules/users/user.routes.ts` (referência de uso) | **Reutilizar** (`authenticate`, `requireRole('ADMIN')`) e **Estender** (`src/routes/index.ts` para rota `/admin/webhooks/...`) | Necessidade de alinhar se a rota de replay será `/api/v1/admin/webhooks/dead-letter/:id/replay` (seguindo `src/app.ts:67`) e definir se auditoria de replay exige persistência em banco além de log Pino. |
| **Processo Worker separado (polling 2s, HTTP timeout 10s, HMAC-SHA256, headers, backoff 5x e DLQ)** | `[09:09]` `[09:11]` `[09:15]-[09:18]` `[09:24]-[09:25]` `[09:42]` `[09:44]` Diego; `[09:11]` Larissa; `[09:20]` `[09:44]` Sofia; `[09:28]` `[09:30]` Bruno | `src/worker.ts`, `src/modules/webhooks/webhook.worker.ts` (ou `webhook.processor.ts`), `package.json`, `src/config/database.ts`, `src/config/env.ts`, `src/server.ts` (referência de graceful shutdown) | **Criar** (`src/worker.ts`, processor/dispatcher), **Estender** (`package.json`, possivelmente `src/config/env.ts`), **Reutilizar** (`createPrismaClient`) | `src/config/database.ts` e `src/shared/logger/index.ts` importam `src/config/env.ts`, exigindo `JWT_SECRET` no ambiente do worker. Falta mecanismo de recuperação para eventos presos em `processando` em caso de crash/kill e proteção contra múltiplas instâncias acidentais do worker (perda da ordenação single-worker). |
| **Geração, armazenamento e assinatura HMAC-SHA256 com secret única e rotação 24h** | `[09:20]-[09:22]` `[09:46]` Sofia; `[09:31]` Marcos | `src/modules/webhooks/` (serviço/helper de criptografia e assinatura) | **Criar** (utilitário HMAC/secret usando `node:crypto`) | Armazenar secret em texto puro no MySQL expõe credenciais em caso de vazamento de banco; falta definir criptografia em repouso e formato exato do header `X-Signature` durante a janela de 24h de rotação. |
| **Tratamento padronizado de erros com prefixo `WEBHOOK_`** | `[09:28]` Bruno; `[09:29]` `[09:30]` Larissa | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/validate.middleware.ts` | **Reutilizar** (`AppError`, `errorMiddleware`) e **Criar/Estender** (erros de domínio `WEBHOOK_*`) | `NotFoundError` (`http-errors.ts:27-31`) fixa o código em `'NOT_FOUND'` e `validate.middleware.ts:31` fixa Zod em `'VALIDATION_ERROR'`; emitir `WEBHOOK_NOT_FOUND` ou `WEBHOOK_INVALID_URL` exige classes/tratamento próprios em vez de reuso direto sem adaptação. |
| **Logging estruturado e prevenção de vazamento de segredos** | `[09:22]` Diego; `[09:29]` Bruno; `[09:36]` Sofia | `src/shared/logger/index.ts`, `src/middlewares/request-logger.middleware.ts` | **Reutilizar** e **Estender** (`redactPaths` e suporte a `service` name no worker) | `redactPaths` em `src/shared/logger/index.ts:4-11` **não** mascara `*.secret`, `*.previousSecret` nem `x-signature`, criando risco direto de vazamento de secret em logs (cenário explicitamente alertado em `[09:22] Diego`). |
| **Testes automatizados ponta a ponta e isolamento de banco** | `[09:46]` Larissa | `tests/setup.ts`, `tests/helpers/factories.ts`, `tests/orders.test.ts`, `tests/webhooks.test.ts` (novo) | **Estender** (`tests/setup.ts`, `tests/helpers/factories.ts`) e **Criar** (testes de webhooks e integração com `orders`) | `tests/setup.ts:8-16` não limpa as futuras tabelas de webhook; sem atualizar a ordem de `deleteMany()`, os testes existentes podem falhar por violação de FK ao deletar `orders`/`customers`. |
