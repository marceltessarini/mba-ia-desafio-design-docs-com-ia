# ADR-001: Padrão Transactional Outbox no MySQL

**Status:** Aceito
**Data:** 2026-12-10
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-004: Garantia de Entrega At-Least-Once com Idempotência via X-Event-Id](./ADR-004-entrega-at-least-once-com-idempotencia-via-event-id.md)

## Contexto e Declaração do Problema

Clientes B2B do Order Management System (Atlas Comercial, MaxDistribuição e Nova Cargo) precisam ser notificados com latência inferior a 10 segundos sempre que o status de um pedido mudar, substituindo o modelo atual de polling periódico em `GET /orders`. Atualmente, o sistema não possui nenhum mecanismo de eventos, mensageria ou notificações externas.

No código existente, toda transição de status passa pela transação Prisma de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que já concentra validação da máquina de estados (`src/modules/orders/order.status.ts`), atualização da tabela `orders`, registro de auditoria em `order_status_history` e movimentação de estoque — tanto decremento em `PENDING -> PAID` quanto reposição em cancelamentos a partir de `PAID` ou `PROCESSING`. Precisamos garantir que toda mudança de status confirmada gere o respectivo evento de notificação sem comprometer a disponibilidade do fluxo de pedidos nem criar inconsistências entre o banco e os eventos disparados.

Além da consistência transacional, o time de engenharia é pequeno e já opera sobre MySQL com Prisma, buscando entregar a feature em três sprints sem introduzir infraestrutura adicional desnecessária.

## Fatores de Decisão

- Garantir atomicidade entre a mudança de status do pedido e o registro do evento de notificação (sem cenários de status alterado sem evento ou evento emitido após rollback).
- Isolar o fluxo crítico de `OrderService.changeStatus` de latências, timeouts ou indisponibilidades nos endpoints externos dos clientes.
- Evitar introdução de novos componentes de infraestrutura operacional (como clusters de mensageria) para um time reduzido.
- Manter o acoplamento mínimo entre o módulo de pedidos (`orders`) e o novo módulo de webhooks.
- Evitar crescimento desnecessário da tabela de eventos e preservar o estado exato do pedido no momento da transição.

## Opções Consideradas

1. **Padrão *Transactional Outbox* no MySQL (`webhook_outbox`)** — Persistir o evento em tabela dedicada no mesmo banco MySQL dentro da mesma transação SQL de `OrderService.changeStatus`, para consumo assíncrono posterior.
2. **Disparo HTTP síncrono em `OrderService.changeStatus`** — Efetuar a chamada HTTP ao endpoint do cliente diretamente durante a transição de status do pedido.
3. **Broker externo dedicado (Redis Streams / Redis Cluster)** — Publicar os eventos de mudança de status em uma infraestrutura separada de filas ou streams em memória.

## Decisão

Adotamos o **padrão *Transactional Outbox* no MySQL** por meio de uma tabela dedicada (`webhook_outbox`) gravada dentro da mesma transação Prisma (`TxClient`) que atualiza `orders`, registra `order_status_history` e movimenta o estoque em `OrderService.changeStatus`. Caso a gravação na outbox falhe, toda a transação sofre rollback, eliminando o risco de divergência entre o estado persistido do pedido e a fila de notificações.

Para preservar baixo acoplamento, a integração em `OrderService.changeStatus` será feita por meio de uma função pura recebendo o cliente transacional `tx` (ex.: `publishWebhookEvent`), sem injetar o repositório completo de webhooks no serviço de pedidos. A filtragem por status assinados pelos webhooks ativos do cliente ocorre já no momento da inserção (evitando gravar linhas quando não há assinantes), e o registro persiste um **snapshot do payload JSON enxuto** (sem `items` e com teto de 64KB) renderizado naquele instante, com chave primária em UUID e índices sobre o campo de status da outbox (`pendente`, `processando`, `falhou`, `entregue`) e `created_at`.

## Prós e Contras das Opções

### Opção 1: Padrão *Transactional Outbox* no MySQL (Escolhida)

**Prós:**

- Garante consistência transacional forte (*all-or-nothing*) entre mudança de status e enfileiramento do evento usando a própria transação ACID do MySQL.
- Reaproveita integralmente a infraestrutura existente (MySQL e Prisma), sem custo de provisionamento, monitoramento ou operação de novos brokers.
- Desacopla o tempo de resposta de `PATCH /api/v1/orders/:id/status` da estabilidade e latência dos servidores dos clientes.
- O snapshot do payload e a filtragem na inserção preservam fidelidade histórica do evento e reduzem volume ocioso na tabela.

**Contras:**

- Aumenta a carga de escrita e leitura no banco MySQL principal, que passa a acumular responsabilidade de fila transacional.
- Falhas de validação na montagem do evento (como exceder o teto de 64KB) dentro da transação provocam rollback da mudança de status do pedido.
- Requer manutenção futura de retenção/arquivamento de registros entregues para evitar crescimento contínuo da tabela (adiado para fora do escopo inicial).
- Exige um componente consumidor separado para drenar os eventos (tratado no ADR-002).

### Opção 2: Disparo HTTP síncrono em `OrderService.changeStatus` (Descartada)

**Prós:**

- Elimina a necessidade de novas tabelas de fila e de um processo worker separado.
- Entrega imediata sem latência adicional de agendamento ou polling.
- Menor esforço inicial de modelagem de dados.

**Contras:**

- Um endpoint de cliente lento ou indisponível trava ou degrada diretamente a transação de mudança de status, afetando outros pedidos e segurando locks no MySQL.
- Cria dilema insolúvel de consistência: se o cliente estiver offline, não é aceitável dar rollback na mudança de status do pedido, mas ignorar o erro perde a notificação.
- Impossibilita aplicar políticas estruturadas de retry exponencial e DLQ sem bloquear requisições HTTP da API.

### Opção 3: Broker externo dedicado (Redis Streams / Redis Cluster) (Descartada)

**Prós:**

- Retira carga de polling e armazenamento temporário de eventos do banco relacional principal.
- Oferece primitives nativas de streaming, consumer groups e maior vazão para volumes elevados.
- Menor latência potencial entre publicação e consumo do evento.

**Contras:**

- Introduz nova infraestrutura crítica (Redis Cluster) considerada *overengineering* para o volume atual e para um time pequeno.
- Não elimina o problema de escrita dupla (*dual-write*) entre MySQL e Redis: ainda exigiria outbox ou coordenação adicional para evitar perda de eventos em falhas parciais.
- Aumenta o prazo e o risco de entrega diante da meta comercial de três sprints.

## Consequências

### Positivas

- A plataforma obtém garantia transacional de que nenhuma transição de status confirmada em `OrderService.changeStatus` deixa de gerar notificação para os webhooks assinantes, sem adicionar infraestrutura externa.
- O desacoplamento via função pura recebendo `tx` mantém `OrderService` focado em regras de pedido e facilita testes automatizados da fronteira transacional.
- O snapshot renderizado na inserção assegura que alterações posteriores no pedido não distorçam eventos anteriores ainda aguardando entrega.

### Negativas / Trade-offs

- A tabela `webhook_outbox` crescerá continuamente enquanto o arquivamento automático de registros entregues (mencionado na reunião como algo próximo de 30 dias) permanecer fora de escopo, demandando acompanhamento operacional de espaço e performance dos índices.
- A ausência atual de lock pessimista ou controle de concorrência otimista em `OrderService.changeStatus` permanece como risco pré-existente caso múltiplas requisições tentem transicionar o mesmo pedido simultaneamente.
- Como `CustomerService.delete` realiza remoção física de clientes, a modelagem de chaves estrangeiras entre `Customer`, webhooks e `webhook_outbox` precisará definir política clara de integridade.
- O tratamento de criação inicial de pedidos (`OrderService.create`, que nasce em `PENDING` fora de `changeStatus`) e o detalhamento exato dos campos do payload permanecem na fronteira de definição do RFC e do FDD.

## Referências

- `src/modules/orders/order.service.ts` (`OrderService.changeStatus`, `OrderService.create`, `TxClient`)
- `src/modules/orders/order.status.ts` (`canTransition`, `shouldDebitStock`, `shouldReplenishStock`)
- `prisma/schema.prisma` (`Order`, `OrderStatusHistory`, `Customer`)
- `prompts/contexto/documento.contexto.arquitetural.md`
- `TRANSCRICAO.md` (`[09:04] Bruno`, `[09:06] Diego`, `[09:08] Larissa`, `[09:34] Bruno`, `[09:41] Bruno`, `[09:52] Larissa`)
