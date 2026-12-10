# ADR-002: Worker em Processo Separado com Polling no MySQL

**Status:** Aceito
**Data:** 2026-12-10
**Depende de:** [ADR-001: Padrão Transactional Outbox no MySQL](./ADR-001-outbox-transacional-no-mysql.md)
**Relacionado a:**
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-005: Assinatura HMAC-SHA256 e Rotação de Secret por Endpoint](./ADR-005-assinatura-hmac-sha256-e-rotacao-de-secret-por-endpoint.md)
- [ADR-006: Reuso dos Padrões Arquiteturais e Estrutura Modular do Repositório](./ADR-006-reuso-de-padroes-e-estrutura-modular-do-repositorio.md)

## Contexto e Declaração do Problema

Com a adoção do padrão *Transactional Outbox* no MySQL (ADR-001), a plataforma precisa de um mecanismo confiável para ler os eventos pendentes da tabela `webhook_outbox` e disparar as requisições HTTP para os clientes B2B dentro do SLA acordado de entrega inferior a 10 segundos.

Atualmente, a aplicação possui apenas um ponto de entrada executável (`src/server.ts`), responsável exclusivamente por servir a API REST Express. Executar o processamento contínuo de webhooks dentro desse mesmo processo acoplaria o ciclo de vida da entrega assíncrona a reinicializações, deploys ou picos de tráfego da API HTTP. Além disso, o MySQL não oferece um mecanismo nativo de publicação/assinatura externa equivalente ao `NOTIFY/LISTEN` do PostgreSQL, exigindo uma decisão clara sobre como o consumidor detectará novos eventos e lidará com ordenação.

## Fatores de Decisão

- Atender com margem confortável ao requisito de latência de entrega abaixo de 10 segundos.
- Isolar falhas, reinicializações e consumo de recursos entre o serviço de API HTTP e o processamento assíncrono de webhooks.
- Manter simplicidade operacional e mesma stack tecnológica (Node.js, TypeScript, Prisma e MySQL) sem mecanismos frágeis de notificação externa.
- Preservar entrega ordenada por pedido (`order_id`) no cenário inicial sem antecipar complexidade de coordenação distribuída.

## Opções Consideradas

1. **Worker em processo Node separado com polling a cada 2 segundos (*single-worker*)** — Novo entry-point (`src/worker.ts`) no mesmo repositório, conectado ao mesmo MySQL com instância própria de `PrismaClient`, lendo eventos pendentes em batches pequenos a cada 2 segundos.
2. **Worker embutido no mesmo processo da API (`src/server.ts`)** — Executar o loop de consumo de eventos em background dentro da própria instância do servidor Express.
3. **Acionamento reativo via triggers no MySQL ou topologia multi-worker com particionamento/lock pessimista** — Usar triggers de banco para disparar notificações imediatas ou já nascer com múltiplos workers concorrentes coordenados por lock pessimista.

## Decisão

Adotamos um **worker em processo separado** com ponto de entrada dedicado em `src/worker.ts` (executável via script `npm run worker`) e lógica de processamento encapsulada no módulo de webhooks (`src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`). O processo compartilha o mesmo banco MySQL (`DATABASE_URL`) e a mesma stack, mas instancia seu próprio `PrismaClient` (reutilizando `createPrismaClient` em `src/config/database.ts`).

O worker operará em **loop de polling a cada 2 segundos**, buscando os eventos pendentes mais antigos em batches pequenos ordenados por `created_at`, processando os envios e atualizando seu estado. A latência mínima de 2 segundos no pior caso de ciclo de polling foi formalmente validada com Produto por atender com folga a meta de `< 10s`. Inicialmente, o sistema rodará em modelo ***single-worker***, o que proporciona ordering implícita por `order_id` sem coordenação distribuída; escalar para múltiplos workers com particionamento ou lock pessimista fica explicitamente postergado para o futuro.

## Prós e Contras das Opções

### Opção 1: Worker em processo separado com polling de 2s (*single-worker*) (Escolhida)

**Prós:**

- Isola o ciclo de vida do consumo de webhooks: reinicializações ou deploys da API não interrompem o worker e vice-versa.
- Polling de 2 segundos atende confortavelmente o SLA de `< 10s` usando consultas simples apoiadas nos índices da outbox (`status` e `created_at`).
- Evita improvisos sobre limitações do MySQL e reaproveita integralmente o repositório, tipos Prisma e utilitários compartilhados.
- O modelo *single-worker* entrega ordering implícita por `order_id` de forma simples, sem complexidade de locks distribuídos na primeira versão.

**Contras:**

- Introduz um segundo processo em execução que precisa ser gerenciado, monitorado e reiniciado em produção junto à API.
- Impõe uma latência base de até 2 segundos antes do início do processamento, além de gerar consultas periódicas contínuas ao MySQL mesmo em períodos ociosos.
- Não suporta escalabilidade horizontal imediata: subir mais de uma réplica sem lock pessimista ou particionamento quebra a ordering por `order_id` e aumenta entregas duplicadas.

### Opção 2: Worker embutido no mesmo processo da API (`src/server.ts`) (Descartada)

**Prós:**

- Mantém um único processo em execução e um único artefato operacional para deploy.
- Compartilha o mesmo pool de conexões do `PrismaClient` da API.
- Dispensa criação de novo entry-point e scripts operacionais adicionais.

**Contras:**

- Qualquer reinício, falha não tratada ou redeploy da API derruba imediatamente o processamento de webhooks.
- Escalar horizontalmente a API HTTP multiplicaria automaticamente instâncias do worker, quebrando a premissa de *single-worker* e gerando disputa pela tabela outbox.
- Disputa memória e event loop com requisições síncronas dos usuários e operadores da plataforma.

### Opção 3: Triggers no MySQL ou topologia multi-worker com lock pessimista (Descartada / Adiada)

**Prós:**

- Uma abordagem reativa reduziria a latência inicial de espera em comparação ao ciclo fixo de 2 segundos.
- Múltiplos workers com particionamento por `order_id` ou lock pessimista suportariam maior throughput desde o início.
- Evitaria consultas periódicas de polling em períodos sem eventos.

**Contras:**

- O MySQL não possui listener nativo para notificar processos externos a partir de triggers, exigindo artifícios frágeis (como escrita em arquivo ou chamadas externas a partir do banco).
- Implementar particionamento ou lock pessimista agora antecipa complexidade operacional para um volume que não exige múltiplas instâncias.
- Clientes não solicitaram garantia de ordering global, apenas notificações confiáveis por pedido.

## Consequências

### Positivas

- Separação clara de responsabilidades operacionais entre API HTTP (`src/server.ts`) e processamento assíncrono (`src/worker.ts`), preservando a mesma base de código.
- Comportamento previsível dentro do SLA (`< 10s`) e ordenação implícita por `order_id` atendendo à necessidade atual dos clientes B2B.
- Caminho de evolução documentado e conhecido: quando houver necessidade de escala horizontal, o modelo evolui para particionamento por `order_id` ou lock pessimista.

### Negativas / Trade-offs

- Limitação conhecida e documentada: **não há garantia de ordering global**, e a ordering por `order_id` só é preservada enquanto houver uma única instância ativa do worker.
- O arquivo `src/config/env.ts` hoje valida variáveis exclusivas da API (como `JWT_SECRET`) no momento do carregamento; ao reutilizar `src/config/database.ts` e `src/shared/logger/index.ts` no worker, será necessário tratar esse acoplamento ou manter a variável no ambiente do worker.
- A ausência de *rate limiting* de saída nesta primeira versão (mantido em observação para avaliação futura) significa que picos de mudança de status serão despachados no ritmo do worker.
- Parâmetros operacionais não fechados na reunião — tamanho exato do batch de polling e estratégia de recuperação (*lease/timeout*) caso o worker caia deixando linhas em `processando` — permanecem como pontos a consolidar no RFC e detalhar no FDD.

## Referências

- `src/server.ts`
- `src/config/database.ts` (`createPrismaClient`)
- `src/config/env.ts`
- `prompts/contexto/documento.contexto.arquitetural.md`
- `TRANSCRICAO.md` (`[09:09] Diego`, `[09:10] Larissa`, `[09:11] Diego`, `[09:12] Diego`, `[09:13] Larissa`, `[09:30] Bruno`)
