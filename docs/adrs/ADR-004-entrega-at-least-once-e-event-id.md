# ADR-004: Garantia de Entrega At-Least-Once com X-Event-Id

**Status:** Aceito
**Data:** 2026-12-14
**Relacionado a:**
- [ADR-001: Padrão Outbox no MySQL](./ADR-001-outbox-no-mysql.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-backoff-e-dlq.md)

## Contexto

Com a combinação de entrega assíncrona via outbox (ADR-001), retentativas automáticas (ADR-003) e replay manual de DLQ, um cliente B2B pode receber o mesmo evento de mudança de status mais de uma vez.

Era necessário definir formalmente a garantia de entrega oferecida pela plataforma e o mecanismo que permite ao cliente identificar entregas duplicadas.

## Decisão

Adotar a **garantia de entrega *at-least-once*** associada ao header **`X-Event-Id`**, contendo um UUID único gerado quando o evento entra na outbox (seguindo o padrão UUID de `prisma/schema.prisma`).

Cada cliente deverá utilizar o `X-Event-Id` para realizar a deduplicação do seu lado, comportamento que será destacado na documentação do portal de desenvolvedor.

## Alternativas Consideradas

- **Garantia de entrega *exactly-once* (descartada):** exigiria coordenação complexa entre os dois lados (plataforma e clientes), enquanto *at-least-once* com identificador único de evento é o padrão consolidado de mercado (como Stripe e GitHub).

## Consequências

### Positivas

- Evita a complexidade de coordenação bilateral para *exactly-once*, mantendo alinhamento com padrões de mercado e compatibilidade natural com retries e replay de DLQ.
- Identifica cada evento de forma única desde sua criação na outbox.

### Negativas e Trade-offs

- Transfere ao cliente receptor a responsabilidade de deduplicar eventos pelo `X-Event-Id`; integrações não idempotentes podem processar notificações repetidas em cenários de retry ou replay.
