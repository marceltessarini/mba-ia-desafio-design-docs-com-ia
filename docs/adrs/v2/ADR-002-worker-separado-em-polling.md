# ADR-002: Worker em Processo Separado com Polling no MySQL

**Status:** Aceito
**Data:** 2026-12-10
**Relacionado a:**
- [ADR-001: Padrão Outbox no MySQL](./ADR-001-outbox-no-mysql.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-backoff-e-dlq.md)
- [ADR-005: Autenticação HMAC-SHA256 e Secret por Endpoint](./ADR-005-hmac-sha256-e-secret-por-endpoint.md)
- [ADR-006: Reuso dos Padrões Existentes do Projeto](./ADR-006-reuso-de-padroes-do-projeto.md)

## Contexto

Com a persistência dos eventos de mudança de status na tabela `webhook_outbox` no MySQL (ADR-001), é necessário definir como esses registros serão lidos e disparados aos clientes B2B respeitando o limite aceitável de latência abaixo de 10 segundos.

Atualmente, o repositório possui apenas um entry-point de execução (`src/server.ts`), que sobe a API HTTP. Além disso, o MySQL não dispõe de um mecanismo nativo de notificação de processos externos equivalente ao `NOTIFY/LISTEN` do PostgreSQL, e os clientes não solicitaram garantia de ordenação global entre pedidos diferentes.

## Decisão

Executar o consumidor de webhooks como um **processo Node separado** da API HTTP, com novo entry-point em `src/worker.ts` (executado por script `npm run worker`) e lógica de processamento no módulo de webhooks (`src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`). O worker utiliza a mesma stack e conecta-se ao mesmo banco MySQL (`DATABASE_URL`), mas abrindo uma instância própria de `PrismaClient` (reaproveitando `createPrismaClient` em `src/config/database.ts`), visto que cada processo Node mantém seu próprio client.

A leitura da `webhook_outbox` será feita por **polling em loop a cada 2 segundos**, buscando os eventos pendentes mais antigos em batch pequeno ordenados por `created_at`, disparando as requisições e atualizando o status. A operação inicial será ***single-worker***, o que garante ordering implícita por `order_id` enquanto houver uma única instância ativa.

## Alternativas Consideradas

- **Rodar o worker no mesmo processo da API (`src/server.ts`) (descartada):** acopla a disponibilidade do processamento de webhooks ao ciclo de vida da API; se a instância da API reiniciar, o worker cai junto.
- **Triggers do MySQL para acionamento reativo (descartada):** triggers no MySQL executam apenas SQL e não notificam processos externos nativamente (ao contrário do `NOTIFY/LISTEN` do PostgreSQL); acionar o worker exigiria improvisos como escrita em arquivo ou chamadas a endpoints externos, enquanto o polling de 2 segundos já atende com folga o requisito de `< 10s`.
- **Múltiplos workers em paralelo com particionamento por `order_id` ou lock pessimista (adiada):** foi avaliada como problema futuro; na fase atual os clientes não pediram garantia de ordering global e o modelo *single-worker* evita essa complexidade inicial.

## Consequências

### Positivas

- Desacopla o ciclo de vida operacional do worker do servidor HTTP (`src/server.ts`), evitando que reinicializações da API derrubem o processamento da fila.
- Atende ao SLA acordado (`< 10s`) com latência mínima de 2 segundos no pior caso do ciclo de polling, validada com Produto.
- Mantém a mesma base de código, banco de dados e stack Prisma/Node, entregando ordering implícita por `order_id` sem locks distribuídos.

### Negativas e Trade-offs

- **Limitação conhecida de ordenação:** não há garantia de ordering global; a ordering por `order_id` só é preservada enquanto o sistema operar como *single-worker*. Escalar para múltiplas instâncias no futuro exigirá particionamento por `order_id` ou lock pessimista.
- Introduz um segundo processo a ser operado em paralelo à API e consultas periódicas a cada 2 segundos no MySQL.
- No código existente, `src/config/env.ts` valida variáveis exclusivas da API (como `JWT_SECRET`) no carregamento do módulo, o que acopla o ambiente do worker caso ele importe `src/config/database.ts` ou `src/shared/logger/index.ts` sem ajuste.
- Permanecem em aberto para definição no RFC/FDD o tamanho exato do batch de polling, a recuperação de eventos eventualmente presos em `processando` após queda do worker e a avaliação futura de *rate limiting* de saída (mantido em observação).

## Referências

- **Código:** `src/server.ts`, `src/config/database.ts` (`createPrismaClient`), `src/config/env.ts`, `package.json`.
- **Transcrição:** `[09:08] Diego`, `[09:09] Bruno`, `[09:09] Diego`, `[09:10] Marcos`, `[09:10] Larissa`, `[09:11] Diego`, `[09:11] Larissa`, `[09:11] Bruno`, `[09:12] Larissa`, `[09:12] Diego`, `[09:13] Bruno`, `[09:13] Diego`, `[09:13] Larissa`, `[09:14] Marcos`, `[09:28] Bruno`, `[09:29] Diego`, `[09:30] Bruno`, `[09:38] Diego`, `[09:39] Larissa`.

