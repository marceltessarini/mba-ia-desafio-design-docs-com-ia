# ADR-004: Garantia de Entrega At-Least-Once com Idempotência via X-Event-Id

**Status:** Aceito
**Data:** 2026-12-10
**Relacionado a:**
- [ADR-001: Padrão Transactional Outbox no MySQL](./ADR-001-outbox-transacional-no-mysql.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)

## Contexto e Declaração do Problema

Em sistemas distribuídos que realizam entregas HTTP outbound com retentativas automáticas (ADR-003) e replay manual de DLQ, falhas parciais de rede são inevitáveis: um cliente B2B pode processar uma notificação de mudança de status com sucesso, mas a resposta HTTP se perder por timeout ou queda de conexão antes de chegar ao worker. Nesse cenário, o worker reenviará a mesma notificação.

Sem um contrato explícito sobre a semântica de entrega e sem um identificador estável de evento, os sistemas dos clientes ficam sujeitos a dois riscos opostos: perder eventos críticos de mudança de status ou processar o mesmo evento repetidas vezes com efeitos colaterais duplicados (como faturamento, expedição ou alertas redundantes). Era necessário definir qual garantia de entrega a plataforma oferece e como viabilizar processamento seguro pelos consumidores.

Além disso, clientes B2B podem manter múltiplos endpoints de webhook configurados ou consultar posteriormente o histórico de entregas (`GET /webhooks/:id/deliveries`), tornando indispensável um identificador único que correlacione de forma inequívoca cada evento gerado na outbox às suas tentativas de envio.

## Fatores de Decisão

- Garantir que nenhuma mudança de status confirmada deixe de ser entregue ao cliente por falha transitória de rede ou timeout.
- Evitar a complexidade e fragilidade de protocolos distribuídos de coordenação entre plataforma e múltiplos clientes externos.
- Adotar uma convenção amplamente reconhecida por equipes de integração B2B (alinhada a provedores consolidados de webhooks).
- Manter rastreabilidade ponta a ponta entre o registro na outbox, as retentativas e os envios recebidos pelo cliente.
- Alinhar a geração do identificador ao padrão UUID já utilizado nas entidades do repositório.

## Opções Consideradas

1. **Entrega *at-least-once* com identificador único `X-Event-Id` para deduplicação no cliente** — Garantir pelo menos uma entrega bem-sucedida e fornecer um UUID imutável por evento para que o receptor trate duplicidades de forma idempotente.
2. **Garantia de entrega *exactly-once* ponta a ponta** — Coordenar estado distribuído entre a plataforma emissora e cada cliente receptor para assegurar que cada evento seja entregue e aplicado exatamente uma única vez.
3. **Entrega *at-most-once* (*fire-and-forget* sem deduplicação)** *(alternativa plausível de arquitetura para comparação)* — Disparar o evento uma única vez sem retentativas e sem chave de idempotência.

## Decisão

Adotamos a **semântica de entrega *at-least-once*** combinada com **idempotência do lado do cliente via `X-Event-Id`**. No momento em que um evento de mudança de status entra na `webhook_outbox`, a plataforma gera um UUID único (`event_id`, seguindo o padrão UUID já adotado em `prisma/schema.prisma`) que permanece imutável durante todo o ciclo de vida do evento — incluindo retentativas por backoff exponencial e eventual replay manual a partir da DLQ.

Esse identificador é enviado tanto no corpo JSON (`event_id`) quanto no header HTTP **`X-Event-Id`**, acompanhado dos demais headers de contexto acordados (`X-Timestamp` para controle temporal e `X-Webhook-Id` para identificar qual cadastro disparou o envio). Fica explicitamente documentado no portal de desenvolvedor que clientes podem receber o mesmo evento mais de uma vez e devem realizar deduplicação utilizando o `X-Event-Id` antes de aplicar efeitos colaterais.

## Prós e Contras das Opções

### Opção 1: Entrega *at-least-once* com `X-Event-Id` (Escolhida)

**Prós:**

- Elimina perda silenciosa de notificações diante de timeouts ou quedas de rede após o cliente processar o request.
- Segue o padrão de mercado adotado por plataformas como Stripe e GitHub, reduzindo atrito de adoção pelos clientes B2B.
- Dispensa protocolos distribuídos de duas fases entre sistemas independentes, mantendo o emissor simples e previsível.
- O UUID único gerado na outbox serve simultaneamente para deduplicação no cliente, correlação em logs e auditoria de entregas.

**Contras:**

- Transfere ao cliente a responsabilidade de armazenar `event_id`s processados e tornar seu endpoint consumidor idempotente.
- Clientes que ignorarem a orientação de deduplicação podem sofrer efeitos colaterais duplicados durante retries ou replays de DLQ.
- Requer documentação clara e destacada no portal de desenvolvedor para alinhar expectativas contratuais antes do *go-live*.

### Opção 2: Garantia *exactly-once* ponta a ponta (Descartada)

**Prós:**

- Reduz a carga de controle de duplicidade na lógica de negócio do cliente receptor.
- Elimina risco teórico de processamento duplicado em consumidores não idempotentes.
- Oferece semântica mais forte no contrato abstrato de entrega.

**Contras:**

- Exige coordenação transacional bidirecional entre a plataforma e infraestruturas heterogêneas de clientes externos, impraticável sobre HTTP padrão.
- Aumenta drasticamente a complexidade de implementação, latência e superfície de falhas parciais.
- Foge completamente do prazo de três sprints e dos padrões de mercado para webhooks outbound.

### Opção 3: Entrega *at-most-once* (*fire-and-forget*) (Alternativa Plausível Não Adotada)

**Prós:**

- Evita completamente entregas duplicadas e dispensa controle de deduplicação no receptor.
- Simplifica o worker ao eliminar estados de retry e acompanhamento de reenvio.
- Reduz consumo de banco e tráfego de rede em cenários de instabilidade.

**Contras:**

- Qualquer falha momentânea de rede, timeout ou manutenção no cliente causa perda definitiva da notificação de mudança de status.
- Inviabiliza o objetivo de negócio de eliminar o polling manual em `GET /orders`, pois os clientes precisariam continuar consultando a API para detectar eventos perdidos.
- Incompatível com a política de retry exponencial e DLQ definida no ADR-003.

## Consequências

### Positivas

- Alinhamento completo entre a garantia transacional da outbox (ADR-001), o mecanismo de retries/DLQ (ADR-003) e o contrato público de entrega para os clientes B2B.
- Rastreabilidade unificada por `event_id` (UUID) desde a gravação na transação de `OrderService.changeStatus` até o histórico de entregas e eventuais investigações na DLQ.
- Contrato de integração familiar para equipes de engenharia dos clientes, facilitando adoção rápida por Atlas Comercial, MaxDistribuição e Nova Cargo.

### Negativas / Trade-offs

- A confiabilidade ponta a ponta depende de os integradores implementarem deduplicação pelo header `X-Event-Id`, o que torna a documentação de integração (a cargo de Produto) parte essencial da entrega.
- Replays manuais de DLQ e cenários de timeout após processamento no cliente inevitavelmente gerarão reenvios legítimos com o mesmo `X-Event-Id`, devendo ser tratados como comportamento esperado e não como erro da plataforma.
- Caso o sistema evolua no futuro para múltiplos workers (fora do escopo inicial), o contrato *at-least-once* já acomoda eventuais reprocessamentos concorrentes, mas aumenta a importância da idempotência no cliente.

## Referências

- `prisma/schema.prisma` (padrão UUID adotado nas chaves primárias de domínio)
- `src/modules/orders/order.service.ts` (`OrderService.changeStatus`)
- `prompts/contexto/documento.contexto.arquitetural.md`
- `TRANSCRICAO.md` (`[09:24] Diego`, `[09:25] Diego`, `[09:26] Marcos`, `[09:26] Larissa`, `[09:44] Diego`, `[09:51] Larissa`)
