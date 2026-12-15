# RFC: Sistema de Webhooks de Notificação de Pedidos

## 1. Metadados

| Campo | Valor |
| :--- | :--- |
| **Autor** | Larissa (Tech Lead) |
| **Status** | Em Revisão |
| **Data** | 2026-12-15 |
| **Revisores** | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno — Pedidos), Diego (Engenheiro Sênior — Plataforma), Sofia (Engenheira de Segurança) |

---

## 2. Resumo Executivo

Este RFC propõe a arquitetura do **Sistema de Webhooks de Notificação de Pedidos** para o **Order Management System (OMS)** — sistema backend responsável pela gestão de usuários, clientes B2B, produtos, estoque e ciclo de vida de pedidos. Atualmente, três clientes B2B estratégicos (**Atlas Comercial**, **MaxDistribuição** e **Nova Cargo**) realizam polling periódico em `GET /orders` para descobrir mudanças de status, gerando integrações lentas e custosas, com risco comercial de migração para concorrente na Atlas Comercial caso a solução não seja entregue até o fim do trimestre (meta de fim de novembro).

A proposta adota **webhooks exclusivamente outbound** sustentados pelo padrão ***Transactional Outbox* no MySQL** existente, consumido por um **processo worker separado em polling de 2 segundos** (atendendo à meta de latência abaixo de 10 segundos), com **retry com backoff exponencial** (5 tentativas: `1m / 5m / 30m / 2h / 12h`), **Dead Letter Queue (DLQ)** em tabela dedicada com replay manual restrito a `ADMIN`, garantia ***at-least-once*** com `X-Event-Id` e autenticação **`HMAC-SHA256`** com secret única por endpoint e rotação com *grace period* de 24 horas. A entrega completa está estimada em **três sprints**, incluindo reserva mínima de dois dias úteis para revisão de Segurança antes do deploy.

---

## 3. Contexto e Problema

### Motivação de negócio
Os clientes B2B **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** formalizaram a demanda por notificações em tempo real quando o status de seus pedidos mudar na plataforma. Para esses clientes, qualquer entrega **abaixo de 10 segundos** atende à expectativa de "tempo real", eliminando atualizações manuais e consultas recorrentes em `GET /orders`.

### Estado atual do Order Management System (OMS)
O OMS opera atualmente como uma API REST modular em `src/modules/` (`auth`, `users`, `customers`, `products` e `orders`), persistida em MySQL via Prisma (`prisma/schema.prisma`) e servida por um único processo HTTP (`src/server.ts`). O fluxo crítico de transição de status concentra-se em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que executa em transação única a validação da máquina de estados (`src/modules/orders/order.status.ts`), a atualização do pedido, o registro de histórico e a movimentação de estoque (débito em `PENDING -> PAID` e reposição em cancelamentos a partir de `PAID` ou `PROCESSING`). A aplicação não possui hoje nenhum mecanismo de eventos, filas ou notificações externas.

### Restrições e recorte de escopo
- **Restrições operacionais:** time pequeno, prazo estimado de três sprints e restrição de não subir nova infraestrutura dedicada de mensageria.
- **Direção:** exclusivamente **outbound** (da plataforma para os endpoints dos clientes).
- **Explicitamente fora de escopo nesta fase:** webhooks inbound, arquivamento automático de registros entregues (~30 dias), múltiplos workers com particionamento/lock pessimista e ordenação global, notificação por e-mail como fallback de falha, dashboard visual/painel frontend para clientes, *rate limiting* de saída na v1 (mantido em observação) e restrição de acesso por role no CRUD de webhooks (aberto a qualquer role autenticada nesta fase).

---

## 4. Proposta Técnica

### Pilares arquiteturais integrados
A proposta articula seis decisões arquiteturais complementares já formalizadas nos ADRs da Seção 9:

- **Consistência transacional e snapshot ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)):** a cada mudança de status em `OrderService.changeStatus`, os eventos correspondentes são gravados em uma tabela de outbox no mesmo MySQL e na mesma transação SQL, via função desacoplada que recebe apenas o contexto transacional. A inserção é filtrada pelos status assinados pelos webhooks ativos do cliente e persiste um snapshot enxuto do evento (sem `items` e com limite máximo de 64KB, falhando com erro caso ultrapasse), usando UUID como identificador.
- **Consumo desacoplado em processo separado ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)):** um processo Node separado lê os eventos pendentes da outbox em loop de polling a cada **2 segundos** (latência mínima de 2s no pior caso, dentro da meta `< 10s`), compartilhando o mesmo MySQL com instância própria de `PrismaClient` (via `src/config/database.ts`). A operação inicial será ***single-worker***, garantindo ordenação implícita por pedido (`order_id`), sem garantia de ordenação global.
- **Resiliência e recuperação controlada ([ADR-003](./adrs/ADR-003-retry-backoff-e-dlq.md)):** disparos com timeout de 10 segundos ou falha seguem política de backoff exponencial de 5 tentativas (`1m / 5m / 30m / 2h / 12h`, janela total próxima de 15 horas). Esgotadas as tentativas, o evento é movido para uma tabela separada de **Dead Letter Queue (DLQ)**, com reprocessamento manual restrito à role `ADMIN` (`requireRole`) e registrado em log para auditoria.
- **Semântica de entrega e idempotência ([ADR-004](./adrs/ADR-004-entrega-at-least-once-e-event-id.md)):** entrega ***at-least-once*** acompanhada de UUID único no header `X-Event-Id` (junto de contexto temporal e identificador do endpoint), permitindo deduplicação pelo cliente conforme documentação destacada no portal de desenvolvedor.
- **Segurança na fronteira externa ([ADR-005](./adrs/ADR-005-hmac-sha256-e-secret-por-endpoint.md)):** assinatura **`HMAC-SHA256`** sobre o corpo da requisição no header `X-Signature`, secret única por endpoint gerada pela plataforma, rotação via API com ***grace period* de 24 horas** e validação obrigatória de URL `https` (TLS obrigatório via Zod).
- **Reuso dos padrões do OMS ([ADR-006](./adrs/ADR-006-reuso-de-padroes-do-projeto.md)):** implementação como novo módulo sob `src/modules/` reutilizando `AppError` (códigos padronizados com prefixo `WEBHOOK_`), `errorMiddleware`, `validate` (Zod), `Pino`, paginação padrão e `authenticate`/`requireRole`.

### Capacidades funcionais previstas (visão geral)
- **Gestão de webhooks por cliente (CRUD):** criação (gerando e retornando secret única), listagem por cliente, edição (incluindo lista de status assinados e estado ativo) e remoção, autenticados via JWT com `customer_id` informado explicitamente na requisição (visto que o JWT atual identifica o usuário operador, e não o cliente).
- **Rotação de secret:** operação via API para gerar nova secret mantendo a anterior válida por 24 horas.
- **Histórico de entregas:** consulta das entregas recentes de um webhook (ex.: últimas 100 entregas, exibindo sucesso/falha, payload, resposta e tempo de resposta).
- **Reprocessamento administrativo de DLQ:** operação restrita a `ADMIN` para devolver um evento da DLQ para a fila pendente da outbox com registro de auditoria.

---

## 5. Fluxos e Diagramas

### Fluxo 1 — Cadastro de Webhook e Gestão de Secret

```mermaid
sequenceDiagram
    participant User as Usuário Autenticado (Operador / Representante)
    participant API as API REST (OMS)
    participant DB as MySQL (Webhooks)

    User->>API: Cadastra webhook (JWT + customer_id, URL https e lista de status)
    API->>API: Valida JWT, URL HTTPS obrigatória e existência do customer
    API->>API: Gera secret única para o endpoint
    API->>DB: Persiste configuração (customer_id, URL, secret, status assinados, ativo)
    DB-->>API: Confirma cadastro
    API-->>User: Retorna dados do webhook criado + secret gerada

    opt Rotação de secret pelo cliente
        User->>API: Solicita rotação de secret do webhook (JWT)
        API->>API: Gera nova secret e define validade paralela de 24h para a anterior
        API->>DB: Atualiza secret ativa e mantém anterior em grace period (24h)
        DB-->>API: Confirma atualização
        API-->>User: Retorna nova secret (antiga segue válida por 24h)
    end
```

### Fluxo 2 — Mudança de Status, Filtragem na Outbox, Entrega e Resiliência

```mermaid
sequenceDiagram
    participant Op as Operador / Admin
    participant API as API REST (OMS)
    participant DB as MySQL (Orders / Webhooks / Outbox / DLQ)
    participant W as Worker de Webhooks (Polling 2s)
    participant B2B as Endpoint HTTPS Cliente B2B

    Op->>API: Solicita mudança de status do pedido (JWT)
    API->>DB: Inicia transação única: atualiza pedido, histórico e estoque
    API->>DB: Consulta webhooks ativos do customer que assinam o novo status
    DB-->>API: Retorna webhooks assinantes
    opt Há pelo menos 1 webhook assinante para o novo status
        API->>DB: Insere evento com snapshot na Outbox (se não houver, não insere)
    end
    DB-->>API: Commit atômico
    API-->>Op: Confirma atualização de status

    loop Polling a cada 2 segundos
        W->>DB: Busca lote de eventos pendentes mais antigos
        DB-->>W: Retorna eventos pendentes e secret do endpoint
        W->>B2B: Envia notificação HTTPS assinada (HMAC-SHA256 + X-Event-Id)
        alt Entrega bem-sucedida
            B2B-->>W: Confirmação HTTP 2xx
            W->>DB: Marca evento como entregue e registra entrega
        else Falha ou timeout (10s)
            B2B--xW: Erro HTTP / Timeout / Indisponibilidade
            alt Tentativas restantes (1m, 5m, 30m, 2h, 12h)
                W->>DB: Agenda próxima tentativa com backoff exponencial
            else Limite de 5 tentativas esgotado
                W->>DB: Move evento para DLQ com motivo e timestamp
            end
        end
    end

    opt Reprocessamento manual após recuperação do cliente
        Op->>API: Solicita replay da DLQ (JWT com role ADMIN)
        API->>DB: Recoloca evento na Outbox como pendente e registra auditoria
    end
```

---

## 6. Alternativas Consideradas

| Alternativa Discutida e Descartada | Trade-off que Motivou o Descarte | ADR Relacionado |
| :--- | :--- | :--- |
| **Disparo HTTP síncrono em `OrderService.changeStatus`** | A transação de mudança de status já concentra escritas críticas (pedido, histórico e estoque); clientes lentos travariam outros pedidos e falhas externas criariam impasse de rollback. | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| **Redis Streams / Redis Cluster** | Exigiria provisionar e operar nova infraestrutura para um time pequeno (*overengineering*), enquanto o MySQL existente resolve com atomicidade via outbox. | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| **Worker no mesmo processo da API (`src/server.ts`)** | Acopla a disponibilidade da entrega assíncrona ao ciclo de vida da API: reinicializações da API interromperiam o worker. | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| **Triggers no MySQL para disparo reativo** | MySQL não oferece listener externo nativo (`NOTIFY/LISTEN`); exigiria improvisos frágeis quando o polling de 2s já atende ao SLA `< 10s`. | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| **Múltiplos workers com particionamento/lock pessimista** | Complexidade desnecessária na v1; clientes não pediram ordenação global e a escala horizontal fica para fase futura. | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| **Retry indefinido ou política de 3 tentativas** | Retry indefinido mantém eventos eternamente pendurados para clientes inativos; 3 tentativas (~30min) falhariam durante manutenções planejadas de ~2 horas já observadas em clientes. | [ADR-003](./adrs/ADR-003-retry-backoff-e-dlq.md) |
| **Falha permanente apenas na outbox (sem tabela DLQ)** | Misturaria eventos mortos com a fila ativa de polling, prejudicando limpeza operacional e evidência dedicada para debug/replay. | [ADR-003](./adrs/ADR-003-retry-backoff-e-dlq.md) |
| **Garantia de entrega *exactly-once*** | Exige coordenação bilateral complexa entre plataforma e clientes; *at-least-once* com `X-Event-Id` é padrão consolidado de mercado. | [ADR-004](./adrs/ADR-004-entrega-at-least-once-e-event-id.md) |
| **Secret global única da plataforma** | Um único vazamento em log de cliente comprometeria todos os integradores simultaneamente, sem isolamento de impacto. | [ADR-005](./adrs/ADR-005-hmac-sha256-e-secret-por-endpoint.md) |

---

## 7. Questões em Aberto

Os pontos abaixo surgiram na reunião ou no cruzamento com o código atual sem definição final e precisam de alinhamento dos revisores antes do fechamento do FDD:

| # | Questão em Aberto | Impacto Arquitetural | Revisores |
| :---: | :--- | :--- | :--- |
| 1 | ***Rate limiting* de saída para clientes:** definir se e quando adotar controle de vazão para rajadas (ex.: dezenas de mudanças de status por minuto para o mesmo cliente). | Evita sobrecarregar endpoints de clientes em picos sem atrasar notificações normais; mantido em observação na v1. | Diego, Larissa |
| 2 | **Localização de `customer_id` e padrão de rotas (`/api/v1` e `/admin`):** fechar se `customer_id` entra no body ou no path do CRUD, qual o path da rotação de secret e como encaixar `/admin` sob o prefixo `/api/v1` existente em `src/routes/index.ts`. | Define a ergonomia e consistência do contrato público da API antes da especificação no FDD. | Larissa, Bruno, Marcos |
| 3 | **Isolamento de acesso entre clientes (*cross-customer*):** validar se aceitar qualquer usuário autenticado informando `customer_id` é aceitável na v1 ou se há necessidade de vínculo `User <-> Customer`. | Hoje o JWT (`src/middlewares/auth.middleware.ts`) não carrega `customerId`, permitindo tecnicamente que um operador acesse webhooks de outro cliente. | Sofia, Marcos, Larissa |
| 4 | **Formato de `X-Signature` durante o *grace period* de 24h e proteção da secret em repouso:** definir como a assinatura com secret antiga e nova coexistem no header, se `X-Timestamp` entra no cálculo do HMAC e se a secret será cifrada em repouso no MySQL. | Afeta diretamente o contrato de validação dos clientes na rotação e a segurança do banco de dados. | Sofia, Diego |
| 5 | **Parâmetros operacionais do worker (tamanho de batch e *crash recovery*):** definir o tamanho do "batch pequeno" e o mecanismo de recuperação (*lease/timeout*) caso o worker caia deixando eventos em estado `processando`. | Evita eventos travados indefinidamente após reinicializações inesperadas do processo worker. | Diego, Bruno |
| 6 | **Semântica das 5 tentativas e classificação de códigos HTTP:** desambiguar se "5 tentativas" significa 1 inicial + 4 retries ou 1 inicial + 5 retries, e fechar quais status HTTP (ex.: `4xx` vs. `5xx`, redirects) disparam retry ou vão direto para falha permanente. | Garante previsibilidade da janela de ~15h e evita retentativas inúteis diante de erros permanentes de configuração no cliente. | Diego, Bruno |
| 7 | **Campos exatos do payload e disparo na criação de pedidos (`PENDING`):** fechar a lista definitiva de "campos básicos da order" além de `total_cents` e confirmar se `OrderService.create` (que nasce em `PENDING` fora de `changeStatus`) deve emitir evento. | Evita divergência de expectativa entre o que os clientes esperam receber na criação versus transição de status. | Marcos, Bruno, Diego |
| 8 | **Modelagem e retenção do histórico de entregas e da DLQ:** definir se `deliveries` terá tabela própria, limite de armazenamento do corpo da resposta do cliente, paginação vs. janela fixa de 100 registros, política de retenção da DLQ, limite de replays e comportamento ao excluir um webhook ou cliente. | Controla crescimento do MySQL e define integridade referencial para operações de `DELETE`. | Bruno, Diego, Marcos |

---

## 8. Impacto e Riscos

### Impactos no sistema existente
- **Banco de dados MySQL:** passará a suportar novas tabelas (configurações de webhooks, outbox, histórico de entregas e DLQ), além de escritas adicionais na transação de `OrderService.changeStatus` e consultas periódicas de polling a cada 2 segundos.
- **Operação de processos:** introdução de um segundo processo Node separado da API (`src/server.ts`), executando sobre a mesma stack e o mesmo banco, mas com ciclo de vida e instância própria de `PrismaClient`.
- **Extensões pontuais em componentes compartilhados:**
  - `src/modules/orders/order.service.ts`: inclusão da gravação atômica na outbox dentro da transação de `OrderService.changeStatus`.
  - `src/routes/index.ts` e `src/app.ts`: montagem do novo módulo de webhooks e definição do namespace administrativo sob `/api/v1`.
  - `src/config/env.ts`: hoje exige `JWT_SECRET` no carregamento global do módulo, acoplando o ambiente do worker ao reutilizar `src/config/database.ts` e `src/shared/logger/index.ts`.
  - `src/shared/logger/index.ts`: necessidade de estender `redactPaths` para mascarar secrets de webhook e `X-Signature`, além de diferenciar o identificador de serviço entre API e worker.
  - `src/shared/errors/http-errors.ts`: `NotFoundError` hoje fixa o código `NOT_FOUND`, exigindo extensão ou subclasses dedicadas de `AppError` para emitir códigos `WEBHOOK_*`.

### Riscos identificados e direcionamento de mitigação

| Risco | Origem | Impacto | Direcionamento de Mitigação |
| :--- | :--- | :--- | :--- |
| **Exposição de privilégio `ADMIN` via auto-cadastro público** | Código existente (`src/modules/auth/auth.routes.ts` e `auth.schemas.ts`) | Alto — `POST /api/v1/auth/register` é público e aceita `role: ADMIN`, enfraquecendo a proteção do replay manual de DLQ. | Sinalizar à Segurança (Sofia) para restringir o cadastro de `ADMIN` em produção antes do *go-live*. |
| **Ausência de isolamento por cliente no CRUD de webhooks** | Código existente (`src/middlewares/auth.middleware.ts`) + decisão temporária da reunião | Médio/Alto — qualquer usuário autenticado pode listar, alterar ou rotacionar webhooks de outro `customer_id`. | Validar aceitação do risco na v1 (Questão 3) e planejar vínculo `User <-> Customer` em fase posterior. |
| **Vazamento de secrets de webhook em logs internos** | Código existente (`src/shared/logger/index.ts`) | Alto — `redactPaths` atual não mascara secrets nem `X-Signature`. | Estender `redactPaths` antes do deploy e validar na revisão dedicada de Segurança (2 dias úteis). |
| **Ausência de lock concorrente em `OrderService.changeStatus` e remoção física em `CustomerService.delete`** | Código existente (`order.service.ts` e `customer.service.ts`) | Médio — transições simultâneas no mesmo pedido podem afetar ordenação de eventos; exclusão física de cliente pode gerar conflito de integridade com webhooks/outbox. | Definir política de integridade referencial no FDD e avaliar controle concorrente em `changeStatus` caso necessário. |
| **Crescimento contínuo da outbox e limitação *single-worker*** | Decisões da proposta ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md), [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)) | Médio — sem arquivamento automático (~30 dias fora de escopo), a tabela cresce continuamente; subir >1 réplica do worker acidentalmente quebra ordering por `order_id`. | Garantir deploy restrito a 1 réplica do worker, monitorar volume/índices da outbox e priorizar arquivamento na fase seguinte. |
| **Clientes sem deduplicação idempotente por `X-Event-Id`** | Decisão *at-least-once* ([ADR-004](./adrs/ADR-004-entrega-at-least-once-e-event-id.md)) | Médio — retries ou replays podem causar processamento duplicado nos sistemas dos clientes B2B. | Documentação destacada no portal de desenvolvedor (Marcos) e validação conjunta com Atlas, MaxDistribuição e Nova Cargo na homologação. |

---

## 9. Decisões Relacionadas

- [ADR-001: Padrão Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md) — Persistência atômica de eventos na mesma transação de `OrderService.changeStatus`, com filtragem na inserção, snapshot e UUID.
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./adrs/ADR-002-worker-separado-em-polling.md) — Processo consumidor independente em polling a cada 2 segundos, inicialmente *single-worker* com ordenação implícita por `order_id`.
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./adrs/ADR-003-retry-backoff-e-dlq.md) — Backoff exponencial em 5 tentativas (`1m/5m/30m/2h/12h`), tabela dedicada de DLQ e replay manual auditado restrito a `ADMIN`.
- [ADR-004: Garantia de Entrega At-Least-Once com X-Event-Id](./adrs/ADR-004-entrega-at-least-once-e-event-id.md) — Semântica *at-least-once* com deduplicação pelo cliente via identificador único `X-Event-Id`.
- [ADR-005: Autenticação HMAC-SHA256 e Secret por Endpoint](./adrs/ADR-005-hmac-sha256-e-secret-por-endpoint.md) — Assinatura `HMAC-SHA256` em `X-Signature`, secret única por endpoint e rotação com *grace period* de 24 horas.
- [ADR-006: Reuso dos Padrões Existentes do Projeto](./adrs/ADR-006-reuso-de-padroes-do-projeto.md) — Novo módulo sob `src/modules/` reutilizando `AppError` (prefixo `WEBHOOK_`), `errorMiddleware`, `Pino`, `Zod` e `authenticate`/`requireRole`.
