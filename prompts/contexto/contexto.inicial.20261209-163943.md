# Contexto Inicial — Sistema de Webhooks de Notificação de Pedidos

> **Escopo:** Diagnóstico arquitetural somente leitura do repositório (`Order Management System`) cruzado com `TRANSCRICAO.md`, servindo de base para os documentos futuros (PRD, RFC, ADRs e FDD).

## 1. Mapa da Arquitetura Atual (Pontos de Gancho no Código)

### Estrutura e Dados

- **Organização modular da API:** A aplicação segue uma arquitetura em camadas por domínio dentro de `src/modules/` (`auth`, `users`, `customers`, `products` e `orders`). Cada módulo separa rotas (`*.routes.ts`), controladores HTTP (`*.controller.ts`), regras de negócio (`*.service.ts`), persistência (`*.repository.ts`) e validação de entrada (`*.schemas.ts`).
- **Fronteira de entrada e composição:** A entrada HTTP da API é montada em `src/app.ts` sob o prefixo `/api/v1` (centralizado em `src/routes/index.ts`), com ponto de entrada do servidor em `src/server.ts`. Atualmente existe apenas um processo executável (API) e **não há namespace `/admin` montado** em `src/routes/index.ts`.
- **Configuração e persistência compartilhada:** A conexão com o MySQL via Prisma fica em `src/config/database.ts` (`createPrismaClient` e instância `prisma`), e a validação de variáveis de ambiente em `src/config/env.ts` (hoje acoplada às variáveis da API, incluindo `JWT_SECRET`).
- **Modelagem relevante em `prisma/schema.prisma`:**
  - **Padrão de identidade:** Todos os modelos de domínio adotam UUID como chave primária (apenas a tabela auxiliar `OrderNumberSequence` usa inteiro sequencial).
  - **Enums de domínio:** `UserRole` (`ADMIN`, `OPERATOR`) e `OrderStatus` (`PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`).
  - **Entidades-âncora para webhooks:**
    - `Customer`: representa os clientes B2B e possui relação com `Order`; será a entidade-pai das configurações de webhook.
    - `Order`: agrega `orderNumber`, `customerId`, `status`, valores monetários (`subtotalCents`, `discountCents`, `totalCents`), itens (`OrderItem`) e histórico (`OrderStatusHistory`).
    - `OrderStatusHistory`: trilha de auditoria das transições de status (`fromStatus`, `toStatus`, `changedAt`, `changedById`, `reason`).
    - `User`: operadores e administradores autenticáveis via API. **Divergência arquitetural relevante:** `User` não possui relacionamento com `Customer`, portanto o sistema atual não modela escopo de acesso por cliente.

### Fluxo Crítico de Pedidos

- **Ponto de entrada:** A alteração de status ocorre via `PATCH /api/v1/orders/:id/status` (`src/modules/orders/order.routes.ts`), autenticado por JWT (sem restrição de role) e roteado por `OrderController.changeStatus` (`src/modules/orders/order.controller.ts`) para `OrderService.changeStatus` (`src/modules/orders/order.service.ts`).
- **Máquina de estados:** Centralizada em `src/modules/orders/order.status.ts`, define transições permitidas (`canTransition`, `allowedTransitions`, `isTerminal`) — de `PENDING` até os estados terminais `DELIVERED` e `CANCELLED` — e regras de movimentação de estoque (`shouldDebitStock` em `PENDING -> PAID`; `shouldReplenishStock` em cancelamentos a partir de `PAID` ou `PROCESSING`).
- **Fronteira transacional e ponto de gancho da outbox:** `OrderService.changeStatus` executa validação de transição, movimentação de estoque, atualização do pedido e registro em `OrderStatusHistory` dentro de uma única transação Prisma (`TxClient`). Esse limite transacional é o ponto exato de inserção atômica na futura tabela de outbox.
- **Divergências e observações arquiteturais:**
  - Em `[09:04] Bruno`, citou-se apenas o decremento de estoque na mudança de status; no código real (`OrderService.changeStatus` e `order.status.ts`), há também reposição de estoque em cancelamentos a partir de `PAID` ou `PROCESSING`.
  - A transação de `OrderService.changeStatus` opera sem lock pessimista ou controle de concorrência otimista em `Order` e `Product`.
  - A criação de pedido (`OrderService.create`) também ocorre em transação e registra o estado inicial `PENDING` em `OrderStatusHistory`, mas fora do fluxo de `changeStatus`.

### Padrões Transversais Reutilizáveis

- **Erros e convenção de códigos (`src/shared/errors/` e `src/middlewares/error.middleware.ts`):**
  - Hierarquia baseada em `AppError`, com subclasses HTTP genéricas (`BadRequestError`, `ValidationError`, `UnauthorizedError`, `ForbiddenError`, `NotFoundError`, `ConflictError`, `UnprocessableEntityError`) e erros específicos de domínio em `UPPER_SNAKE_CASE` (`InvalidStatusTransitionError` / `INVALID_STATUS_TRANSITION`, `InsufficientStockError` / `INSUFFICIENT_STOCK`).
  - O `errorMiddleware` centraliza a serialização de `AppError`, erros de validação Zod e violações conhecidas do Prisma, podendo ser reutilizado diretamente pelo novo módulo.
  - **Lacuna identificada:** `NotFoundError` (`src/shared/errors/http-errors.ts`) fixa o código `NOT_FOUND`, sem aceitar código customizado; para adotar códigos com prefixo `WEBHOOK_` (como `WEBHOOK_NOT_FOUND`), será necessário criar subclasses dedicadas de `AppError` ou estender `NotFoundError`.
- **Validação e paginação (`src/middlewares/validate.middleware.ts` e `src/shared/http/response.ts`):**
  - Middleware genérico `validate` baseado em Zod para `body`, `query` e `params`, além do contrato padrão de paginação (`PaginatedResponse` / `paginated`), ambos prontos para reuso no CRUD e no histórico de entregas.
- **Autenticação e controle de acesso (`src/middlewares/auth.middleware.ts`):**
  - `authenticate` valida o JWT e popula `req.user` apenas com identidade e perfil (`id`, `email`, `role`); `requireRole` restringe rotas por `UserRole` (atualmente aplicado somente em `GET /api/v1/users/:id` em `src/modules/users/user.routes.ts`).
  - **Risco de segurança pré-existente:** `POST /api/v1/auth/register` (`src/modules/auth/auth.routes.ts` e `src/modules/auth/auth.schemas.ts`) é público e permite criar usuários com `role: ADMIN`, o que enfraquece a barreira de privilégio prevista para o endpoint administrativo de replay da DLQ.
- **Logging estruturado (`src/shared/logger/index.ts` e `src/middlewares/request-logger.middleware.ts`):**
  - Logger Pino centralizado com mascaramento de credenciais (`redactPaths`) e rastreamento de requisições via `X-Request-Id` e `userId`.
  - **Lacunas identificadas:** A lista de mascaramento atual não cobre campos de secret ou assinatura de webhooks (risco de vazamento em logs), e o identificador base de serviço está fixo para a API (relevante ao separar o processo do worker).

---

## 2. Síntese da Reunião (`TRANSCRICAO.md`) — O que Entra vs. O que Não Entra

### Problema de Negócio e Metas

- **Dor motivadora:** Três clientes B2B (**Atlas Comercial**, **MaxDistribuição** e **Nova Cargo**) solicitaram formalmente notificações em tempo real para mudanças de status de pedidos (`[09:00] Marcos`). Hoje dependem de polling periódico em `GET /orders`, tornando a integração lenta e custosa (`[09:00] Marcos`).
- **Pressão comercial e prazo:** A Atlas Comercial sinalizou risco de migração para concorrente caso a entrega não ocorra até o fim do trimestre (`[09:00] Marcos`), visando entrega até **fim de novembro** (`[09:45] Marcos`).
- **SLA / Latência aceitável:** Entregas **abaixo de 10 segundos** atendem à expectativa de "tempo real" dos clientes (`[09:02] Marcos`). O time e Produto aceitaram latência mínima de **2 segundos** no pior caso do ciclo de polling (`[09:10] Marcos`, `[09:10] Larissa`).
- **Planejamento acordado:** Estimativa de **3 sprints**, reservando **pelo menos 2 dias úteis** para revisão de segurança pela Sofia antes do deploy (`[09:46] Larissa`, `[09:46] Sofia`, `[09:47] Larissa`, `[09:48] Larissa`).

### Decisões Técnicas Fechadas

1. **Webhooks somente outbound:** Notificações apenas saindo da plataforma para os clientes (`[09:02] Sofia`, `[09:02] Marcos`, `[09:03] Sofia`).
2. **Transactional Outbox no MySQL:** Gravação do evento em tabela `webhook_outbox` dentro da mesma transação SQL de `OrderService.changeStatus`; falha na inserção da outbox implica rollback da mudança de status (`[09:06] Diego`, `[09:08] Larissa`, `[09:40] Bruno`, `[09:41] Diego`, `[09:48] Larissa`).
3. **Integração desacoplada via função pura:** Uso de função pura recebendo o cliente transacional `tx` (ex.: `publishWebhookEvent(tx, order, fromStatus, toStatus)`), sem injetar o repository de webhooks em `OrderService` (`[09:41] Bruno`, `[09:41] Diego`).
4. **Filtro por status na inserção da outbox:** Cada endpoint assina uma lista de status; se nenhum webhook do cliente assina o novo status, nenhum evento é gravado (`[09:33] Marcos`, `[09:34] Bruno`, `[09:34] Diego`).
5. **Snapshot do payload na inserção:** O payload JSON é renderizado e salvo no momento da inserção na outbox, preservando o estado do pedido naquele instante (`[09:51] Bruno`, `[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`).
6. **Chaves UUID e indexação da outbox:** Identificadores em UUID seguindo o padrão do projeto (`[09:51] Diego`, `[09:51] Larissa`); índices no status da outbox (`pendente`, `processando`, `falhou`, `entregue`) e em `created_at` (`[09:08] Diego`).
7. **Worker em processo separado com polling de 2s:** Entry-point dedicado `src/worker.ts` (script `npm run worker`), lógica em `src/modules/webhooks/webhook.worker.ts` (ou `webhook.processor.ts`), conectando ao mesmo MySQL com instância própria de `PrismaClient` (`[09:11] Diego`, `[09:11] Larissa`, `[09:11] Bruno`, `[09:28] Bruno`, `[09:30] Bruno`). Polling em loop a cada **2 segundos**, em batch pequeno, priorizando os eventos pendentes mais antigos (`[09:08] Diego`, `[09:09] Diego`, `[09:10] Larissa`, `[09:48] Larissa`).
8. **Single-worker e ordering implícita por `order_id`:** Operação inicial com um único worker, oferecendo ordering implícita por `order_id` via `created_at` e assumindo como limitação conhecida a ausência de ordering global (`[09:12] Diego`, `[09:13] Larissa`).
9. **Entrega `at-least-once` com idempotência via `X-Event-Id`:** Cada evento recebe um UUID único gerado na entrada da outbox e enviado em `X-Event-Id` para deduplicação no cliente (`[09:24] Diego`, `[09:25] Diego`, `[09:26] Larissa`, `[09:48] Larissa`).
10. **Timeout HTTP de 10 segundos:** Requisições sem resposta em 10s são tratadas como falha e seguem para retry (`[09:42] Sofia`, `[09:42] Diego`).
11. **Política de retry com backoff exponencial:** **5 tentativas** com intervalos **1m / 5m / 30m / 2h / 12h** (~15 horas totais) (`[09:15] Diego`, `[09:17] Diego`, `[09:17] Larissa`, `[09:48] Larissa`).
12. **Dead Letter Queue (DLQ) e replay manual auditado:** Tabela dedicada `webhook_dead_letter` (payload, motivo da falha e timestamp) (`[09:18] Diego`). Reprocessamento manual via `POST /admin/webhooks/dead-letter/:id/replay`, devolvendo o evento para a outbox como pendente, restrito à role `ADMIN` (`requireRole`) com log de auditoria do executor (`[09:18] Diego`, `[09:19] Larissa`, `[09:35] Diego`, `[09:36] Sofia`, `[09:36] Larissa`, `[09:48] Larissa`).
13. **Segurança e validações de entrega:**
    - Assinatura **HMAC-SHA256** sobre o corpo da requisição no header `X-Signature` (`[09:20] Sofia`, `[09:22] Sofia`, `[09:44] Diego`).
    - Secret única por endpoint de webhook, gerada pelo sistema e retornada na criação (`[09:21] Sofia`, `[09:31] Marcos`).
    - Rotação de secret via API com **grace period de 24 horas** mantendo a secret anterior válida em paralelo (`[09:21] Sofia`, `[09:22] Sofia`, `[09:48] Larissa`).
    - **TLS obrigatório (`https`):** URLs `http` rejeitadas via schema Zod (`[09:23] Sofia`).
    - **Limite de payload de 64KB:** Falha explícita com erro se exceder 64KB (`[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`).
14. **Contrato de payload e headers:**
    - Payload JSON enxuto com `event_id`, `event_type` (ex.: `"order.status_changed"`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido como `total_cents`, **sem `items`** (`[09:43] Diego`, `[09:44] Bruno`).
    - Headers: `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` (`[09:44] Diego`, `[09:44] Sofia`, `[09:45] Diego`).
15. **API de gestão e histórico:**
    - CRUD autenticado via JWT (qualquer role autenticada por enquanto), recebendo `customer_id` no body ou path (não do JWT): `POST` (criar + retornar secret), `PATCH` (editar), `DELETE` (remover) e `GET` (listar por customer) (`[09:31] Marcos`, `[09:32] Larissa`, `[09:33] Bruno`, `[09:36] Marcos`, `[09:37] Sofia`).
    - Consulta de histórico de entregas via `GET /webhooks/:id/deliveries` (ex.: últimos 100 envios, sucesso/falha, payload, response e tempo de resposta) (`[09:34] Marcos`).
16. **Reuso dos padrões do projeto:** Novo módulo `src/modules/webhooks/` seguindo a arquitetura dos demais módulos, reutilizando `AppError`, `errorMiddleware`, `Pino`, `Zod`, `requireRole` e códigos de erro com prefixo `WEBHOOK_` (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) (`[09:27] Bruno`, `[09:28] Bruno`, `[09:29] Larissa`, `[09:29] Bruno`, `[09:30] Larissa`, `[09:48] Larissa`).

### Questões em Aberto

Pontos levantados na reunião sem definição final, que exigem validação humana antes da especificação detalhada:

1. **Rate limiting de saída para clientes:** Levantado para picos de envio ao mesmo cliente (`[09:38] Diego`), mantido explicitamente em aberto ("observar e decidir depois") sem limites ou política definidos (`[09:39] Diego`, `[09:39] Larissa`, `[09:48] Larissa`).
2. **Design exato das rotas e localização de `customer_id`:** Ficou indefinido se `customer_id` virá no body ou no path (`[09:32] Larissa`), bem como o encaixe sob `/api/v1` (incluindo o namespace `/admin` e a rota de rotação de secret citada em `[09:21] Sofia`).
3. **Isolamento de acesso entre clientes:** O CRUD aceita qualquer role autenticada (`[09:36] Marcos`, `[09:37] Sofia`), mas mencionou-se que existem usuários representando clientes (`[09:32] Marcos`). Como o JWT atual não carrega `customerId`, falta validar se o acesso irrestrito entre clientes é aceitável na v1.
4. **Semântica de tentativas e classificação de falhas HTTP:** "5 tentativas, backoff 1m/5m/30m/2h/12h" (`[09:15] Diego`, `[09:17] Diego`, `[09:17] Larissa`) deixa ambíguo se são 5 execuções totais (1 inicial + 4 retries) ou 1 inicial + 5 retries (6 execuções). Também não foi fechado quais códigos HTTP disparam retry vs. falha imediata (`2xx`, `3xx`, `4xx`, `5xx`).
5. **Formato de `X-Signature` durante o grace period de 24h:** Não foi definido como a secret antiga e a nova coexistem na assinatura durante a rotação (`[09:21] Sofia`, `[09:22] Sofia`), nem o formato exato do header ou se `X-Timestamp` compõe a assinatura contra replay (`[09:44] Diego`).
6. **Proteção da secret em repouso e visibilidade em leitura:** Falta definir se a secret será cifrada em repouso no MySQL (visto que o worker precisa dela para assinar via HMAC-SHA256, `[09:20] Sofia`) e confirmar que ela só é retornada na criação (`[09:31] Marcos`) e rotação (`[09:21] Sofia`).
7. **Parâmetros operacionais do worker:** Não foram definidos o tamanho do "batch pequeno" nem o mecanismo de recuperação (lease/timeout) caso o worker falhe deixando eventos no estado `processando` (`[09:08] Diego`).
8. **Lista exata de campos do payload e evento na criação de pedidos:** Falta fechar todos os "campos básicos da order" além de `total_cents` (`[09:43] Diego`) e confirmar se `OrderService.create` (status inicial `PENDING`) deve emitir evento ou apenas `OrderService.changeStatus` (`[09:40] Bruno`).
9. **Modelagem e retenção do histórico de entregas (`GET /webhooks/:id/deliveries`):** Falta definir se haverá tabela dedicada de entregas/tentativas, limite de armazenamento do corpo de `response`, paginação vs. janela fixa de 100 registros e política de retenção (`[09:34] Marcos`).
10. **Ciclo de vida da DLQ e exclusão de recursos:** Não foram definidos política de retenção da `webhook_dead_letter`, eventual limite de replays manuais (`[09:18] Diego`) e o destino de eventos pendentes na outbox/DLQ quando um webhook ou cliente é excluído via `DELETE` (`[09:33] Bruno`).

### Fora de Escopo (Descartados ou Adiados)

| Item | Classificação | Origem (Transcrição) | Justificativa Dada na Reunião |
| :--- | :--- | :--- | :--- |
| Disparo HTTP síncrono em `OrderService.changeStatus` | Descartado | `[09:04] Bruno`, `[09:04] Larissa`, `[09:06] Diego` | A transação de mudança de status já é pesada; cliente lento travaria pedidos e indisponibilidade do cliente não pode causar rollback. |
| Webhooks inbound (recebimento de eventos dos clientes) | Descartado | `[09:02] Sofia`, `[09:02] Marcos`, `[09:03] Sofia` | Os clientes querem apenas receber notificações, não enviar. |
| Redis Streams / Redis Cluster ou broker externo | Descartado | `[09:07] Larissa`, `[09:07] Diego` | Exigiria subir nova infraestrutura para um time pequeno (overengineering); Outbox no MySQL existente atende. |
| Triggers de banco para notificação reativa do worker | Descartado | `[09:09] Bruno`, `[09:09] Diego` | MySQL não tem `NOTIFY/LISTEN` nativo; improvisar notificação externa seria frágil e polling de 2s atende o SLA `< 10s`. |
| Arquivamento automático de eventos entregues (~30 dias) | Adiado / Fora de escopo | `[09:08] Diego` | Explicitamente declarado fora do escopo desta feature. |
| Múltiplos workers, particionamento por `order_id`, lock pessimista e ordering global | Adiado | `[09:12] Diego`, `[09:13] Diego`, `[09:13] Larissa`, `[09:14] Marcos` | Problema do futuro; clientes não pediram ordering global e o modelo inicial será single-worker. |
| Retry indefinido ou limite de apenas 3 tentativas | Descartado | `[09:15] Diego`, `[09:16] Bruno`, `[09:16] Diego` | Retry indefinido mantém eventos pendurados para sempre; 3 tentativas (~30 min) falhariam em janelas de manutenção de ~2h. |
| Garantia de entrega `exactly-once` | Descartado | `[09:25] Diego` | Exige coordenação complexa nos dois lados; `at-least-once` com `X-Event-Id` é padrão de mercado. |
| Secret global compartilhada da plataforma | Descartado | `[09:21] Sofia` | Um vazamento comprometeria todos os clientes; adotada secret única por endpoint. |
| Truncamento de payloads acima de 64KB | Descartado | `[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa` | Ultrapassar 64KB indica anomalia e deve falhar com erro, sem truncar. |
| Envio de `items` do pedido no payload do webhook | Descartado | `[09:43] Diego`, `[09:44] Bruno` | Evita inflar o payload; cliente consulta `GET /orders/:id` se precisar de detalhes. |
| Notificação por e-mail como fallback de falha | Adiado | `[09:37] Marcos`, `[09:37] Larissa`, `[09:38] Marcos`, `[09:48] Larissa` | Fora de escopo desta fase; avaliar em fase futura após medir impacto. |
| Dashboard visual / painel frontend para clientes | Fora de escopo | `[09:39] Marcos`, `[09:40] Larissa`, `[09:48] Larissa` | Entrega restrita a API; painel é projeto separado do time de frontend. |
| Rate limiting de saída para clientes (na v1) | Adiado / Em observação | `[09:38] Diego`, `[09:39] Diego`, `[09:39] Larissa`, `[09:48] Larissa` | Não entra na primeira entrega; observar comportamento real antes de implementar. |
| RBAC restrito no CRUD de webhooks | Adiado | `[09:36] Marcos`, `[09:37] Sofia` | Qualquer role autenticada acessa nesta fase; endurecimento ficará para depois. |
| Nova biblioteca de logging | Descartado | `[09:29] Bruno`, `[09:30] Larissa` | Reutilizar integralmente o Pino já adotado no projeto. |

---

## 3. Matriz de Endereçamento (Cruzamento Código × Transcrição)

| Demanda da Feature | Origem (Transcrição) | Componente / Arquivo Real no Código | Ação (Estender / Reutilizar / Criar) | Risco Técnico Imediato |
| :--- | :--- | :--- | :--- | :--- |
| Modelagem de configurações de webhook, `webhook_outbox`, histórico de entregas e `webhook_dead_letter` (UUID e índices) | `[09:06] Diego`, `[09:08] Diego`, `[09:18] Diego`, `[09:21] Bruno`, `[09:34] Marcos`, `[09:51] Larissa` | `prisma/schema.prisma` (`Customer`, `Order`) e `tests/setup.ts` | **Estender** | `CustomerService.delete` executa remoção física; sem política de integridade definida, pode conflitar com webhooks e eventos pendentes. |
| Inserção atômica na outbox filtrada por status assinado, com snapshot do payload (<= 64KB) | `[09:24] Diego`, `[09:34] Bruno`, `[09:40] Bruno`, `[09:41] Bruno`, `[09:43] Diego`, `[09:52] Larissa` | `src/modules/orders/order.service.ts` (`OrderService.changeStatus`) e `src/modules/webhooks/` (`publishWebhookEvent`) | **Estender** (`order.service.ts`) + **Criar** (`publishWebhookEvent`) | Erro de validação na outbox (ex.: payload > 64KB) causa rollback na mudança de status; ausência de lock concorrente em `changeStatus` pode gerar ordenação inesperada sob requisições simultâneas. |
| CRUD de configuração de webhooks (`POST`, `PATCH`, `DELETE`, `GET`), validação `https` e rotação de secret (grace period 24h) | `[09:21] Sofia`, `[09:23] Sofia`, `[09:27] Bruno`, `[09:31] Marcos`, `[09:33] Bruno` | `src/modules/webhooks/`, `src/app.ts`, `src/routes/index.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/http/response.ts` | **Criar** (módulo `webhooks`) + **Estender** (`app.ts`, `routes/index.ts`) + **Reutilizar** (`validate`, `paginated`) | Sem vínculo `User <-> Customer` no JWT (`src/middlewares/auth.middleware.ts`), qualquer usuário autenticado pode operar webhooks de outro cliente; proteção da secret em repouso está em aberto. |
| Histórico de entregas (`GET /webhooks/:id/deliveries`) | `[09:34] Marcos` | `src/modules/webhooks/` e `src/shared/http/response.ts` | **Criar** (endpoint/consulta) + **Reutilizar** (`paginated`) | Persistir `payload` e `response` completos sem teto de tamanho ou retenção pode inflar o MySQL e degradar consultas. |
| Worker em processo separado com polling de 2s, timeout HTTP de 10s, backoff 1m/5m/30m/2h/12h e encaminhamento para DLQ | `[09:09] Diego`, `[09:11] Diego`, `[09:11] Larissa`, `[09:17] Larissa`, `[09:18] Diego`, `[09:28] Bruno`, `[09:42] Diego` | `src/worker.ts`, `src/modules/webhooks/webhook.worker.ts` (ou `webhook.processor.ts`), `src/config/database.ts`, `src/config/env.ts`, `package.json` | **Criar** (entry-point e worker) + **Estender** (`env.ts`, `package.json`) + **Reutilizar** (`createPrismaClient`) | `src/config/env.ts` acopla o processo a variáveis exclusivas da API (`JWT_SECRET`); falta estratégia de recuperação para eventos presos em `processando` após queda do worker; escalar acidentalmente para >1 instância quebra ordering por `order_id`. |
| Assinatura HMAC-SHA256, headers (`X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`) e entrega `at-least-once` | `[09:20] Sofia`, `[09:22] Sofia`, `[09:25] Diego`, `[09:44] Diego`, `[09:44] Sofia` | `src/modules/webhooks/` (assinatura e disparo HTTP) | **Criar** | Indefinição do formato de `X-Signature` durante o grace period de 24h pode quebrar validação nos clientes durante a rotação de secret. |
| Replay manual de DLQ (`POST /admin/webhooks/dead-letter/:id/replay`) restrito a `ADMIN` com auditoria | `[09:18] Diego`, `[09:35] Diego`, `[09:36] Sofia`, `[09:36] Larissa` | `src/middlewares/auth.middleware.ts` (`authenticate`, `requireRole`), `src/routes/index.ts`, `src/modules/webhooks/`, `src/shared/logger/index.ts` | **Reutilizar** (`authenticate`, `requireRole`, `logger`) + **Estender** (`routes/index.ts`) + **Criar** (serviço/rota de replay) | Namespace `/admin` ainda não existe em `src/routes/index.ts`; além disso, `POST /api/v1/auth/register` (`src/modules/auth/auth.routes.ts`) é público e aceita `role: ADMIN`, comprometendo o isolamento administrativo. |
| Padronização de erros `WEBHOOK_*` e tratamento centralizado | `[09:28] Bruno`, `[09:29] Larissa`, `[09:29] Bruno`, `[09:30] Larissa` | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts` | **Reutilizar** (`AppError`, `errorMiddleware`) + **Estender** (erros `WEBHOOK_*`) | `NotFoundError` fixa o código `NOT_FOUND`, exigindo subclasse dedicada ou extensão para emitir `WEBHOOK_NOT_FOUND`. |
| Logging estruturado (API e worker) e proteção contra vazamento de secrets | `[09:22] Diego`, `[09:29] Bruno`, `[09:30] Larissa`, `[09:36] Sofia` | `src/shared/logger/index.ts` e `src/middlewares/request-logger.middleware.ts` | **Reutilizar** (`logger`, `requestLogger`) + **Estender** (`src/shared/logger/index.ts`) | `redactPaths` atual não mascara secrets nem headers `X-Signature`, gerando risco de exposição em logs; nome de serviço fixo para a API dificulta diferenciar logs do worker. |
