# FDD: Sistema de Webhooks de Notificação de Pedidos

> **Documento:** Feature Design Document (FDD) — Especificação de Implementação  
> **Sistema:** Order Management System (OMS) — `order-management-api`  
> **Data:** 2026-12-15  
> **Base arquitetural:** [RFC](./RFC.md) e ADRs [001](./adrs/ADR-001-outbox-no-mysql.md), [002](./adrs/ADR-002-worker-separado-em-polling.md), [003](./adrs/ADR-003-retry-backoff-e-dlq.md), [004](./adrs/ADR-004-entrega-at-least-once-e-event-id.md), [005](./adrs/ADR-005-hmac-sha256-e-secret-por-endpoint.md) e [006](./adrs/ADR-006-reuso-de-padroes-do-projeto.md)

---

## 1. Contexto e Motivação Técnica

### Problema técnico
Três clientes B2B do OMS (**Atlas Comercial**, **MaxDistribuição** e **Nova Cargo**) realizam polling periódico em `GET /api/v1/orders` para descobrir mudanças de status de seus pedidos. Esse modelo torna a integração lenta e custosa para os clientes, gerando risco comercial de migração da Atlas Comercial caso a feature não seja entregue até o fim do trimestre (meta de fim de novembro).

No repositório atual, o OMS executa como uma API REST única (`src/server.ts`) sem filas, eventos ou notificações externas. Toda transição de status passa por `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), cuja transação já concentra validação da máquina de estados (`src/modules/orders/order.status.ts`), atualização do pedido, inserção em `order_status_history` e movimentação de estoque (débito em `PENDING -> PAID` e reposição em cancelamentos a partir de `PAID` ou `PROCESSING`). Acoplar chamadas HTTP síncronas a essa transação travaria outros pedidos diante de clientes lentos e criaria impasse de rollback diante de indisponibilidades externas.

### Encaixe na proposta arquitetural e no OMS existente
Este FDD detalha a implementação da proposta arquitetural consolidada em [RFC.md](./RFC.md) e formalizada nos 6 ADRs oficiais:
- **Outbox transacional no MySQL ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)):** inserção atômica de eventos na `webhook_outbox` dentro da mesma transação SQL de `OrderService.changeStatus`, filtrada por status assinados e com snapshot enxuto do payload.
- **Worker separado em polling ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)):** processo Node separado (`src/worker.ts` — novo, a criar) lendo a outbox em loop a cada 2 segundos com instância própria de `PrismaClient` (*single-worker*, ordenação implícita por `order_id`).
- **Resiliência e DLQ ([ADR-003](./adrs/ADR-003-retry-backoff-e-dlq.md)):** timeout HTTP de 10s, retry com backoff exponencial de 5 tentativas (`1m / 5m / 30m / 2h / 12h`), tabela separada `webhook_dead_letter` e replay manual restrito à role `ADMIN` com auditoria.
- **Semântica de entrega ([ADR-004](./adrs/ADR-004-entrega-at-least-once-e-event-id.md)):** garantia *at-least-once* com `X-Event-Id` (UUID) para deduplicação no cliente.
- **Segurança ([ADR-005](./adrs/ADR-005-hmac-sha256-e-secret-por-endpoint.md)):** assinatura `HMAC-SHA256` em `X-Signature`, secret única por endpoint, rotação com *grace period* de 24h e TLS obrigatório (`https`).
- **Reuso dos padrões do projeto ([ADR-006](./adrs/ADR-006-reuso-de-padroes-do-projeto.md)):** novo módulo sob `src/modules/webhooks/` reutilizando `AppError` (prefixo `WEBHOOK_`), `errorMiddleware`, `validate` (Zod), `Pino`, `paginated` e `authenticate`/`requireRole`.

### Atores e limites de escopo
- **Usuário Autenticado (Operador / Representante do cliente B2B):** gerencia webhooks, rotaciona secrets e consulta histórico de entregas via API autenticada por JWT.
- **Usuário `ADMIN`:** possui acesso autenticado ao CRUD/histórico e exclusividade no replay manual de eventos da DLQ.
- **API REST do OMS (`src/server.ts`):** expõe os endpoints de gestão e replay e persiste eventos na outbox dentro da transação de `OrderService.changeStatus`.
- **Worker de Webhooks (`src/worker.ts` — novo, a criar):** processo independente que consome a outbox, assina e envia notificações HTTPS, gerencia retries e move falhas permanentes para a DLQ.
- **MySQL 8.0 (`prisma/schema.prisma`):** persiste as entidades existentes do OMS e as novas tabelas de webhooks, outbox, histórico de entregas e DLQ.
- **Endpoint HTTPS do Cliente B2B:** receptor externo que valida `X-Signature`, responde em até 10s e deduplica eventos por `X-Event-Id`.

---

## 2. Objetivos Técnicos

### Resultados técnicos mensuráveis
| Indicador | Meta / Limite | Origem |
| --- | --- | --- |
| Latência de entrega ponta a ponta | `< 10s` (pior caso de `2s` de polling aceito) | SLA de tempo real + ciclo de polling |
| Intervalo de polling do worker | `2s` em loop contínuo sobre lote pequeno | Consumo assíncrono no MySQL |
| Timeout HTTP por tentativa | `10s` rígidos (estouro tratado como falha para retry) | Política de entrega externa |
| Política de retry com backoff | `5` tentativas: `1m`, `5m`, `30m`, `2h`, `12h` (janela total `~15h`) | Cobertura de manutenções planejadas de `~2h` |
| Limite máximo do payload do evento | `64KB` (erro explícito; sem truncamento) | Requisito não funcional de segurança |
| *Grace period* na rotação de secret | `24h` de validade paralela para a secret anterior | Rotação segura sem indisponibilidade |
| Histórico consultável de entregas | Recorte recente (ex.: últimas `100` entregas) | Requisito funcional de histórico |
| Prazo e revisão de Segurança | `3 sprints` incluindo reserva mínima de `2 dias úteis` para revisão de Segurança antes do deploy | Planejamento acordado |

### Garantias e comportamentos determinísticos obrigatórios
1. **Atomicidade transacional:** nenhuma mudança de status em `OrderService.changeStatus` pode ser confirmada sem gravar os respectivos eventos na `webhook_outbox` na mesma transação SQL; qualquer falha na inserção da outbox (ex.: payload `> 64KB`) provoca rollback completo da mudança de status.
2. **Filtragem na inserção:** se o cliente não possuir nenhum webhook ativo assinando o `toStatus` da transição, nenhuma linha é gravada na `webhook_outbox`.
3. **Imutabilidade via snapshot:** o payload JSON do evento é renderizado no instante da inserção na outbox, preservando o estado do pedido naquele momento mesmo que o pedido sofra alterações posteriores.
4. **Entrega *at-least-once* e ordenação implícita por pedido:** todo evento nasce com UUID imutável (`X-Event-Id`); em operação *single-worker* ordenada por `created_at ASC`, transições do mesmo `order_id` são enviadas na ordem de criação (sem garantia de ordenação global).
5. **Autenticidade, integridade e TLS obrigatório:** todo disparo usa `https` (URLs `http` bloqueadas na validação) e leva assinatura `HMAC-SHA256` sobre o corpo bruto da requisição no header `X-Signature`.

---

## 3. Escopo e Exclusões

### Incluído nesta entrega (v1)
- Webhooks exclusivamente **outbound** (plataforma → endpoints HTTPS dos clientes).
- CRUD autenticado via JWT sob `/api/v1/webhooks` (`POST`, `GET`, `PATCH`, `DELETE`) com `customer_id` explícito na requisição.
- Geração pela plataforma de secret única por endpoint (retornada na criação) e endpoint de rotação de secret com *grace period* de 24h.
- Consulta de histórico recente de entregas (`GET /api/v1/webhooks/:id/deliveries`).
- Gravação atômica na `webhook_outbox` dentro de `OrderService.changeStatus` via função desacoplada `publishWebhookEvent(tx, order, fromStatus, toStatus)`, com filtro por status assinado, snapshot enxuto (sem `items`) e teto de `64KB`.
- Processo worker separado (`src/worker.ts` — novo, a criar; script `npm run worker`) com instância própria de `PrismaClient`, polling de `2s`, assinatura `HMAC-SHA256`, timeout de `10s`, backoff exponencial (`1m / 5m / 30m / 2h / 12h`) e tabela dedicada `webhook_dead_letter`.
- Replay manual de DLQ em `POST /api/v1/admin/webhooks/dead-letter/:id/replay` protegido por `authenticate` + `requireRole('ADMIN')` com log estruturado de auditoria no `Pino`.

### Explicitamente fora de escopo na v1
- Webhooks **inbound** (recebimento de eventos dos clientes).
- Arquivamento automático de registros entregues na `webhook_outbox` (`~30 dias`).
- Múltiplos workers em paralelo, particionamento por `order_id`, lock pessimista e garantia de ordenação global.
- Notificação por e-mail como fallback de falha.
- Dashboard visual / painel frontend para clientes.
- *Rate limiting* de saída na v1 (mantido em observação).
- Restrição de acesso por role no CRUD de webhooks (aberto a qualquer role autenticada nesta fase).
- Truncamento de payloads acima de `64KB` e inclusão de `items` do pedido no payload.

---

## 4. Fluxos Detalhados e Persistência

### 4.1 Modelagem de Persistência Proposta (MySQL 8.0 / Prisma)
Todas as tabelas seguem a convenção de `prisma/schema.prisma`: chaves primárias UUID (`@id @default(uuid()) @db.Char(36)`), timestamps `createdAt`/`updatedAt` e `@@map` em `snake_case`.

#### Enum de status da outbox
```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  FAILED
  DELIVERED
}
```

#### Tabelas propostas

1. **`webhooks` (model `Webhook`)**
   - `id`: `String @id @default(uuid()) @db.Char(36)`
   - `customerId`: `String @db.Char(36)` (FK → `customers.id`; `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #8)]`: usar `onDelete: Restrict` em `Customer` para impedir exclusão física silenciosa enquanto houver webhooks vinculados)
   - `url`: `String @db.VarChar(2048)` (esquema obrigatório `https:`)
   - `secret`: `String @db.VarChar(255)` (secret ativa; `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #4)]`: cifragem em repouso no MySQL — ex.: envelope AES-256-GCM com chave em env — pendente de fechamento com a Segurança; em qualquer cenário, nunca retornada em `GET`)
   - `previousSecret`: `String? @db.VarChar(255)` (secret anterior durante rotação)
   - `previousSecretExpiresAt`: `DateTime?` (expiração do *grace period* de 24h)
   - `events`: `Json` (array não vazio de valores de `OrderStatus`, ex.: `["SHIPPED", "DELIVERED"]`)
   - `active`: `Boolean @default(true)`
   - `createdAt`, `updatedAt`: `DateTime`
   - **Índices:** `@@index([customerId, active])`

2. **`webhook_outbox` (model `WebhookOutbox`)**
   - `id`: `String @id @default(uuid()) @db.Char(36)` *(valor enviado no header `X-Event-Id`)*
   - `webhookId`: `String @db.Char(36)` (FK → `webhooks.id`)
   - `orderId`: `String @db.Char(36)` (FK → `orders.id`)
   - `customerId`: `String @db.Char(36)`
   - `eventType`: `String @db.VarChar(64)` (ex.: `"order.status_changed"`)
   - `payload`: `Json` *(snapshot enxuto já renderizado na inserção, validado `<= 64KB` em UTF-8)*
   - `status`: `WebhookOutboxStatus @default(PENDING)`
   - `attempts`: `Int @default(0)`
   - `nextRetryAt`: `DateTime?` (`null` na criação imediata; preenchido nos retries agendados)
   - `lockedAt`: `DateTime?` (`[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #5)]`: timestamp de aquisição para *crash recovery* de registros interrompidos em `PROCESSING`)
   - `lastError`: `String? @db.Text`
   - `deliveredAt`: `DateTime?`
   - `createdAt`, `updatedAt`: `DateTime`
   - **Índices obrigatórios:** `@@index([status, createdAt])` e `@@index([status, nextRetryAt, createdAt])`, além de `@@index([webhookId])` e `@@index([orderId])`

3. **`webhook_deliveries` (model `WebhookDelivery`)** — `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #8)]`
   - Justificativa: um evento da `webhook_outbox` pode gerar múltiplas tentativas (retries/replays), cada uma com resultado, status HTTP, corpo de resposta e tempo de resposta próprios, necessários para `GET /api/v1/webhooks/:id/deliveries` sem inflar a tabela de polling.
   - `id`: `String @id @default(uuid()) @db.Char(36)`
   - `outboxId`: `String @db.Char(36)` (FK → `webhook_outbox.id`)
   - `webhookId`: `String @db.Char(36)` (FK → `webhooks.id`)
   - `eventId`: `String @db.Char(36)`
   - `attempt`: `Int`
   - `success`: `Boolean`
   - `httpStatus`: `Int?` (`null` em erro de rede ou timeout)
   - `requestPayload`: `Json`
   - `responseBody`: `String? @db.Text` (`[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #8)]`: limitar armazenamento da *response* externa a `4KB` para proteger o MySQL, sem nunca truncar o payload enviado)
   - `errorMessage`: `String? @db.VarChar(500)`
   - `durationMs`: `Int`
   - `createdAt`: `DateTime @default(now())`
   - **Índices:** `@@index([webhookId, createdAt])`, `@@index([outboxId])`

4. **`webhook_dead_letter` (model `WebhookDeadLetter`)**
   - `id`: `String @id @default(uuid()) @db.Char(36)`
   - `outboxId`: `String @db.Char(36)`
   - `webhookId`: `String @db.Char(36)`
   - `orderId`: `String @db.Char(36)`
   - `eventId`: `String @db.Char(36)`
   - `payload`: `Json`
   - `failureReason`: `String @db.Text`
   - `attempts`: `Int`
   - `failedAt`: `DateTime @default(now())`
   - `replayedAt`: `DateTime?`
   - `replayedById`: `String? @db.Char(36)` (FK → `users.id`)
   - `replayCount`: `Int @default(0)`
   - **Índices:** `@@index([webhookId, failedAt])`, `@@index([eventId])`

---

### 4.2 Fluxos Fim a Fim Passo a Passo

#### Fluxo 1 — Cadastro, Edição e Rotação de Secret
1. **Autenticação e validação de entrada (API):** `authenticate` (`src/middlewares/auth.middleware.ts`) valida o JWT e popula `req.user` (qualquer role autenticada permitida na v1); `validate` (`src/middlewares/validate.middleware.ts`) valida UUIDs, lista não vazia de `OrderStatus` em `events` e formato de URL.
2. **Validação de domínio (`https` e cliente):** `WebhookService` confirma protocolo estritamente `https:` (rejeitando `http:` com `WEBHOOK_INVALID_URL` / `400`) e verifica existência de `customer_id` em `customers` (lançando `WEBHOOK_CUSTOMER_NOT_FOUND` / `404` se inexistente).
3. **Geração de secret (criação):** gera secret única via `crypto.randomBytes(32).toString('hex')` (ex.: `whsec_<64 hex>`), persiste em `webhooks` e retorna o recurso criado **exibindo `secret` apenas nessa resposta**.
4. **Edição (`PATCH`) e remoção (`DELETE`):** `PATCH` permite alterar `url` (revalidando `https:`), `events` e `active` sem retornar nem alterar a secret; `DELETE` verifica existência (`WEBHOOK_NOT_FOUND` se ausente) e remove a configuração.
5. **Rotação de secret (`POST /api/v1/webhooks/:id/rotate-secret`):** valida existência do webhook, move `secret` atual para `previousSecret`, grava `previousSecretExpiresAt = now + 24h`, gera nova `secret` única, atualiza `webhooks` atomicamente e retorna a nova `secret` junto de `previousSecretExpiresAt`.

#### Fluxo 2 — Criação do Evento na Outbox (Extensão de `OrderService.changeStatus`)
1. **Transação principal (`src/modules/orders/order.service.ts`):** `OrderService.changeStatus` abre `this.prisma.$transaction(async (tx) => ...)`, carrega o pedido, valida `canTransition(from, to)` (`src/modules/orders/order.status.ts`), executa `debitStock` ou `replenishStock`, atualiza `orders.status` e grava `order_status_history`.
2. **Chamada desacoplada na mesma transação:** antes do commit, `OrderService.changeStatus` chama `publishWebhookEvent(tx, refreshedOrder, from, to)`.
   - *Nota sobre `OrderService.create`:* `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #7)]`: apenas `OrderService.changeStatus` dispara eventos `order.status_changed`; `OrderService.create` (status inicial `PENDING` sem `fromStatus`) não emite evento salvo decisão contrária dos revisores.
3. **Filtragem na inserção:** com o próprio `tx`, `publishWebhookEvent` busca webhooks ativos do `customerId` cujo array `events` contenha `toStatus`. Sem assinantes, retorna sem inserir linhas na outbox.
4. **Snapshot e validação de `64KB`:** para cada webhook assinante, gera UUID v4 (`eventId`), monta o JSON enxuto (sem `items`) e verifica `Buffer.byteLength(JSON.stringify(payload), 'utf8') <= 65536`. Se exceder `64KB`, lança `WebhookPayloadTooLargeError` (`WEBHOOK_PAYLOAD_TOO_LARGE` / `422`), causando **rollback atômico** de toda a transação do pedido.
5. **Inserção atômica:** persiste os eventos em `webhook_outbox` (`status = PENDING`, `attempts = 0`, `nextRetryAt = null`) via `tx.webhookOutbox.createMany(...)` antes do commit final.

#### Fluxo 3 — Processamento pelo Worker (Polling de 2s e Entrega HTTPS)
1. **Loop de polling (`src/worker.ts` → `webhook.processor.ts` — novos, a criar):** a cada `2000ms` (agendado após concluir o ciclo anterior para evitar sobreposição em *single-worker*), consulta o próximo lote pequeno (`[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #5)]`: `BATCH_SIZE = 20`) onde `status = PENDING` e (`nextRetryAt IS NULL` ou `nextRetryAt <= NOW()`), ordenado por `createdAt ASC`.
2. **Transição para `PROCESSING`:** marca os registros selecionados com `status = PROCESSING` e `lockedAt = NOW()`.
3. **Envio HTTPS assinado (sequencial por `createdAt`):** para cada evento do lote:
   - Carrega a configuração do `webhook` (`url`, `secret`, `previousSecret`, `previousSecretExpiresAt`); se a secret estiver ausente, registra `WEBHOOK_SECRET_REQUIRED` e trata como falha permanente.
   - Serializa o snapshot em string UTF-8 exata e calcula `HMAC-SHA256` (`X-Signature`), incluindo a assinatura da `previousSecret` enquanto `previousSecretExpiresAt > NOW()`.
   - Executa `POST <webhook.url>` via `fetch` nativo do Node 20 com `signal: AbortSignal.timeout(10_000)` e os headers `Content-Type`, `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id`.
4. **Confirmação de entrega:** ao receber resposta HTTP `2xx` (`[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #6)]`), grava `webhook_deliveries` (`success = true`, `httpStatus`, `requestPayload`, `responseBody`, `durationMs`) e atualiza `webhook_outbox` para `status = DELIVERED`, `deliveredAt = NOW()`, `lockedAt = null`, `lastError = null` na mesma transação.

#### Fluxo 4 — Retry com Backoff Exponencial e Movimentação para DLQ
1. **Registro de falha:** qualquer erro de rede/DNS/TLS, estouro do timeout de `10s` ou status HTTP fora de `2xx` grava a tentativa em `webhook_deliveries` (`success = false`, `httpStatus` ou `null`, `responseBody`, `errorMessage`, `durationMs`).
2. **Agendamento de retry ou envio para DLQ:**
   - Incrementa `nextAttempts = event.attempts + 1`.
   - Se a falha for retentável (timeout, erro de rede, `5xx`, `408`, `429` — `[Premissa técnica — Questão #6]`) e houver intervalo restante em `[1m, 5m, 30m, 2h, 12h]`: atualiza `webhook_outbox` para `status = PENDING`, `attempts = nextAttempts`, `nextRetryAt = NOW() + intervalo`, `lockedAt = null`, `lastError`.
   - Esgotadas as tentativas (ou em falha permanente não retentável): em transação atômica, insere em `webhook_dead_letter` (payload, motivo da falha, `attempts` e `failedAt`) e marca `webhook_outbox.status = FAILED`.

#### Fluxo 5 — Replay Manual de DLQ (`ADMIN`)
1. **Autorização (API):** `POST /api/v1/admin/webhooks/dead-letter/:id/replay` executa `authenticate` e `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`), retornando `403 FORBIDDEN` para `OPERATOR`.
2. **Validação:** busca o registro em `webhook_dead_letter` (`WEBHOOK_DEAD_LETTER_NOT_FOUND` / `404` se ausente) e confirma a existência do webhook (`WEBHOOK_NOT_FOUND` / `404` se removido).
3. **Reenfileiramento atômico:** em transação Prisma, recoloca o evento correspondente na `webhook_outbox` como `PENDING`, `attempts = 0`, `nextRetryAt = null`, `lockedAt = null`, `lastError = null` (preservando o mesmo `X-Event-Id` para deduplicação no cliente) e atualiza `webhook_dead_letter` (`replayedAt`, `replayedById = req.user.id`, `replayCount + 1`).
4. **Log de auditoria obrigatório:** grava log estruturado no `Pino` identificando `adminUserId`, `adminEmail`, `deadLetterId`, `outboxId`, `eventId`, `webhookId` e `requestId`.

---

### 4.3 Diagramas Técnicos (Mermaid)

#### Máquina de Estados do Evento (`WebhookOutboxStatus` e DLQ)
```mermaid
stateDiagram-v2
    [*] --> PENDING: OrderService.changeStatus\n(publishWebhookEvent na transação)
    PENDING --> PROCESSING: Worker seleciona lote\n(polling 2s, nextRetryAt <= NOW)
    PROCESSING --> DELIVERED: HTTP 2xx em <= 10s\n(registra webhook_deliveries)
    PROCESSING --> PENDING: Falha retentável / Timeout 10s\n(agenda backoff 1m/5m/30m/2h/12h)
    PROCESSING --> PENDING: Crash recovery (lease expirado)
    PROCESSING --> FAILED: 5 retries esgotados ou falha permanente\n(move para webhook_dead_letter)
    FAILED --> PENDING: POST /api/v1/admin/webhooks/dead-letter/:id/replay\n(ADMIN + log de auditoria)
    DELIVERED --> [*]
```

#### Fluxo Técnico do Worker (Polling, Assinatura, Retry, DLQ e Replay)
```mermaid
sequenceDiagram
    participant W as Worker (src/worker.ts)
    participant DB as MySQL (Prisma)
    participant B2B as Endpoint HTTPS Cliente
    participant API as API OMS (Admin)
    participant Log as Pino Logger

    loop A cada 2000ms (single-worker)
        W->>DB: SELECT webhook_outbox WHERE status=PENDING AND (nextRetryAt IS NULL OR nextRetryAt<=NOW) ORDER BY createdAt ASC LIMIT 20
        DB-->>W: Lote de eventos pendentes
        W->>DB: UPDATE webhook_outbox SET status=PROCESSING, lockedAt=NOW
        loop Para cada evento (sequencial por createdAt)
            W->>W: Calcula HMAC-SHA256(secret, rawPayload)
            W->>B2B: POST https://... (X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id | timeout 10s)
            alt HTTP 2xx
                B2B-->>W: 200 OK
                W->>DB: TX: INSERT webhook_deliveries(success=true) + UPDATE outbox SET status=DELIVERED
                W->>Log: logger.info('webhook_delivery_succeeded')
            else Timeout 10s / Erro Rede / HTTP 5xx
                B2B--xW: Falha ou Timeout
                W->>DB: INSERT webhook_deliveries(success=false, error, durationMs)
                alt Tentativas restantes (1m, 5m, 30m, 2h, 12h)
                    W->>DB: UPDATE outbox SET status=PENDING, attempts+1, nextRetryAt=NOW+backoff
                    W->>Log: logger.warn('webhook_delivery_failed')
                else Limite esgotado
                    W->>DB: TX: INSERT webhook_dead_letter + UPDATE outbox SET status=FAILED
                    W->>Log: logger.error('webhook_moved_to_dlq')
                end
            end
        end
    end

    opt Replay manual por ADMIN
        API->>DB: Valida dead_letter + TX: reabre outbox como PENDING e atualiza replayedById
        API->>Log: logger.info({ action: 'webhook_dlq_replay', adminUserId, deadLetterId, eventId })
    end
```

---

## 5. Contratos Públicos

### 5.1 Convenções Gerais da API
- **Base path:** `/api/v1` (montado em `src/app.ts` via `buildApiRouter` em `src/routes/index.ts`). `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #2)]`: o namespace administrativo fica montado sob `/api/v1/admin/webhooks/...` mantendo o prefixo único `/api/v1`.
- **Autenticação:** `Authorization: Bearer <jwt>` obrigatório em todos os endpoints. No CRUD e no histórico, qualquer role autenticada (`ADMIN` ou `OPERATOR`) é aceita na v1; no replay de DLQ, apenas `ADMIN`.
- **Localização de `customer_id`:** `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #2)]`: enviado no body em `POST /api/v1/webhooks` e como query obrigatória em `GET /api/v1/webhooks?customer_id=<uuid>`, espelhando `GET /api/v1/orders?customerId=...`.
- **Envelope de respostas:**
  - `POST` retorna `201 Created` com o recurso diretamente (padrão de `OrderController.create`);
  - `GET` de listagem retorna `200 OK` com `PaginatedResponse<T>` (`{ data, pagination }` via `src/shared/http/response.ts`);
  - `PATCH` retorna `200 OK` com o recurso atualizado diretamente;
  - `DELETE` retorna `204 No Content` sem corpo;
  - Erros seguem `src/middlewares/error.middleware.ts`: `{ "error": { "code": "WEBHOOK_*", "message": "...", "details": ... } }`.
- **Limites e timeouts:** payload de entrada da API segue `express.json({ limit: '1mb' })` (`src/app.ts`); evento outbound tem teto rígido de **`64KB`** e timeout de **`10s`**. Não há *rate limiting* de saída na v1.
- **Compatibilidade entre versões:** todos os endpoints de webhooks são aditivos sob `/api/v1`, sem impacto em nenhum contrato existente.

---

### 5.2 Endpoints HTTP (7 Endpoints)

#### 1. `POST /api/v1/webhooks` — Cadastrar Webhook
- **Auth:** JWT (`ADMIN` ou `OPERATOR`).
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`.
- **Request (exemplo):**
```json
{
  "customer_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "url": "https://webhooks.atlascomercial.com.br/orders",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```
- **Response `201 Created` (`secret` retornada apenas na criação e na rotação):**
```json
{
  "id": "11111111-2222-4333-8444-555555555555",
  "customer_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "url": "https://webhooks.atlascomercial.com.br/orders",
  "secret": "whsec_9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-12-15T18:30:00.000Z",
  "updatedAt": "2026-12-15T18:30:00.000Z"
}
```
- **Status codes:** `201 Created`, `400 Bad Request` (`VALIDATION_ERROR`, `WEBHOOK_INVALID_URL`, `WEBHOOK_INVALID_STATUS_FILTER`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_CUSTOMER_NOT_FOUND`).

---

#### 2. `GET /api/v1/webhooks` — Listar Webhooks de um Cliente
- **Auth:** JWT (`ADMIN` ou `OPERATOR`).
- **Headers:** `Authorization: Bearer <token>`.
- **Query params:** `customer_id` (UUID obrigatório — `[Premissa técnica — Questão #2]`), `active` (`true|false`, opcional), `page` (default `1`), `pageSize` (default `20`, max `100`).
- **Request (exemplo):** `GET /api/v1/webhooks?customer_id=7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d&page=1&pageSize=20`
- **Response `200 OK` (nunca expõe `secret` nem `previousSecret`):**
```json
{
  "data": [
    {
      "id": "11111111-2222-4333-8444-555555555555",
      "customer_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
      "url": "https://webhooks.atlascomercial.com.br/orders",
      "events": ["PAID", "SHIPPED", "DELIVERED"],
      "active": true,
      "previousSecretExpiresAt": null,
      "createdAt": "2026-12-15T18:30:00.000Z",
      "updatedAt": "2026-12-15T18:30:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```
- **Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`.

---

#### 3. `PATCH /api/v1/webhooks/:id` — Editar Webhook
- **Auth:** JWT (`ADMIN` ou `OPERATOR`).
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`.
- **Request (exemplo — atualização parcial, ao menos 1 campo obrigatório):**
```json
{
  "url": "https://api.atlascomercial.com.br/v2/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true
}
```
- **Response `200 OK` (sem expor `secret`):**
```json
{
  "id": "11111111-2222-4333-8444-555555555555",
  "customer_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "url": "https://api.atlascomercial.com.br/v2/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "previousSecretExpiresAt": null,
  "createdAt": "2026-12-15T18:30:00.000Z",
  "updatedAt": "2026-12-15T18:45:00.000Z"
}
```
- **Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`, `WEBHOOK_INVALID_URL`, `WEBHOOK_INVALID_STATUS_FILTER`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

#### 4. `DELETE /api/v1/webhooks/:id` — Remover Webhook
- **Auth:** JWT (`ADMIN` ou `OPERATOR`).
- **Headers:** `Authorization: Bearer <token>`.
- **Request (exemplo):** `DELETE /api/v1/webhooks/11111111-2222-4333-8444-555555555555` *(sem body)*.
- **Response:** `204 No Content` *(corpo vazio)*.
- **Semântica:** `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #8)]`: eventos ainda `PENDING` na outbox do webhook removido são encerrados como `FAILED` para impedir disparos póstumos, preservando registros já persistidos em `webhook_dead_letter`.
- **Status codes:** `204 No Content`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

#### 5. `POST /api/v1/webhooks/:id/rotate-secret` — Rotacionar Secret (*Grace Period* de 24h)
- **Auth:** JWT (`ADMIN` ou `OPERATOR`).
- **Headers:** `Authorization: Bearer <token>`.
- **Request (exemplo):** `POST /api/v1/webhooks/11111111-2222-4333-8444-555555555555/rotate-secret` *(body vazio `{}` ou omitido; rota definida sob `[Premissa técnica — Questão #2]`)*.
- **Response `200 OK`:**
```json
{
  "id": "11111111-2222-4333-8444-555555555555",
  "secret": "whsec_4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a",
  "previousSecretExpiresAt": "2026-12-16T18:50:00.000Z",
  "rotatedAt": "2026-12-15T18:50:00.000Z"
}
```
- **Semântica:** gera nova secret única, move a anterior para `previousSecret` com validade paralela de 24h e descarta qualquer secret mais antiga anterior.
- **Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

#### 6. `GET /api/v1/webhooks/:id/deliveries` — Consultar Histórico de Entregas
- **Auth:** JWT (`ADMIN` ou `OPERATOR`).
- **Headers:** `Authorization: Bearer <token>`.
- **Query params:** `page` (default `1`), `pageSize` (default `20`, máximo `100` — `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #8)]`: paginação padrão sobre os 100 registros mais recentes ordenados por `createdAt DESC`).
- **Request (exemplo):** `GET /api/v1/webhooks/11111111-2222-4333-8444-555555555555/deliveries?page=1&pageSize=20`
- **Response `200 OK`:**
```json
{
  "data": [
    {
      "id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee",
      "eventId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "attempt": 1,
      "success": true,
      "httpStatus": 200,
      "payload": {
        "event_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
        "event_type": "order.status_changed",
        "timestamp": "2026-12-15T18:55:00.120Z",
        "order_id": "9c8d7e6f-5a4b-4c3d-8e2f-1a0b9c8d7e6f",
        "order_number": "ORD-000142",
        "from_status": "PAID",
        "to_status": "SHIPPED",
        "customer_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
        "total_cents": 154900
      },
      "response": "{\"received\":true}",
      "errorMessage": null,
      "durationMs": 184,
      "createdAt": "2026-12-15T18:55:01.950Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```
- **Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

#### 7. `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — Reprocessar Evento da DLQ (`ADMIN`)
- **Auth:** JWT obrigatório com **`requireRole('ADMIN')`**.
- **Headers:** `Authorization: Bearer <admin-token>`.
- **Request (exemplo):** `POST /api/v1/admin/webhooks/dead-letter/99999999-8888-4777-8666-555555555555/replay` *(body vazio `{}` ou omitido)*.
- **Response `202 Accepted`:**
```json
{
  "deadLetterId": "99999999-8888-4777-8666-555555555555",
  "outboxId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "eventId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "status": "PENDING",
  "replayedBy": "33333333-4444-4555-8666-777777777777",
  "replayedAt": "2026-12-15T19:10:00.000Z"
}
```
- **Semântica:** devolve o evento para `webhook_outbox` como `PENDING` preservando o mesmo `X-Event-Id` (deduplicação pelo cliente) e registra log estruturado de auditoria no `Pino`.
- **Status codes:** `202 Accepted`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `403 Forbidden` (quando role != `ADMIN`), `404 Not Found` (`WEBHOOK_DEAD_LETTER_NOT_FOUND`, `WEBHOOK_NOT_FOUND`).

---

### 5.3 Contrato de Entrega Outbound (Plataforma → Cliente B2B)
- **Método e protocolo:** `POST` exclusivamente sobre `https://...`
- **Timeout:** `10s`
- **Tamanho máximo do corpo:** `64KB` (`65536` bytes UTF-8)

#### Headers obrigatórios enviados pelo worker
| Header | Valor / Formato | Finalidade |
| --- | --- | --- |
| `Content-Type` | `application/json` | Tipo do corpo JSON |
| `X-Event-Id` | UUID v4 (ex.: `f47ac10b-58cc-4372-a567-0e02b2c3d479`) | Identificador único para deduplicação *at-least-once* |
| `X-Signature` | `sha256=<hex>` *(ou lista separada por vírgula no grace period)* | Assinatura `HMAC-SHA256` sobre o corpo bruto da requisição |
| `X-Timestamp` | Timestamp ISO 8601 UTC (ou epoch em segundos) do envio | Permite ao cliente detectar *replay attacks* |
| `X-Webhook-Id` | UUID v4 do cadastro do webhook | Identifica qual endpoint cadastrado recebeu a notificação |

#### Payload JSON enxuto (sem `items`)
```json
{
  "event_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-15T18:55:00.120Z",
  "order_id": "9c8d7e6f-5a4b-4c3d-8e2f-1a0b9c8d7e6f",
  "order_number": "ORD-000142",
  "from_status": "PAID",
  "to_status": "SHIPPED",
  "customer_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "subtotal_cents": 160000,
  "discount_cents": 5100,
  "total_cents": 154900
}
```
> *Nota:* `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #7)]`: `subtotal_cents` e `discount_cents` acompanham `total_cents` como "campos básicos da order" existentes em `Order` (`prisma/schema.prisma`), mantendo `items` excluído (o cliente consulta `GET /api/v1/orders/:id` se precisar dos itens).

#### Cálculo da assinatura `HMAC-SHA256` e *Grace Period* (24h)
- Cálculo base: `hmac_hex = crypto.createHmac('sha256', secret).update(rawBodyUtf8).digest('hex')`.
- **Operação normal:** `X-Signature: sha256=<hmac_ativa>`.
- **Durante *grace period* de 24h (`previousSecretExpiresAt > NOW()`):** `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #4)]`: o worker envia ambas as assinaturas separadas por vírgula (`X-Signature: sha256=<hmac_ativa>,sha256=<hmac_anterior>`), e o cliente valida em tempo constante (`timingSafeEqual`) se alguma corresponde à sua chave atual. Permanece pendente de confirmação com a Segurança (Questão #4) se `X-Timestamp` comporá o cálculo do HMAC ou permanecerá apenas como header auxiliar.

---

### 5.4 Assinatura de Interface Interna Crítica
Função pura recebendo apenas o contexto transacional `tx` para evitar injetar `WebhookRepository` em `OrderService` ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)):

```ts
import type { OrderStatus, Prisma } from '@prisma/client';

export type WebhookOrderSnapshotSource = {
  id: string;
  orderNumber: string;
  customerId: string;
  subtotalCents: number;
  discountCents: number;
  totalCents: number;
};

export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: WebhookOrderSnapshotSource,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void>;
```

---

## 6. Matriz de Erros Previstos (`WEBHOOK_*`)

Todos os erros do domínio herdam de `AppError` (`src/shared/errors/app-error.ts`), utilizam o prefixo obrigatório **`WEBHOOK_`** e são serializados automaticamente pelo `errorMiddleware` (`src/middlewares/error.middleware.ts`).

| Código (`WEBHOOK_*`) | Status HTTP | Classe / Origem (`AppError`) | Cenário de Ocorrência | Tratamento e Comportamento Esperado |
| --- | :---: | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` *(literal da reunião)* | `404` | `WebhookNotFoundError extends AppError` | `PATCH`, `DELETE`, `rotate-secret`, `deliveries` ou replay para `webhookId` inexistente | Retorna `404` no envelope padrão; nenhuma alteração persistida |
| `WEBHOOK_INVALID_URL` *(literal da reunião)* | `400` | `WebhookInvalidUrlError extends AppError` | Cadastro ou edição com URL malformada ou esquema diferente de `https:` (ex.: `http://`) | Rejeita imediatamente antes da persistência; nenhuma URL não-HTTPS é salva |
| `WEBHOOK_SECRET_REQUIRED` *(literal da reunião)* | `500` / interno | `WebhookSecretRequiredError extends AppError` | Invariante violada: tentativa de assinatura/envio de webhook sem `secret` válida persistida | Bloqueia envio não assinado; worker registra erro em log e move evento para DLQ |
| `WEBHOOK_INVALID_STATUS_FILTER` *(convenção)* | `400` | `WebhookInvalidStatusFilterError extends AppError` | Lista `events` vazia ou com valor fora do enum `OrderStatus` | Rejeita na validação do cadastro/edição com detalhes dos valores inválidos |
| `WEBHOOK_CUSTOMER_NOT_FOUND` *(convenção)* | `404` | `WebhookCustomerNotFoundError extends AppError` | `POST /api/v1/webhooks` com `customer_id` inexistente em `customers` | Rejeita antes de gerar secret ou gravar registro |
| `WEBHOOK_PAYLOAD_TOO_LARGE` *(derivado do limite 64KB)* | `422` | `WebhookPayloadTooLargeError extends AppError` | Snapshot renderizado em `publishWebhookEvent` excede `65536` bytes (`64KB`) | Falha explícita **sem truncar**; dispara rollback completo de `OrderService.changeStatus` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` *(convenção)* | `404` | `WebhookDeadLetterNotFoundError extends AppError` | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` com ID inexistente na DLQ | Retorna `404` sem alterar a outbox |
| `WEBHOOK_DELIVERY_TIMEOUT` *(interno do worker)* | N/A | Código de motivo em `webhook_deliveries` / `webhook_dead_letter` | Endpoint do cliente excede timeout de `10s` | Conta como falha retentável e agenda próximo backoff (ou DLQ na última tentativa) |
| `WEBHOOK_DELIVERY_FAILED` *(interno do worker)* | N/A | Código de motivo em `webhook_deliveries` / `webhook_dead_letter` | Erro de rede/TLS ou resposta HTTP de erro do cliente | Registra em `webhook_deliveries` e aplica política de retry/DLQ |

> **Integração com `validate.middleware.ts`:** como `validate` (`src/middlewares/validate.middleware.ts`) converte `ZodError` em `ValidationError` (`code: 'VALIDATION_ERROR'`), a validação de protocolo `https:` deve lançar `WebhookInvalidUrlError` (`WEBHOOK_INVALID_URL`) no `WebhookService` (ou via mapeamento específico) para emitir exatamente o código `WEBHOOK_INVALID_URL`.

### Invariantes de domínio
1. **Atomicidade pedido ↔ outbox:** mudança de status com ao menos um webhook assinante nunca confirma sem inserir na `webhook_outbox`.
2. **Isolamento de falhas externas:** erro HTTP, timeout ou indisponibilidade do cliente nunca gera rollback na mudança de status do pedido.
3. **TLS obrigatório:** nenhuma URL `http://` pode ser persistida em `webhooks`.
4. **Sem truncamento de evento:** payload `> 64KB` falha explicitamente com `WEBHOOK_PAYLOAD_TOO_LARGE`.
5. **Confidencialidade da secret:** `secret` só é retornada na criação (`POST /api/v1/webhooks`) e na rotação (`POST /api/v1/webhooks/:id/rotate-secret`), jamais em `GET`, `PATCH` ou logs.

---

## 7. Estratégias de Resiliência

### 7.1 Timeout HTTP
- Toda requisição outbound executada pelo worker usa timeout rígido de **`10s`** (`AbortSignal.timeout(10_000)` no `fetch` nativo do Node 20).
- Estouro de timeout aborta a chamada, grava `WEBHOOK_DELIVERY_TIMEOUT` em `webhook_deliveries` e entra no fluxo de retry.

### 7.2 Retries e Backoff Exponencial
- **Progressão acordada:** **`1m` (`60s`), `5m` (`300s`), `30m` (`1800s`), `2h` (`7200s`), `12h` (`43200s`)** — janela total próxima de **15 horas** (absorvendo janelas de manutenção planejada de `~2h` já observadas em clientes).
- **Contagem de tentativas:** `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #6)]`: adota-se **1 tentativa inicial imediata + 5 retries** utilizando integralmente os 5 intervalos (alternativa de 1 inicial + 4 retries pendente de confirmação com Diego e Bruno).
- **Classificação de códigos HTTP:** `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #6)]`:
  - **Sucesso:** `2xx` (`200`–`299`);
  - **Retentável:** timeout (`10s`), erro de rede/DNS/TLS, `408 Request Timeout`, `429 Too Many Requests` e `5xx` (`500`–`599`);
  - **Falha permanente direta para DLQ:** demais `4xx` (ex.: `400`, `401`, `403`, `404`, `410`) e redirects não seguidos (`redirect: 'manual'`), evitando retentativas improdutivas por 15h em erro definitivo do receptor.

### 7.3 Dead Letter Queue (DLQ) e Replay Manual
- Esgotadas as tentativas (ou em falha permanente), o worker move o evento atomicamente para `webhook_dead_letter` (payload, `failureReason`, `attempts`, `failedAt`) e marca `webhook_outbox.status = FAILED`.
- O reprocessamento ocorre manualmente via `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (`ADMIN` + auditoria), recolocando o evento em `PENDING` com `attempts = 0` e mesmo `X-Event-Id`.

### 7.4 Política de Fallback e Itens Adiados na v1
- **Notificação por e-mail como fallback de falha** e ***rate limiting* de saída** foram explicitamente adiados / mantidos fora de escopo na v1.
- Na v1, a recuperação operacional apoia-se no backoff de `~15h`, no isolamento em `webhook_dead_letter`, na consulta do histórico em `GET /api/v1/webhooks/:id/deliveries` e no replay manual administrativo.

### 7.5 Recuperação de Falhas do Worker (*Crash Recovery*) e *Graceful Shutdown*
- **Desligamento gracioso:** seguindo `src/server.ts` (`SIGINT` e `SIGTERM`), `src/worker.ts` interrompe o agendamento de novos ciclos de polling, aguarda a conclusão do evento em voo (limitado ao timeout de `10s`), executa `await prisma.$disconnect()` e encerra com código `0`.
- **Recuperação de eventos interrompidos em `PROCESSING`:** `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #5)]`: no início do ciclo de polling, registros com `status = PROCESSING` e `lockedAt < NOW() - 60s` (lease superior ao timeout de `10s`) são devolvidos para `status = PENDING`, `lockedAt = null`, evitando eventos travados após queda abrupta do processo — compatível com a entrega *at-least-once*.

---

## 8. Observabilidade

A observabilidade da feature apoia-se integralmente nos **logs estruturados via `Pino`**, reutilizando a infraestrutura de logging já existente no repositório sem introduzir novas bibliotecas.

### 8.1 Reuso do Logger `Pino` e Identificação de Serviço
- **Reuso obrigatório:** utilizar `src/shared/logger/index.ts` tanto na API quanto no worker (nenhuma nova biblioteca de logging é adicionada).
- **Diferenciação de serviço (`base.service`):** parametrizar `createLogger(serviceName)` em `src/shared/logger/index.ts` (hoje fixo em `service: 'order-management-api'`) para identificar separadamente os logs da API (`order-management-api`) e do worker (`order-management-webhook-worker`).
- **Correlação HTTP existente:** aproveitar o `X-Request-Id` (`req.id`) já injetado por `src/middlewares/request-logger.middleware.ts` nos logs de criação/edição/rotação de webhooks, enfileiramento na outbox e replay administrativo.

### 8.2 Eventos de Log Estruturados e Auditoria Obrigatória
- **Auditoria obrigatória de replay de DLQ (`ADMIN`):** `POST /api/v1/admin/webhooks/dead-letter/:id/replay` deve emitir obrigatoriamente `logger.info` registrando quem acionou o replay:
  - Campos: `action: 'webhook_dlq_replay'`, `adminUserId` (`req.user.id`), `adminEmail` (`req.user.email`), `deadLetterId`, `outboxId`, `eventId`, `webhookId` e `requestId` (`req.id`).
- **Eventos estruturados do ciclo de vida dos webhooks:**
  - `webhook_outbox_enqueued` (`info`): `orderId`, `customerId`, `toStatus`, `enqueuedCount`, `requestId`;
  - `webhook_delivery_succeeded` (`info`): `eventId`, `outboxId`, `webhookId`, `attempt`, `httpStatus`, `durationMs`;
  - `webhook_delivery_failed` (`warn`): `eventId`, `outboxId`, `webhookId`, `attempt`, `httpStatus`, `durationMs`, `nextRetryAt`, `errorMessage`;
  - `webhook_moved_to_dlq` (`error`): `eventId`, `outboxId`, `webhookId`, `attempts`, `failureReason`;
  - `worker_started` / `worker_shutdown_initiated` (`info`): ciclo de vida do processo worker (no padrão de `src/server.ts`).

### 8.3 Proteção Obrigatória de Dados Sensíveis (`redactPaths`)
- Estender obrigatoriamente `redactPaths` em `src/shared/logger/index.ts` antes do deploy para mascarar credenciais e assinaturas de webhooks com `[REDACTED]`:
  - `'*.secret'`, `'*.previousSecret'`, `'req.headers["x-signature"]'`, `'headers["X-Signature"]'` e `'headers["x-signature"]'`.
- Nunca logar objetos completos da entidade `Webhook`, chaves em texto puro nem cabeçalhos de assinatura brutos.

---

## 9. Dependências e Compatibilidade

### 9.1 Versões Reais da Stack e Infraestrutura
Verificadas diretamente em `package.json`, `tsconfig.json`, `prisma/schema.prisma` e `docker-compose.yml`:

| Componente | Versão Real no Repositório | Uso na Feature de Webhooks |
| --- | --- | --- |
| Node.js | `>=20` (`engines.node`, `@types/node` `20.17.6`, ESM `"type": "module"`) | Runtime da API e do worker; `fetch` + `AbortSignal.timeout(10_000)` e `node:crypto` (`createHmac`, `randomBytes`, `timingSafeEqual`) nativos — **sem novas dependências npm** |
| TypeScript | `5.6.3` (`strict: true`, `noUncheckedIndexedAccess: true`) | Tipagem estrita do módulo `webhooks` e do worker |
| Express | `4.21.1` | Rotas CRUD, histórico e replay administrativo sob `/api/v1` |
| Prisma / `@prisma/client` | `5.22.0` | Migrações aditivas, transações interativas (`Prisma.TransactionClient`) e instância própria de `PrismaClient` no worker |
| MySQL | `8.0` (`mysql:8.0`, `utf8mb4_unicode_ci`) | Persistência das novas tabelas e índices |
| Zod | `3.23.8` | Schemas de validação de entrada (`validate` middleware) |
| Pino | `9.5.0` | Logs estruturados na API e no worker |
| `jsonwebtoken` | `9.0.2` | Validação JWT em `authenticate` / `requireRole` |
| `uuid` | `11.0.3` | Geração de `X-Event-Id` (UUID v4) |

### 9.2 Impactos em Interfaces Existentes e Garantias de Retrocompatibilidade
- **Contratos HTTP existentes:** **100% retrocompatíveis**. Nenhuma rota, payload ou status code de `/api/v1/auth`, `/users`, `/customers`, `/products` ou `/orders` sofre quebra.
- **Banco de dados:** migrações Prisma são **estritamente aditivas**, preservando todas as tabelas e colunas existentes.
- **Transação de `PATCH /api/v1/orders/:id/status`:** acrescenta uma consulta indexada em `webhooks(customerId, active)` e, quando houver assinantes, inserção em `webhook_outbox` dentro da mesma transação Prisma.
- **Variáveis de ambiente (`src/config/env.ts`):** `env.ts` hoje exige `JWT_SECRET` no carregamento global; o worker compartilha `DATABASE_URL` e `LOG_LEVEL`, demandando manter o `.env` compartilhado ou separar a validação de variáveis exclusivas da API e do worker.

---

## 10. Integração com o Sistema Existente

### 10.1 Mapa de Integração com Arquivos Reais Existentes `(existente)`

| Arquivo Real `(existente)` | Papel Atual no OMS | Como o Módulo de Webhooks Integra / Estende |
| --- | --- | --- |
| `src/modules/orders/order.service.ts` | Executa `OrderService.changeStatus` em `this.prisma.$transaction(async (tx) => ...)` atualizando pedido, histórico e estoque | **Estender:** ao final da transação de `changeStatus` (após `tx.orderStatusHistory.create` e refresh do pedido), invocar `await publishWebhookEvent(tx, refreshed, from, to)` passando apenas `tx` e o snapshot, sem injetar `WebhookRepository` em `OrderService` |
| `src/modules/orders/order.status.ts` | Centraliza `OrderStatus`, `canTransition`, `shouldDebitStock` e `shouldReplenishStock` | **Reutilizar:** usar o enum `OrderStatus` como referência de domínio na validação dos status assináveis em `events` |
| `src/routes/index.ts` | Monta as rotas dos 5 módulos existentes em `buildApiRouter(controllers)` | **Estender:** incluir `webhooks: WebhookController` em `Controllers` e montar `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))` e `router.use('/admin/webhooks', buildAdminWebhookRouter(controllers.webhooks))` |
| `src/app.ts` | Instancia repositórios, serviços e controladores em `buildControllers(prisma)` e registra `/api/v1`, `requestLogger` e `errorMiddleware` | **Estender:** instanciar `WebhookRepository`, `WebhookService` e `WebhookController` em `buildControllers(prisma)` e passá-los a `buildApiRouter` |
| `src/shared/errors/app-error.ts` | Classe base `AppError(message, statusCode, errorCode, details)` | **Reutilizar:** servir de classe pai direta das classes `WEBHOOK_*` |
| `src/shared/errors/http-errors.ts` | Define `NotFoundError` (fixando `errorCode = 'NOT_FOUND'`), `ConflictError`, `UnprocessableEntityError`, etc. | **Contornar / Estender:** como `NotFoundError` fixa `'NOT_FOUND'`, criar subclasses diretas de `AppError` no módulo de webhooks (ex.: `WebhookNotFoundError` com `404` e `'WEBHOOK_NOT_FOUND'`) ou tornar `code` opcional em `NotFoundError` mantendo retrocompatibilidade |
| `src/middlewares/error.middleware.ts` | Serializa `AppError`, `ZodError` e erros Prisma em `{ error: { code, message, details? } }` | **Reutilizar sem alteração:** toda subclasse de `AppError` com código `WEBHOOK_*` é tratada automaticamente |
| `src/middlewares/auth.middleware.ts` | Exporta `authenticate` (`req.user = { id, email, role }`) e `requireRole(...roles)` | **Reutilizar sem alteração:** `authenticate` em todo o CRUD/histórico (qualquer role na v1) e `authenticate` + `requireRole('ADMIN')` no replay da DLQ |
| `src/middlewares/validate.middleware.ts` | Valida `body`, `query` e `params` via Zod | **Reutilizar:** validar payloads, UUIDs e paginação das rotas de webhooks (em conjunto com a checagem `https:` para emitir `WEBHOOK_INVALID_URL`) |
| `src/shared/http/response.ts` | Helper `paginated(data, page, pageSize, total)` | **Reutilizar sem alteração:** padronizar respostas paginadas de `GET /api/v1/webhooks` e `GET /api/v1/webhooks/:id/deliveries` |
| `src/shared/logger/index.ts` | Cria logger `Pino` com `redactPaths` e `base: { service: 'order-management-api', env }` | **Estender:** adicionar campos de secret e `X-Signature` em `redactPaths` e parametrizar `service` em `createLogger(serviceName)` |
| `src/middlewares/request-logger.middleware.ts` | Injeta `X-Request-Id` (`req.id`) e registra `http_request` | **Reutilizar:** propagar `req.id` nos logs de auditoria de replay e enfileiramento na outbox |
| `src/config/database.ts` | Exporta `createPrismaClient()` e instância `prisma` | **Reutilizar:** o worker cria sua própria instância via `createPrismaClient()` no mesmo MySQL |
| `src/config/env.ts` | Valida variáveis de ambiente via Zod (`DATABASE_URL`, `JWT_SECRET`, etc.) | **Estender (opcional) / Reutilizar:** adicionar variáveis opcionais com defaults para o worker (`WEBHOOK_POLL_INTERVAL_MS=2000`, `WEBHOOK_HTTP_TIMEOUT_MS=10000`, `WEBHOOK_BATCH_SIZE=20`) e avaliar desacoplamento de `JWT_SECRET` para o worker |
| `src/server.ts` | Entrypoint da API com bootstrap e *graceful shutdown* (`SIGINT`/`SIGTERM` + `prisma.$disconnect()`) | **Referência de padrão:** replicar bootstrap e *graceful shutdown* no entrypoint separado do worker |
| `prisma/schema.prisma` | Models atuais (`User`, `Customer`, `Product`, `Order`, `OrderItem`, `OrderStatusHistory`) | **Estender:** adicionar `WebhookOutboxStatus`, `Webhook`, `WebhookOutbox`, `WebhookDelivery` e `WebhookDeadLetter` com PK UUID `@db.Char(36)` |
| `package.json` | Scripts `dev`, `build`, `start`, `db:migrate`, `test` | **Estender:** adicionar `"worker": "node --env-file=.env dist/worker.js"` (e `"worker:dev": "tsx watch --env-file=.env src/worker.ts"`) |

### 10.2 Estrutura de Novos Arquivos Propostos `(novo — a criar)`
Seguindo a estrutura modular dos domínios existentes em `src/modules/` ([ADR-006](./adrs/ADR-006-reuso-de-padroes-do-projeto.md)):

- `src/worker.ts` **(novo — a criar):** entrypoint independente do processo worker (instancia `PrismaClient` via `createPrismaClient()`, cria logger do worker, inicia polling de `2s` e trata `SIGINT`/`SIGTERM`).
- `src/modules/webhooks/webhook.routes.ts` **(novo — a criar):** `buildWebhookRouter` (CRUD, rotação e deliveries) e `buildAdminWebhookRouter` (replay DLQ com `requireRole('ADMIN')`).
- `src/modules/webhooks/webhook.controller.ts` **(novo — a criar):** adaptação HTTP entre Express e `WebhookService`.
- `src/modules/webhooks/webhook.service.ts` **(novo — a criar):** regras de negócio (CRUD, validação `https:`, geração/rotação de secret com 24h, consulta de entregas e replay manual auditado).
- `src/modules/webhooks/webhook.repository.ts` **(novo — a criar):** persistência Prisma em `webhooks`, `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter`.
- `src/modules/webhooks/webhook.schemas.ts` **(novo — a criar):** schemas Zod para criação, edição, listagem, parâmetros `:id` e paginação de entregas.
- `src/modules/webhooks/webhook.processor.ts` **(novo — a criar)** *(ou `webhook.worker.ts`)*: loop de polling, assinatura `HMAC-SHA256`, disparo HTTPS com timeout de `10s`, backoff exponencial (`1m / 5m / 30m / 2h / 12h`), movimentação para DLQ e *crash recovery*.
- Módulos auxiliares internos **(novos — a criar, conforme convenção do repositório):** classes de erro `WEBHOOK_*` herdando de `AppError` (ex.: `webhook.errors.ts`) e função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` (ex.: `webhook.publisher.ts`).

---

## 11. Critérios de Aceite Técnicos

### Funcional
- [ ] `POST /api/v1/webhooks` cadastra webhook com URL `https`, lista de status válidos e `customer_id`, retornando `201` com `secret` única gerada pela plataforma.
- [ ] `GET /api/v1/webhooks`, `PATCH /api/v1/webhooks/:id` e `DELETE /api/v1/webhooks/:id` exigem JWT válido e nunca expõem `secret` nem `previousSecret`.
- [ ] `POST /api/v1/webhooks/:id/rotate-secret` gera nova secret mantendo a anterior válida em paralelo por 24 horas.
- [ ] `OrderService.changeStatus` grava evento na `webhook_outbox` apenas quando existe webhook ativo assinando `toStatus`, com snapshot enxuto sem `items`.
- [ ] `GET /api/v1/webhooks/:id/deliveries` retorna entregas recentes (até 100) com sucesso/falha, payload, response e tempo de resposta.
- [ ] `POST /api/v1/admin/webhooks/dead-letter/:id/replay` restringe acesso à role `ADMIN` (`403` para `OPERATOR`), recoloca evento como `PENDING` e grava log estruturado de auditoria com o administrador executor.

### Performance e Escala
- [ ] Em operação normal com cliente respondendo em `< 1s`, o evento é entregue dentro do SLA de **`< 10s`** (polling de `2s`).
- [ ] Payloads acima de **`64KB`** falham explicitamente com `WEBHOOK_PAYLOAD_TOO_LARGE` sem truncamento.
- [ ] Tabela `webhook_outbox` possui índices sobre `status` e `created_at`.

### Resiliência e Consistência
- [ ] Falha ao inserir na `webhook_outbox` dispara rollback completo da mudança de status em `OrderService.changeStatus` (pedido, histórico e estoque inalterados).
- [ ] Falha ou indisponibilidade do endpoint externo não afeta o resultado da mudança de status do pedido.
- [ ] Timeout HTTP de **`10s`** aborta a chamada e aciona retry; backoff segue `1m / 5m / 30m / 2h / 12h` e move para `webhook_dead_letter` após esgotar as tentativas.
- [ ] Todo envio inclui `X-Event-Id` (UUID imutável), `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`, garantindo entrega *at-least-once*.

### Segurança
- [ ] URLs `http://` são rejeitadas com `400` (`WEBHOOK_INVALID_URL`).
- [ ] Assinatura `HMAC-SHA256` em `X-Signature` é validável com a secret ativa (e com a anterior durante o *grace period* de 24h).
- [ ] `redactPaths` em `src/shared/logger/index.ts` mascara `secret`, `previousSecret` e `X-Signature` em todos os logs.
- [ ] Código de geração de secret e `HMAC-SHA256` aprovado na **revisão obrigatória de Segurança (mínimo de 2 dias úteis com Sofia)** antes do deploy.

### Observabilidade e Operação
- [ ] API e worker utilizam `Pino` (`src/shared/logger/index.ts`) com nomes de serviço distintos, log estruturado de auditoria no replay `ADMIN` e redação de secrets em `redactPaths`.
- [ ] Worker executa como processo separado (`npm run worker`) com instância própria de `PrismaClient` e *graceful shutdown* em `SIGINT`/`SIGTERM` (no padrão de `src/server.ts`).

---

## 12. Riscos e Mitigação

| Prioridade | Risco Técnico | Origem | Probabilidade | Impacto | Direcionamento de Mitigação |
| :---: | --- | --- | :---: | :---: | --- |
| **1** | **Auto-cadastro público permite criar usuário `ADMIN`** (`POST /api/v1/auth/register` aceita `role: ADMIN`), enfraquecendo a proteção do replay manual de DLQ | `src/modules/auth/auth.routes.ts` e `src/modules/auth/auth.schemas.ts` | Alta (se exposto em produção) | Alto | - Sinalizar explicitamente na revisão obrigatória de Segurança (Sofia) antes do deploy;<br>- Restringir a criação de `ADMIN` fora do auto-cadastro público em tarefa dedicada de segurança. |
| **2** | **Vazamento de secrets ou `X-Signature` em logs** (`redactPaths` atual não mascara campos de webhook) | `src/shared/logger/index.ts` | Média | Alto | - Estender `redactPaths` antes de testes com credenciais reais;<br>- Nunca logar objetos completos de `Webhook` nem cabeçalhos de assinatura brutos;<br>- Validar mascaramento durante a revisão de Segurança (2 dias úteis). |
| **3** | **Acesso *cross-customer* no CRUD de webhooks** (JWT em `src/middlewares/auth.middleware.ts` não carrega `customerId` e `User` não possui vínculo com `Customer`) | `src/middlewares/auth.middleware.ts`, `prisma/schema.prisma` + decisão temporária da v1 | Média | Médio/Alto | - Validar aceitação do risco na v1 (Questão #3 do RFC) dado que operadores representam clientes;<br>- Planejar vínculo `User <-> Customer` e restrição de acesso em fase posterior. |
| **4** | **Concorrência em `OrderService.changeStatus` e remoção física em `CustomerService.delete`** (sem lock na transição; exclusão física pode conflitar com FKs de webhooks/outbox) | `src/modules/orders/order.service.ts` e `src/modules/customers/customer.service.ts` | Baixa/Média | Médio | - Fechar política de integridade referencial (Questão #8 do RFC — ex.: `onDelete: Restrict`);<br>- Avaliar controle de concorrência em `changeStatus` para transições simultâneas no mesmo pedido. |
| **5** | **Crescimento contínuo da `webhook_outbox` e deploy acidental de >1 réplica do worker** (arquivamento ~30 dias fora de escopo; múltiplos workers quebram ordenação por `order_id`) | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) e [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) | Média | Médio | - Manter índices compostos `(status, nextRetryAt, createdAt)` para isolar o polling dos registros `DELIVERED`;<br>- Restringir o deploy da v1 a **1 única instância** de `npm run worker`;<br>- Priorizar arquivamento (~30 dias) na próxima fase. |
| **6** | **Clientes B2B sem deduplicação idempotente por `X-Event-Id`** (gerando processamento duplicado em retries ou replays) | [ADR-004](./adrs/ADR-004-entrega-at-least-once-e-event-id.md) | Média | Médio | - Destacar *at-least-once* e uso obrigatório de `X-Event-Id` no portal de desenvolvedor (Marcos);<br>- Disponibilizar exemplos de validação de `X-Signature` e deduplicação para Atlas Comercial, MaxDistribuição e Nova Cargo. |
