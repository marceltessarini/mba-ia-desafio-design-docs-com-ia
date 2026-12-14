# ADR-004: Garantia de Entrega At-Least-Once com X-Event-Id

**Status:** Aceito
**Data:** 2026-12-10
**Relacionado a:**
- [ADR-001: Padrão Outbox no MySQL](./ADR-001-outbox-no-mysql.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-backoff-e-dlq.md)

## Contexto

Com a adoção de entrega assíncrona via outbox (ADR-001), política de retries por timeout ou erro (ADR-003) e replay manual de DLQ, pode ocorrer de um mesmo evento de mudança de status ser enviado mais de uma vez ao endpoint do cliente B2B.

Era necessário definir explicitamente qual garantia de entrega a plataforma oferece e fornecer um mecanismo para que o cliente consiga diferenciar um evento novo de uma entrega repetida do mesmo evento.

## Decisão

Adotar **garantia de entrega *at-least-once*** combinada com **identificador único de evento no header `X-Event-Id`** para deduplicação do lado do cliente.

Quando o evento é inserido na `webhook_outbox`, a plataforma gera um UUID único (`event_id`, alinhado ao padrão UUID utilizado em `prisma/schema.prisma`), enviado tanto no corpo JSON (`event_id`) quanto no header `X-Event-Id` (junto de `X-Timestamp` e `X-Webhook-Id`). O comportamento *at-least-once* e a necessidade de deduplicação por `X-Event-Id` serão documentados de forma destacada no portal de desenvolvedor para os clientes.

## Alternativas Consideradas

- **Garantia de entrega *exactly-once* (descartada):** exigiria coordenação entre os dois lados (plataforma e clientes), aumentando significativamente a complexidade da integração, enquanto *at-least-once* com `event_id` segue o padrão adotado por Stripe e GitHub e resolve a grande maioria dos casos.

## Consequências

### Positivas

- Evita a complexidade de coordenação distribuída bilateral entre a plataforma e os sistemas dos clientes.
- Segue o padrão consolidado de mercado (como Stripe e GitHub) e mantém compatibilidade direta com a política de retries e replay manual da DLQ.
- Fornece um UUID único gerado na entrada da outbox que identifica cada evento de forma inequívoca.

### Negativas e Trade-offs

- Transfere ao cliente a responsabilidade de deduplicar eventos recebidos usando o `X-Event-Id`, o que foi explicitamente apontado por Segurança durante a reunião.
- Caso um cliente não implemente idempotência no seu receptor, poderá processar o mesmo evento mais de uma vez em cenários de retry ou replay de DLQ.

## Referências

- **Código:** `prisma/schema.prisma` (padrão UUID nas chaves primárias), `src/modules/orders/order.service.ts` (`OrderService.changeStatus`).
- **Transcrição:** `[09:24] Diego`, `[09:25] Bruno`, `[09:25] Diego`, `[09:25] Sofia`, `[09:26] Marcos`, `[09:26] Larissa`, `[09:43] Diego`, `[09:44] Diego`, `[09:44] Sofia`, `[09:51] Larissa`.

