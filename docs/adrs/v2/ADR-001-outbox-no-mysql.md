# ADR-001: Padrão Outbox no MySQL

**Status:** Aceito
**Data:** 2026-12-10
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-backoff-e-dlq.md)
- [ADR-004: Garantia de Entrega At-Least-Once com X-Event-Id](./ADR-004-entrega-at-least-once-e-event-id.md)

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) solicitaram notificações com latência abaixo de 10 segundos quando o status de seus pedidos mudar, para substituir o polling periódico atual em `GET /orders`. A aplicação atual não possui mecanismo de notificação externa, eventos ou filas.

No código existente, a mudança de status ocorre na transação Prisma de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que valida a máquina de estados (`src/modules/orders/order.status.ts`), atualiza `orders`, grava o histórico em `order_status_history` e movimenta o estoque em `products` (decrementando em `PENDING -> PAID` e repondo em cancelamentos a partir de `PAID` ou `PROCESSING`). Como o time é pequeno e já opera sobre MySQL com Prisma, era necessário desacoplar a entrega HTTP dessa transação sem introduzir nova infraestrutura nem perder consistência entre o status persistido e o evento emitido.

## Decisão

Adotar o **padrão Transactional Outbox no MySQL**, gravando cada evento em uma tabela dedicada (`webhook_outbox`) dentro da mesma transação Prisma (`TxClient`) de `OrderService.changeStatus`. Se a inserção na outbox falhar, toda a transação sofre rollback; se a transação principal for confirmada, o registro do evento fica garantido no banco.

A integração em `OrderService.changeStatus` será feita via função pura recebendo o cliente transacional `tx` (proposta como `publishWebhookEvent(tx, order, fromStatus, toStatus)`), sem injetar o repository completo de webhooks em `OrderService`. Ficam ainda definidas as seguintes regras na inserção:
- **Filtro na inserção:** apenas gravar evento na `webhook_outbox` se houver webhook ativo do cliente assinando o novo status, economizando linhas na tabela.
- **Snapshot do payload:** persistir o payload JSON já renderizado no momento da inserção (enxuto, sem `items` e com limite máximo de 64KB, falhando com erro caso ultrapasse), refletindo o estado exato do pedido naquela transição.
- **Chave e índices:** chave primária em UUID (seguindo o padrão de `prisma/schema.prisma`) e índices sobre o campo de status da outbox (`pendente`, `processando`, `falhou`, `entregue`) e sobre `created_at`.

## Alternativas Consideradas

- **Disparo HTTP síncrono dentro de `OrderService.changeStatus` (descartada):** a transação atual já realiza múltiplas escritas (`orders`, `order_status_history` e estoque). Adicionar uma chamada HTTP síncrona faria um cliente lento travar mudanças de status de outros pedidos e criaria um impasse quando o cliente estivesse fora do ar, já que não é aceitável dar rollback na mudança de status por indisponibilidade externa.
- **Redis Streams / Redis Cluster (descartada):** exigiria subir e operar nova infraestrutura de mensageria para um time pequeno, sendo avaliada na reunião como *overengineering* diante do fato de o MySQL existente já resolver o problema via outbox.

## Consequências

### Positivas

- Garante atomicidade entre a mudança de status do pedido e o registro do evento de notificação, eliminando inconsistência entre banco e fila de envio.
- Reaproveita o MySQL já utilizado pela aplicação, sem adicionar novos componentes de infraestrutura.
- Mantém `OrderService` desacoplado do repositório de webhooks ao receber apenas uma função pura com o `tx` da transação atual.
- A filtragem na inserção evita registros desnecessários na outbox e o snapshot preserva o estado do pedido no instante exato da transição.

### Negativas e Trade-offs

- A tabela `webhook_outbox` crescerá continuamente enquanto o arquivamento automático de registros entregues (mencionado como referência de ~30 dias, porém explicitamente deixado fora do escopo desta feature) não for implementado.
- Falhas na gravação ou validação da outbox (como payload acima de 64KB) dentro da transação causarão rollback da mudança de status do pedido.
- No código atual, `OrderService.changeStatus` opera sem lock pessimista ou controle de concorrência otimista, e `CustomerService.delete` realiza remoção física de clientes — pontos que exigem cuidado na modelagem das relações no `prisma/schema.prisma`.
- Permanece em aberto para o RFC/FDD a lista definitiva dos "campos básicos da order" além de `total_cents` e a confirmação de se `OrderService.create` (status inicial `PENDING`, fora de `changeStatus`) deve emitir evento.

## Referências

- **Código:** `src/modules/orders/order.service.ts` (`OrderService.changeStatus`, `OrderService.create`, `TxClient`), `src/modules/orders/order.status.ts` (`canTransition`, `shouldDebitStock`, `shouldReplenishStock`), `src/modules/customers/customer.service.ts` (`CustomerService.delete`), `prisma/schema.prisma` (`Order`, `OrderStatusHistory`, `Customer`).
- **Transcrição:** `[09:00] Marcos`, `[09:02] Marcos`, `[09:03] Larissa`, `[09:04] Bruno`, `[09:06] Diego`, `[09:07] Larissa`, `[09:07] Diego`, `[09:08] Diego`, `[09:08] Larissa`, `[09:24] Diego`, `[09:34] Bruno`, `[09:40] Bruno`, `[09:41] Bruno`, `[09:41] Diego`, `[09:43] Diego`, `[09:51] Larissa`, `[09:52] Larissa`.

