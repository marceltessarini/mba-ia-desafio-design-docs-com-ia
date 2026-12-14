# ADR-002: Worker em Processo Separado com Polling no MySQL

**Status:** Aceito
**Data:** 2026-12-14
**Relacionado a:**
- [ADR-001: Padrão Outbox no MySQL](./ADR-001-outbox-no-mysql.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-backoff-e-dlq.md)
- [ADR-005: Autenticação HMAC-SHA256 e Secret por Endpoint](./ADR-005-hmac-sha256-e-secret-por-endpoint.md)
- [ADR-006: Reuso dos Padrões Existentes do Projeto](./ADR-006-reuso-de-padroes-do-projeto.md)

## Contexto

Com os eventos persistidos na outbox do MySQL (ADR-001), é necessário um consumidor capaz de ler e disparar as notificações dentro da latência aceitável abaixo de 10 segundos.

Atualmente a aplicação executa em um único processo HTTP (`src/server.ts`), o MySQL não oferece listener nativo para notificar processos externos (como o `NOTIFY/LISTEN` do PostgreSQL) e os clientes não solicitaram garantia de ordenação global entre pedidos distintos.

## Decisão

Executar o consumidor de webhooks em um **processo separado** da API HTTP, compartilhando a mesma stack e o mesmo banco MySQL com instância própria de `PrismaClient` (via `src/config/database.ts`), evitando que reinicializações da API derrubem o processamento de entregas.

A leitura da outbox será feita por **polling em loop a cada 2 segundos**, processando os eventos pendentes mais antigos em lotes pequenos, o que atende com folga à meta de latência abaixo de 10 segundos (pior caso de 2 segundos validado com Produto). Inicialmente o sistema operará em modelo ***single-worker***, garantindo ordenação implícita por pedido (`order_id`).

## Alternativas Consideradas

- **Executar o worker dentro da mesma instância da API (`src/server.ts`) (descartada):** qualquer reinicialização da API interromperia o worker junto.
- **Triggers no MySQL para disparo reativo (descartada):** triggers no MySQL executam apenas SQL e não notificam processos externos nativamente, exigindo improvisos frágeis quando o polling de 2 segundos já atende o SLA.
- **Múltiplos workers em paralelo com particionamento por `order_id` ou lock pessimista (adiada):** complexidade desnecessária no momento, já que clientes não exigiram ordenação global e a escala horizontal fica para uma fase futura.

## Consequências

### Positivas

- Isola o ciclo de vida operacional do worker em relação à API HTTP sem introduzir nova stack ou banco adicional.
- Atende ao SLA acordado (`< 10s`) com mecanismo simples de polling e ordenação implícita por pedido.

### Negativas e Trade-offs

- **Limitação conhecida de ordenação:** não há garantia de ordenação global, e a ordenação por `order_id` só se mantém enquanto operar como *single-worker*; escalar para múltiplos workers no futuro exigirá particionamento ou lock pessimista.
- Adiciona um segundo processo a operar em paralelo à API e consultas periódicas constantes a cada 2 segundos no MySQL.
