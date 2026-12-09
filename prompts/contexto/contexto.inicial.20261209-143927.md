# Contexto Inicial — Sistema de Webhooks de Notificação de Pedidos

> **Escopo do documento:** Diagnóstico técnico somente leitura baseado no estado atual do repositório (`order-management-api`) cruzado com `TRANSCRICAO.md`. Não altera código nem substitui artefatos futuros (PRD, RFC, FDD, ADRs ou Tracker).

## 1. Mapa da Arquitetura Atual (Pontos de Gancho no Código)

### Estrutura e Dados

A aplicação é uma API REST em Node.js (`>=20`, ESM `"type": "module"`), TypeScript (`strict: true`, `noUncheckedIndexedAccess: true`), Express `4.21.1`, Zod `3.23.8`, MySQL `8.0` (`docker-compose.yml`) e Prisma `5.22.0` (`package.json`, `tsconfig.json`, `prisma/schema.prisma`).

- **Bootstrap e injeção de dependências manual:**
  - `src/server.ts` inicializa a aplicação via `buildApp({ prisma })`, sobe o servidor HTTP em `env.PORT`, registra logs de ciclo de vida e trata `SIGINT`/`SIGTERM` com `server.close(...)` e `prisma.$disconnect()`.
  - `src/app.ts` compõe manualmente repositórios, serviços e controladores em `buildControllers(prisma)` (L26-53) e configura o Express em `buildApp(deps)` (L55-76): desabilita `x-powered-by`, aplica `express.json({ limit: '1mb' })`, registra `requestLogger`, expõe `GET /health`, monta o roteador da API em **`/api/v1`** via `buildApiRouter(controllers)`, trata rotas inexistentes com `NotFoundError` e finaliza com `errorMiddleware`.
  - `src/routes/index.ts` agrupa os sub-roteadores de domínio em `/auth`, `/users`, `/customers`, `/products` e `/orders`.
- **Configuração e banco de dados:**
  - `src/config/env.ts` valida variáveis de ambiente com Zod no carregamento do módulo (`NODE_ENV`, `PORT`, `LOG_LEVEL`, `DATABASE_URL`, `JWT_SECRET` com mínimo de 16 caracteres e `JWT_EXPIRES_IN`), encerrando o processo com `process.exit(1)` em caso de falha.
  - `src/config/database.ts` exporta `createPrismaClient()` e o singleton `prisma`.
- **Organização modular (`src/modules/`):**
  - Módulos existentes: `auth`, `users`, `customers`, `products` e `orders`.
  - Cada módulo de domínio segue a divisão `*.routes.ts`, `*.controller.ts`, `*.service.ts`, `*.repository.ts` e `*.schemas.ts` (com exceção de `auth`, que reutiliza `UserRepository`/`UserService`, e `orders`, que adiciona `order.status.ts`).
  - Paginação padronizada via `paginated()` e `PaginatedResponse<T>` em `src/shared/http/response.ts`.
  - Validação HTTP centralizada via middleware `validate({ body, query, params })` em `src/middlewares/validate.middleware.ts`.
- **Modelagem relevante em `prisma/schema.prisma`:**
  - **Datasource:** MySQL (`DATABASE_URL` e `SHADOW_DATABASE_URL`).
  - **Padrão de chaves primárias:** Todos os modelos de domínio usam `String @id @default(uuid()) @db.Char(36)` (apenas `OrderNumberSequence` usa `Int @id @default(1)`).
  - **Enums:**
    - `UserRole`: `ADMIN`, `OPERATOR` (L11-14).
    - `OrderStatus`: `PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED` (L16-23).
  - **Modelos principais para a feature:**
    - `User` (`users`, L25-38): operadores e admins autenticáveis (`id`, `email`, `passwordHash`, `name`, `role`). **Não possui vínculo/FK com `Customer`.**
    - `Customer` (`customers`, L40-54): clientes B2B (`id`, `name`, `email`, `phone`, `document`, `address`, relação `orders`). Será o ponto de ancoragem da configuração de webhooks por cliente.
    - `Order` (`orders`, L74-97): `id`, `orderNumber` (`VarChar(20)` único), `customerId` (indexado), `status` (`OrderStatus`, default `PENDING`, indexado), `subtotalCents`, `discountCents`, `totalCents`, `notes`, `createdById`, `createdAt`, `updatedAt`, relações `customer`, `createdBy`, `items` e `history`.
    - `OrderItem` (`order_items`, L99-114) e `Product` (`products`, L56-72, com `stockQuantity`).
    - `OrderStatusHistory` (`order_status_history`, L116-131): `id`, `orderId`, `fromStatus?`, `toStatus`, `changedAt`, `changedById`, `reason?` (`onDelete: Cascade` a partir de `Order`).
- **Infraestrutura de testes (`tests/`):**
  - `tests/setup.ts` limpa todas as 7 tabelas do schema no `beforeEach` e `vitest.config.ts` executa suítes em `singleFork: true` sem paralelismo de arquivos.

### Fluxo Crítico de Pedidos

O fluxo de transição de status está concentrado em `src/modules/orders/`:

- **Rota e controlador:**
  - `PATCH /api/v1/orders/:id/status` em `src/modules/orders/order.routes.ts` (L19-23), protegido por `authenticate` (sem restrição de role) e validado por `orderIdParamSchema` + `updateOrderStatusSchema` (`toStatus`, `reason?`) de `src/modules/orders/order.schemas.ts`.
  - `OrderController.changeStatus` (`src/modules/orders/order.controller.ts`, L38-46) extrai `req.params.id`, `req.body` e `req.user.id` e delega para `OrderService.changeStatus`.
- **Máquina de estados (`src/modules/orders/order.status.ts`):**
  - Transições válidas (`transitions`, L3-10):
    - `PENDING` -> `PAID`, `CANCELLED`
    - `PAID` -> `PROCESSING`, `CANCELLED`
    - `PROCESSING` -> `SHIPPED`, `CANCELLED`
    - `SHIPPED` -> `DELIVERED`
    - `DELIVERED` -> `[]` (terminal)
    - `CANCELLED` -> `[]` (terminal)
  - Funções puras: `canTransition(from, to)`, `allowedTransitions(from)`, `isTerminal(status)`, `shouldDebitStock(from, to)` (`PENDING -> PAID`) e `shouldReplenishStock(from, to)` (`PAID|PROCESSING -> CANCELLED`).
- **Transação Prisma em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`, L126-179):**
  - Executa dentro de `this.prisma.$transaction(async (tx) => ...)` (L131-178), já tipando internamente `type TxClient = Prisma.TransactionClient` (L24) — **ponto de gancho natural** para receber a inserção atômica na outbox.
  - Sequência exata dentro da transação:
    1. Busca o pedido com `items` via `tx.order.findUnique` (L132-136); lança `NotFoundError('Order')` se inexistente.
    2. Rejeita transição idempotente (`from === to`) com `ConflictError(..., 'INVALID_STATUS_TRANSITION')` (L140-146) e transições proibidas com `InvalidStatusTransitionError(from, to)` (L147-149).
    3. Se `shouldDebitStock(from, to)`, chama `debitStock(tx, order.items)` (L151-153, L204-231): valida `stockQuantity >= item.quantity` para todos os itens (lançando `InsufficientStockError` se faltar estoque) e decrementa item a item via `tx.product.update`.
    4. Se `shouldReplenishStock(from, to)`, chama `replenishStock(tx, order.items)` (L154-156, L233-243): incrementa `stockQuantity` item a item. *(Nota de divergência factual: em `[09:04] Bruno`, mencionou-se apenas o decremento de estoque, mas o código também executa reposição de estoque em cancelamentos a partir de `PAID` ou `PROCESSING`.)*
    5. Atualiza `order.status` via `tx.order.update` (L158) e grava histórico em `tx.orderStatusHistory.create` (L159-167).
    6. Recarrega e retorna `OrderWithRelations` (L169-177).
  - **Observação de concorrência:** A transação usa o nível de isolamento padrão do MySQL/Prisma, **sem lock pessimista** (`SELECT ... FOR UPDATE`) nem controle de concorrência otimista em `Order` ou `Product`.
  - **Observação sobre criação de pedidos (`OrderService.create`, L50-124):** A criação também roda em `$transaction` e grava um registro inicial em `order_status_history` (`fromStatus: null`, `toStatus: PENDING`, `reason: 'order created'`), mas sem passar por `changeStatus`.

### Padrões Transversais Reutilizáveis

- **Hierarquia e códigos de erro (`src/shared/errors/`):**
  - Classe base `AppError(message, statusCode, errorCode, details?)` em `src/shared/errors/app-error.ts`.
  - Subclasses em `src/shared/errors/http-errors.ts` (reexportadas em `src/shared/errors/index.ts`):
    - `BadRequestError` (`400`, `BAD_REQUEST`, aceita `code` customizado)
    - `ValidationError` (`400`, `VALIDATION_ERROR`)
    - `UnauthorizedError` (`401`, `UNAUTHORIZED`)
    - `ForbiddenError` (`403`, `FORBIDDEN`)
    - `NotFoundError` (`404`, **`NOT_FOUND` fixo** — *atenção: não aceita parâmetro `code` customizado hoje; para códigos `WEBHOOK_NOT_FOUND` será necessário criar subclasse específica de `AppError` ou estender `NotFoundError`*)
    - `ConflictError` (`409`, `CONFLICT`, aceita `code` customizado)
    - `UnprocessableEntityError` (`422`, `UNPROCESSABLE_ENTITY`, aceita `code` customizado)
    - Especializações de domínio: `InvalidStatusTransitionError` (`409`, `INVALID_STATUS_TRANSITION`) e `InsufficientStockError` (`422`, `INSUFFICIENT_STOCK`).
  - Códigos em `UPPER_SNAKE_CASE` já usados em serviços: `EMAIL_ALREADY_USED` (`src/modules/users/user.service.ts`, `src/modules/customers/customer.service.ts`), `SKU_ALREADY_USED` (`src/modules/products/product.service.ts`), `INACTIVE_PRODUCT` e `INVALID_ORDER_STATE_FOR_DELETE` (`src/modules/orders/order.service.ts`).
- **Middleware de erro centralizado (`src/middlewares/error.middleware.ts`):**
  - Trata `AppError` (retornando `{ error: { code, message, details? } }`), `ZodError` (`400`, `VALIDATION_ERROR`), `Prisma.PrismaClientKnownRequestError` (`P2002` -> `409 CONFLICT`; `P2025` -> `404 NOT_FOUND`) e exceções não mapeadas (`500 INTERNAL_SERVER_ERROR` com log estruturado contendo `err`, `requestId`, `method` e `path`).
- **Autenticação e controle de acesso (`src/middlewares/auth.middleware.ts`):**
  - `authenticate`: valida `Authorization: Bearer <token>` com `jwt.verify(token, env.JWT_SECRET)` e popula `req.user = { id: payload.sub, email, role }` (`ADMIN` | `OPERATOR`).
  - `requireRole(...roles)`: verifica `req.user` (`401`) e se `roles.includes(req.user.role)` (`403 ForbiddenError('Insufficient permissions')`). Atualmente utilizado em apenas uma rota da codebase: `GET /api/v1/users/:id` (`src/modules/users/user.routes.ts`, L15).
  - **Nota de superfície de risco existente:** `POST /api/v1/auth/register` (`src/modules/auth/auth.routes.ts`, L10; `src/modules/auth/auth.schemas.ts`, L3-8) é público e permite informar `role: 'ADMIN'` no body.
- **Logger estruturado (`src/shared/logger/index.ts` e `src/middlewares/request-logger.middleware.ts`):**
  - Pino singleton (`createLogger()` e `logger`) com `timestamp: isoTime`, `base: { service: 'order-management-api', env: env.NODE_ENV }` e `pino-pretty` em `development`. *(Nota: `pino-http` está em `package.json`, mas não é utilizado no código.)*
  - `redactPaths` atual (L4-11): `req.headers.authorization`, `req.headers.cookie`, `*.password`, `*.passwordHash`, `*.token`, `*.accessToken`. **Divergência/lacuna para webhooks:** chaves relacionadas a secrets e assinaturas de webhook (ex.: `*.secret`, `x-signature`) ainda não constam na lista de redaction.
  - `requestLogger` propaga ou gera `X-Request-Id` (`uuidv4()`), mede `durationMs` e loga `http_request` incluindo `userId: req.user?.id`.

---

## 2. Síntese da Reunião (`TRANSCRICAO.md`) — O que Entra vs. O que Não Entra

### Problema de Negócio e Metas

- **Dor motivadora:** Três clientes B2B (**Atlas Comercial**, **MaxDistribuição** e **Nova Cargo**) formalizaram a demanda por notificações em tempo real quando o status de seus pedidos mudar (`[09:00] Marcos`). Atualmente dependem de polling periódico em `GET /orders`, o que torna a integração lenta e cara para eles (`[09:00] Marcos`).
- **Pressão comercial e prazo:** A Atlas Comercial sinalizou risco de migração para um concorrente se a solução não for entregue até o fim do trimestre (`[09:00] Marcos`), buscando entrega até **fim de novembro** (`[09:45] Marcos`).
- **Meta de latência / SLA:** Os clientes consideram qualquer entrega **abaixo de 10 segundos** como "tempo real", desde que a notificação não fique travada exigindo atualização manual (`[09:02] Marcos`). O time definiu e validou com Produto latência mínima de **2 segundos** no pior caso do polling (`[09:10] Marcos`, `[09:10] Larissa`).
- **Planejamento acordado:** Estimativa de **3 sprints**, incluindo **pelo menos 2 dias úteis** dedicados à revisão de segurança pela Sofia antes do deploy (`[09:46] Larissa`, `[09:46] Sofia`, `[09:47] Larissa`, `[09:48] Larissa`).

### Decisões Técnicas Fechadas

1. **Escopo direcional (Outbound only):** Webhooks exclusivamente de saída (da plataforma para endpoints dos clientes) (`[09:02] Sofia`, `[09:02] Marcos`, `[09:03] Sofia`).
2. **Padrão Transactional Outbox em MySQL:** Registro de eventos em tabela `webhook_outbox` dentro da mesma transação SQL que atualiza `orders` e `order_status_history` em `OrderService.changeStatus`; falha ao gravar na outbox provoca rollback da mudança de status (`[09:06] Diego`, `[09:08] Larissa`, `[09:40] Bruno`, `[09:41] Diego`, `[09:48] Larissa`).
3. **Acoplamento mínimo com `OrderService` via função pura:** Invocação de função pura recebendo o client transacional `tx` (ex.: `publishWebhookEvent(tx, order, fromStatus, toStatus)`) dentro de `changeStatus`, sem injetar o repository completo de webhooks em `OrderService` (`[09:41] Bruno`, `[09:41] Diego`).
4. **Filtragem de status na inserção da outbox:** Cada webhook assina uma lista específica de status de pedido; o filtro acontece na inserção na `webhook_outbox` (se nenhum webhook do customer assina o status, nada é gravado) (`[09:33] Marcos`, `[09:34] Bruno`, `[09:34] Diego`).
5. **Snapshot do payload na inserção:** O payload JSON já é renderizado e persistido no registro da outbox no momento da mudança de status, preservando o estado daquele instante (`[09:51] Bruno`, `[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`).
6. **Chaves primárias em UUID e índices da outbox:** Identificadores em UUID seguindo o padrão da codebase (`[09:51] Diego`, `[09:51] Larissa`); índices na outbox sobre o campo de status (`pendente`, `processando`, `falhou`, `entregue`) e sobre `created_at` (`[09:08] Diego`).
7. **Worker em processo separado com polling de 2 segundos:** Novo entry-point `src/worker.ts` (e script `npm run worker`), lógica em `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`, conectando ao mesmo MySQL (`DATABASE_URL`) com instância própria de `PrismaClient` (`[09:11] Diego`, `[09:11] Larissa`, `[09:11] Bruno`, `[09:28] Bruno`, `[09:30] Bruno`). Leitura por polling em loop a cada **2 segundos**, em batch pequeno, ordenando pelos pendentes mais antigos (`[09:08] Diego`, `[09:09] Diego`, `[09:10] Larissa`, `[09:48] Larissa`).
8. **Single-worker com ordering implícita por `order_id`:** Operação inicial com um único worker, oferecendo ordering implícita por `order_id` via `created_at` e documentando como limitação conhecida a ausência de garantia de ordering global (`[09:12] Diego`, `[09:13] Larissa`).
9. **Entrega `at-least-once` e deduplicação por `X-Event-Id`:** Geração de UUID único (`event_id`) ao inserir na outbox, enviado no header `X-Event-Id` para deduplicação pelo cliente (`[09:24] Diego`, `[09:25] Diego`, `[09:26] Larissa`, `[09:48] Larissa`).
10. **Timeout HTTP de 10 segundos:** Requisições do worker sem resposta em **10 segundos** são tratadas como falha e seguem para retry (`[09:42] Sofia`, `[09:42] Diego`).
11. **Retry com backoff exponencial:** **5 tentativas** com progressão **1m / 5m / 30m / 2h / 12h** (~15 horas de janela total) (`[09:15] Diego`, `[09:17] Diego`, `[09:17] Larissa`, `[09:48] Larissa`).
12. **Dead Letter Queue (DLQ) persistida + replay manual auditado (`ADMIN`):** Tabela separada `webhook_dead_letter` (armazenando payload, motivo da falha e timestamp) (`[09:18] Diego`). Reprocessamento manual via `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente, exige role `ADMIN` via `requireRole` e registra em log o autor do replay para auditoria (`[09:18] Diego`, `[09:19] Larissa`, `[09:35] Diego`, `[09:36] Sofia`, `[09:36] Larissa`, `[09:48] Larissa`).
13. **Segurança — HMAC-SHA256, secret por endpoint e rotação com grace period:**
    - Assinatura **HMAC-SHA256** sobre o corpo da requisição no header `X-Signature` (`[09:20] Sofia`, `[09:22] Sofia`, `[09:44] Diego`).
    - Secret única por endpoint de webhook (gerada pela plataforma e devolvida na criação) (`[09:21] Sofia`, `[09:31] Marcos`).
    - Endpoint de rotação de secret pela API, mantendo a secret anterior válida em paralelo por **24 horas (grace period)** (`[09:21] Sofia`, `[09:22] Sofia`, `[09:48] Larissa`).
    - **TLS obrigatório (`https`):** URLs `http` rejeitadas via validação Zod (`[09:23] Sofia`).
    - **Limite de payload de 64KB:** Rejeição com erro caso ultrapasse 64KB (`[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`).
14. **Formato do payload e headers HTTP:**
    - Payload JSON enxuto contendo `event_id`, `event_type` (ex.: `"order.status_changed"`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido como `total_cents`, **sem `items`** (`[09:43] Diego`, `[09:44] Bruno`).
    - Headers: `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` (`[09:44] Diego`, `[09:44] Sofia`, `[09:45] Diego`).
15. **Superfície de endpoints de gestão e histórico:**
    - Endpoints CRUD autenticados com JWT (qualquer role autenticada inicialmente), recebendo `customer_id` no body ou path (não extraído do JWT): `POST` (criar + gerar secret), `PATCH` (editar), `DELETE` (remover), `GET` (listar por customer) (`[09:31] Marcos`, `[09:32] Larissa`, `[09:33] Bruno`, `[09:36] Marcos`, `[09:37] Sofia`).
    - Histórico de entregas via `GET /webhooks/:id/deliveries` (ex.: últimos 100 envios com sucesso/falha, payload, response e tempo de resposta) (`[09:34] Marcos`).
16. **Reuso dos padrões do repositório:** Novo módulo `src/modules/webhooks/` (`controller`, `service`, `repository`, `routes`, `schemas`), reaproveitamento de `AppError`, `errorMiddleware`, `Pino`, `Zod`, `requireRole` e códigos de erro com prefixo `WEBHOOK_` (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) (`[09:27] Bruno`, `[09:28] Bruno`, `[09:29] Larissa`, `[09:29] Bruno`, `[09:30] Larissa`, `[09:48] Larissa`).

### Questões em Aberto

Os pontos abaixo apareceram na call de forma ambígua, incompleta ou sem decisão final e exigem validação humana antes dos documentos finais:

1. **Rate limiting de saída para clientes:** Levantado para cenários de rajada (ex.: 50 mudanças de status em 1 minuto para o mesmo cliente) (`[09:38] Diego`). Ficou sem limite nem política definidos ("observar e decidir depois") (`[09:39] Diego`, `[09:39] Larissa`, `[09:48] Larissa`).
2. **Design exato das rotas e localização de `customer_id`:** Ficou indefinido se `customer_id` será passado no body ou no path (`[09:32] Larissa`). Também não foram fechados o encaixe com o prefixo `/api/v1` existente em `src/app.ts` (ex.: `/api/v1/webhooks` vs. `/api/v1/customers/:customerId/webhooks`, `/api/v1/admin/webhooks/...`) nem o path exato do endpoint de rotação de secret (`[09:21] Sofia`).
3. **Isolamento de acesso entre clientes (authorization scope):** Decidiu-se permitir qualquer role autenticada no CRUD (`[09:36] Marcos`, `[09:37] Sofia`), e mencionou-se que "a gente tem usuários que representam o cliente" (`[09:32] Marcos`). Como o JWT atual (`src/middlewares/auth.middleware.ts`) não possui `customerId`, falta validar se operadores/usuários de um cliente podem listar/editar/rotacionar webhooks de outro cliente nesta primeira fase ou se há mecanismo de vínculo previsto.
4. **Semântica exata de tentativas e classificação de falhas HTTP:** Em `[09:15] Diego`, `[09:17] Diego` e `[09:17] Larissa` fala-se em "5 tentativas, backoff 1m/5m/30m/2h/12h", o que deixa ambíguo se são 5 execuções no total (1 inicial + 4 retries) ou 1 inicial + 5 retries (6 execuções). Também não foi fechado quais códigos HTTP contam como sucesso vs. retry vs. falha imediata (ex.: `2xx`, `3xx`, `4xx`, `5xx`, erros DNS/TLS).
5. **Formato de `X-Signature` e comportamento durante o grace period de 24h:** Não foi especificado como a assinatura com a secret antiga e a nova coexistem durante a janela de 24h (`[09:21] Sofia`, `[09:22] Sofia`), nem o formato exato do header (ex.: prefixo `sha256=`, múltiplas assinaturas, codificação hex/base64, ou inclusão de `X-Timestamp` na string assinada para mitigação de replay citada em `[09:44] Diego`).
6. **Armazenamento da secret em repouso e regras de exibição:** Como o worker precisa usar a secret para assinar payloads com HMAC-SHA256 (`[09:20] Sofia`), falta definir se a secret será cifrada em repouso no MySQL (e com qual chave de ambiente) e confirmar se ela é exibida apenas na criação (`[09:31] Marcos`) e na rotação (`[09:21] Sofia`), ficando omitida em `GET`.
7. **Parâmetros operacionais do worker (batch e crash recovery):** Foi citado "batch pequeno" e o estado `processando` (`[09:08] Diego`), mas não foram definidos o tamanho do batch, se o processamento dentro do batch é sequencial ou concorrente, nem a estratégia de recuperação (timeout/lease) caso o processo do worker reinicie com linhas presas em `processando`.
8. **Contrato detalhado do payload e disparo na criação de pedidos (`PENDING`):** Diego citou "os campos básicos da order tipo `total_cents`" (`[09:43] Diego`) sem fechar a lista definitiva de campos (ex.: `subtotal_cents`, `discount_cents`, `notes`, `updated_at`). Também não foi confirmado se a criação de pedido em `OrderService.create` (`fromStatus: null -> PENDING`) deve disparar evento ou apenas transições em `OrderService.changeStatus` (`[09:40] Bruno`).
9. **Persistência, limite e retenção de `GET /webhooks/:id/deliveries`:** Marcos pediu histórico com "últimos 100 webhooks..., sucesso/falha, payload, response, tempo de resposta" (`[09:34] Marcos`), sem fechar se isso exige tabela separada de entregas/tentativas, qual o limite de bytes armazenado do corpo da `response` do cliente, se suporta paginação (`PaginatedResponse`) e qual a política de retenção.
10. **Retenção da DLQ, limite de replays e impacto de `DELETE` de webhook/cliente:** Não foram definidos retenção/expurgo da tabela `webhook_dead_letter`, eventual limite de replays manuais (`[09:18] Diego`) nem o comportamento sobre eventos pendentes na outbox/DLQ e histórico de entregas quando um webhook ou cliente for removido (`[09:33] Bruno`).

### Fora de Escopo (Descartados ou Adiados)

| Item | Classificação | Origem (Transcrição) | Justificativa Dada na Reunião |
| :--- | :--- | :--- | :--- |
| Disparo HTTP síncrono dentro de `OrderService.changeStatus` | Descartado | `[09:04] Bruno`, `[09:04] Larissa`, `[09:06] Diego` | A transação de mudança de status já é pesada; cliente lento travaria outros pedidos e cliente offline não pode causar rollback de status. |
| Webhooks inbound (clientes enviando eventos para a plataforma) | Descartado | `[09:02] Sofia`, `[09:02] Marcos`, `[09:03] Sofia` | Os clientes querem apenas receber notificações, não enviar. |
| Redis Streams / Redis Cluster ou broker externo | Descartado | `[09:07] Larissa`, `[09:07] Diego` | Exigiria subir nova infra para um time pequeno (overengineering); Outbox no MySQL existente resolve. |
| Triggers de banco para acionar o worker de forma reativa | Descartado | `[09:09] Bruno`, `[09:09] Diego` | MySQL não possui `NOTIFY/LISTEN` nativo como Postgres; improvisar notificação externa seria frágil e polling de 2s atende o SLA `< 10s`. |
| Arquivamento automático de linhas entregues da outbox (~30 dias) | Adiado / Fora de escopo | `[09:08] Diego` | Explicitamente declarado fora do escopo desta feature. |
| Múltiplos workers em paralelo, particionamento por `order_id`, lock pessimista e ordering global | Adiado | `[09:12] Diego`, `[09:13] Diego`, `[09:13] Larissa`, `[09:14] Marcos` | Considerado problema do futuro; clientes não pediram ordering global e o modelo inicial será single-worker. |
| Retry indefinido ou limite de apenas 3 tentativas | Descartado | `[09:15] Diego`, `[09:16] Bruno`, `[09:16] Diego` | Retry indefinido deixa eventos pendurados para sempre; 3 tentativas (~30 min) falhariam em manutenções planejadas de ~2h. |
| Garantia de entrega `exactly-once` | Descartado | `[09:25] Diego` | Exigiria coordenação complexa entre os dois lados; `at-least-once` com `X-Event-Id` é padrão de mercado. |
| Secret global compartilhada da plataforma | Descartado | `[09:21] Sofia` | Um vazamento comprometeria todos os clientes; adotada secret única por endpoint. |
| Truncamento de payload acima de 64KB | Descartado | `[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa` | Payload acima de 64KB indica anomalia e deve falhar com erro, não truncar. |
| Inclusão de `items` do pedido no payload do webhook | Descartado | `[09:43] Diego`, `[09:44] Bruno` | Evita inflar payload; cliente consulta `GET /orders/:id` se precisar de detalhes. |
| Notificação por e-mail como fallback de falha (ex.: 3 falhas seguidas) | Adiado | `[09:37] Marcos`, `[09:37] Larissa`, `[09:38] Marcos`, `[09:48] Larissa` | Fora de escopo desta fase; avaliar em fase futura após medir impacto. |
| Dashboard visual / painel frontend para clientes | Fora de escopo | `[09:39] Marcos`, `[09:40] Larissa`, `[09:48] Larissa` | Entrega restrita a endpoints de API; painel é projeto separado do time de frontend. |
| Rate limiting de saída para clientes (na v1) | Adiado / Em observação | `[09:38] Diego`, `[09:39] Diego`, `[09:39] Larissa`, `[09:48] Larissa` | Não entra no escopo atual; observar em produção e implementar se virar problema. |
| RBAC restrito no CRUD de webhooks | Adiado | `[09:36] Marcos`, `[09:37] Sofia` | Qualquer role autenticada acessa nesta fase; endurecimento ficará para depois. |
| Adoção de nova biblioteca de logging | Descartado | `[09:29] Bruno`, `[09:30] Larissa` | Reutilizar Pino já presente em todo o projeto. |

---

## 3. Matriz de Endereçamento (Cruzamento Código × Transcrição)

| Demanda da Feature | Origem (Transcrição) | Componente / Arquivo Real no Código | Ação (Estender / Reutilizar / Criar) | Risco Técnico Imediato |
| :--- | :--- | :--- | :--- | :--- |
| Modelagem de webhooks, outbox (`webhook_outbox`), histórico de entregas e DLQ (`webhook_dead_letter`) com UUID e índices | `[09:06] Diego`, `[09:08] Diego`, `[09:18] Diego`, `[09:21] Bruno`, `[09:34] Marcos`, `[09:51] Larissa` | `prisma/schema.prisma` (relação com `Customer` L40-54 e `Order` L74-97; padrão `@default(uuid()) @db.Char(36)`) e `tests/setup.ts` | **Estender** (`prisma/schema.prisma` e limpeza de tabelas em `tests/setup.ts`) | `CustomerService.delete` faz hard delete; sem política de `onDelete`/integridade para webhooks e eventos pendentes, pode quebrar FKs ou deixar registros órfãos. |
| Publicação atômica de evento na outbox, filtrada por status assinado e com snapshot do payload (<= 64KB) | `[09:24] Diego`, `[09:34] Bruno`, `[09:40] Bruno`, `[09:41] Bruno`, `[09:43] Diego`, `[09:52] Larissa` | `src/modules/orders/order.service.ts` (`changeStatus` L126-179, `TxClient` L24) e `src/modules/webhooks/` (função `publishWebhookEvent(tx, ...)`) | **Estender** (`order.service.ts`) + **Criar** (`publishWebhookEvent` em `src/modules/webhooks/`) | Falha de validação (ex.: payload > 64KB) dentro da transação causará rollback da mudança de status do pedido; além disso, `changeStatus` não usa lock pessimista sob concorrência. |
| Módulo CRUD de configuração de webhooks (`POST`, `PATCH`, `DELETE`, `GET`), validação `https` e geração/rotação de secret (grace period 24h) | `[09:21] Sofia`, `[09:23] Sofia`, `[09:27] Bruno`, `[09:31] Marcos`, `[09:33] Bruno` | `src/modules/webhooks/` (`routes`, `controller`, `service`, `repository`, `schemas`), `src/app.ts` (`buildControllers`), `src/routes/index.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/http/response.ts` | **Criar** (`src/modules/webhooks/*`) + **Estender** (`src/app.ts`, `src/routes/index.ts`) + **Reutilizar** (`validate`, `paginated`) | Sem vínculo `User <-> Customer` no JWT (`src/middlewares/auth.middleware.ts`), qualquer usuário autenticado pode operar webhooks de qualquer `customer_id`; validação de secret em repouso ainda em aberto. |
| Consulta de histórico de entregas (`GET /webhooks/:id/deliveries`) | `[09:34] Marcos` | `src/modules/webhooks/` (`routes`, `controller`, `service`, `repository`, `schemas`) e `src/shared/http/response.ts` | **Criar** (endpoint e consulta no módulo `webhooks`) + **Reutilizar** (`paginated`) | Armazenar `payload` + `response` completos sem teto de tamanho ou retenção pode degradar espaço/latência no MySQL; paginação vs. top-100 fixo não fechado. |
| Processo worker separado com polling de 2s, timeout HTTP de 10s, backoff 1m/5m/30m/2h/12h (5 tentativas) e envio para DLQ | `[09:09] Diego`, `[09:11] Diego`, `[09:11] Larissa`, `[09:17] Larissa`, `[09:18] Diego`, `[09:28] Bruno`, `[09:42] Diego` | `src/worker.ts` (entry-point análogo a `src/server.ts`), `src/modules/webhooks/webhook.worker.ts` (ou `webhook.processor.ts`), `src/config/database.ts`, `src/config/env.ts`, `package.json` (script `worker`) | **Criar** (`src/worker.ts`, processador no módulo) + **Estender** (`package.json`, `src/config/env.ts`) + **Reutilizar** (`createPrismaClient`) | `src/config/env.ts` hoje exige `JWT_SECRET` no import; sem recovery de registros em `processando`, crash do worker deixa eventos travados; múltiplas instâncias acidentais quebram ordering por `order_id`. |
| Assinatura HMAC-SHA256, headers (`X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`) e entrega `at-least-once` | `[09:20] Sofia`, `[09:22] Sofia`, `[09:25] Diego`, `[09:44] Diego`, `[09:44] Sofia` | `src/modules/webhooks/` (serviço/utilitário de assinatura e dispatcher HTTP do worker) e `package.json` (`uuid` já instalado; `node:crypto` nativo do Node `>=20`) | **Criar** (utilitário HMAC/dispatcher no módulo `webhooks`) + **Reutilizar** (`uuid`) | Ausência de definição do formato exato de `X-Signature` durante o grace period de 24h pode gerar incompatibilidade com clientes na rotação de secret. |
| Replay manual de DLQ (`POST /admin/webhooks/dead-letter/:id/replay`) restrito a `ADMIN` com log de auditoria | `[09:18] Diego`, `[09:35] Diego`, `[09:36] Sofia`, `[09:36] Larissa` | `src/middlewares/auth.middleware.ts` (`authenticate`, `requireRole('ADMIN')`), `src/routes/index.ts`, `src/modules/webhooks/` e `src/shared/logger/index.ts` | **Reutilizar** (`authenticate`, `requireRole`, `logger`) + **Estender** (`src/routes/index.ts`) + **Criar** (handler/service de replay) | Não existe ainda namespace `/admin` em `src/routes/index.ts`; além disso, `POST /api/v1/auth/register` (`src/modules/auth/auth.routes.ts`) é público e aceita `role: 'ADMIN'`, enfraquecendo a barreira de privilégio se mantido em produção. |
| Padronização de erros com prefixo `WEBHOOK_` e tratamento centralizado | `[09:28] Bruno`, `[09:29] Larissa`, `[09:29] Bruno`, `[09:30] Larissa` | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/shared/errors/index.ts`, `src/middlewares/error.middleware.ts` | **Reutilizar** (`AppError`, `errorMiddleware`) + **Estender** (novas classes/erros `WEBHOOK_*` em `src/shared/errors/` ou no módulo) | `NotFoundError` (`src/shared/errors/http-errors.ts` L27-31) fixa `errorCode = 'NOT_FOUND'`; usar `NotFoundError` diretamente não produzirá `WEBHOOK_NOT_FOUND` sem subclasse específica ou refatoração. |
| Logging estruturado com Pino (API e worker) e proteção contra vazamento de secrets | `[09:22] Diego`, `[09:29] Bruno`, `[09:30] Larissa`, `[09:36] Sofia` | `src/shared/logger/index.ts` (`createLogger`, `logger`, `redactPaths`) e `src/middlewares/request-logger.middleware.ts` | **Reutilizar** (`logger`, `requestLogger`) + **Estender** (`redactPaths` e identificação de `service` para o worker em `src/shared/logger/index.ts`) | `redactPaths` atual (L4-11) não mascara campos `*.secret` ou headers `x-signature`, criando risco de vazamento da secret de webhook em logs; `base.service` está fixo como `'order-management-api'`. |
