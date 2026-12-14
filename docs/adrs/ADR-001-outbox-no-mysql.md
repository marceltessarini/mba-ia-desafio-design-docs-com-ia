# ADR-001: Padrão Outbox no MySQL

**Status:** Aceito
**Data:** 2026-12-14
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-backoff-e-dlq.md)
- [ADR-004: Garantia de Entrega At-Least-Once com X-Event-Id](./ADR-004-entrega-at-least-once-e-event-id.md)

## Contexto

Clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) precisam receber notificações em tempo real (latência abaixo de 10 segundos) sempre que o status de seus pedidos mudar, eliminando o polling periódico que hoje realizam na API de pedidos.

No sistema atual, toda mudança de status ocorre na transação Prisma de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que valida a máquina de estados (`src/modules/orders/order.status.ts`), atualiza o pedido, grava o histórico de status e movimenta o estoque. Como o time é pequeno e já opera sobre MySQL via `prisma/schema.prisma`, era necessário registrar os eventos de notificação de forma atômica sem acoplar chamadas HTTP externas a essa transação nem introduzir nova infraestrutura.

## Decisão

Adotar o **padrão *Transactional Outbox* no MySQL**, persistindo cada evento de mudança de status em uma tabela de outbox dentro da mesma transação SQL de `OrderService.changeStatus`. Se a transação principal confirmar, o evento está garantidamente gravado; se ocorrer rollback, o evento é desfeito junto.

A inserção ocorre já filtrada pelos status assinados pelos webhooks do cliente (evitando gravar eventos sem assinantes), persiste um **snapshot do evento** renderizado no instante da mudança de status (preservando o estado daquele momento mesmo que o pedido mude depois), utiliza UUID como identificador (padrão de `prisma/schema.prisma`) e mantém baixo acoplamento com o domínio de pedidos ao receber apenas o contexto transacional, sem injetar o repositório completo de webhooks em `OrderService`.

## Alternativas Consideradas

- **Disparo HTTP síncrono em `OrderService.changeStatus` (descartada):** a transação de mudança de status já é pesada; um cliente lento travaria outros pedidos e um cliente indisponível criaria impasse, pois não é aceitável dar rollback na mudança de status por falha externa.
- **Redis Streams / Redis Cluster (descartada):** exigiria subir e operar nova infraestrutura de mensageria para um time pequeno, considerado *overengineering* quando o MySQL existente já resolve via outbox.

## Consequências

### Positivas

- Garante consistência atômica entre a mudança de status do pedido e o registro do evento de notificação.
- Reaproveita o MySQL existente sem introduzir novos componentes de infraestrutura.
- Evita registros desnecessários com o filtro na inserção e preserva fidelidade histórica com o snapshot do evento.

### Negativas e Trade-offs

- A tabela de outbox cresce continuamente enquanto o arquivamento de eventos entregues (explicitamente fora do escopo desta fase) não for implementado.
- Qualquer erro na gravação da outbox dentro da transação provoca rollback da mudança de status do pedido.
