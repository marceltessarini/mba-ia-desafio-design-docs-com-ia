# ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue

**Status:** Aceito
**Data:** 2026-12-10
**Depende de:**
- [ADR-001: Padrão Transactional Outbox no MySQL](./ADR-001-outbox-transacional-no-mysql.md)
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
**Relacionado a:**
- [ADR-004: Garantia de Entrega At-Least-Once com Idempotência via X-Event-Id](./ADR-004-entrega-at-least-once-com-idempotencia-via-event-id.md)
- [ADR-006: Reuso dos Padrões Arquiteturais e Estrutura Modular do Repositório](./ADR-006-reuso-de-padroes-e-estrutura-modular-do-repositorio.md)

## Contexto e Declaração do Problema

Webhooks outbound dependem da disponibilidade e do tempo de resposta de endpoints mantidos fora da infraestrutura da plataforma. Clientes B2B passam periodicamente por janelas de manutenção planejada (já observadas com duração em torno de duas horas) ou instabilidades transitórias de rede, e também podem desativar endpoints sem aviso prévio.

Sem uma política estruturada de timeout, retentativas e descarte controlado, o worker pode ficar bloqueado indefinidamente em clientes lentos, descartar eventos prematuramente durante indisponibilidades curtas ou acumular falhas permanentes poluindo a fila ativa da `webhook_outbox`. Além disso, quando um evento falha de forma definitiva, a equipe de operações precisa de visibilidade sobre o motivo da falha e de um mecanismo seguro e auditável para reprocessar entregas após a recuperação do cliente.

## Fatores de Decisão

- Absorver indisponibilidades temporárias e manutenções planejadas de clientes (superiores a duas horas) sem perda de notificações.
- Evitar acúmulo infinito de eventos para clientes permanentemente offline ou endpoints descontinuados.
- Proteger o throughput do worker limitando o tempo máximo de espera por resposta HTTP.
- Manter a tabela `webhook_outbox` limpa e performática para o polling contínuo do worker.
- Restringir e auditar operações manuais de reprocessamento para impedir manipulação indevida por operadores sem privilégio administrativo.

## Opções Consideradas

1. **Retry com backoff exponencial (5 tentativas: `1m/5m/30m/2h/12h`), timeout de 10s e DLQ em tabela separada (`webhook_dead_letter`) com replay manual `ADMIN`** — Retentativas progressivas cobrindo ~15 horas, isolamento de falhas permanentes em tabela própria e reprocessamento controlado.
2. **Retry indefinido ou política curta de apenas 3 tentativas (~30 minutos)** — Retentar para sempre com backoff ou encerrar rapidamente após 3 falhas.
3. **Persistir falhas permanentes como status `failed` na própria `webhook_outbox`** — Manter os eventos irrecuperáveis na tabela principal sem criar uma tabela dedicada de DLQ.

## Decisão

Adotamos uma política de resiliência composta por **timeout HTTP de 10 segundos** por envio, **5 tentativas com backoff exponencial** na progressão **`1m / 5m / 30m / 2h / 12h`** (cobrindo cerca de 15 horas entre a primeira falha e a última tentativa) e encaminhamento para uma **Dead Letter Queue (DLQ) em tabela separada** (`webhook_dead_letter`) após o esgotamento das tentativas.

A tabela `webhook_dead_letter` armazena o payload do evento, o motivo da falha e o timestamp, mantendo a outbox principal enxuta para o polling e servindo como evidência para investigação. O reprocessamento será manual via endpoint administrativo (`POST /admin/webhooks/dead-letter/:id/replay`), que recoloca o evento na `webhook_outbox` como pendente. Esse endpoint exige obrigatoriamente a role `ADMIN` (reutilizando `authenticate` e `requireRole` de `src/middlewares/auth.middleware.ts`) e registra em log estruturado o usuário responsável (`req.user.id`) para fins de auditoria.

## Prós e Contras das Opções

### Opção 1: Backoff `1m/5m/30m/2h/12h` + timeout 10s + tabela `webhook_dead_letter` + replay `ADMIN` (Escolhida)

**Prós:**

- A janela de ~15 horas absorve folgadamente manutenções planejadas de clientes (~2 horas) sem descartar eventos legítimos.
- O teto de 5 tentativas impede que clientes abandonados mantenham eventos pendurados eternamente no ciclo de processamento.
- Separar `webhook_dead_letter` preserva a eficiência das consultas de polling na `webhook_outbox` e cria histórico estruturado para debug.
- O replay manual restrito a `ADMIN` com auditoria evita ações acidentais de operadores comuns e mantém rastreabilidade operacional.

**Contras:**

- Introduz uma tabela adicional (`webhook_dead_letter`) e um fluxo administrativo extra para manutenção e testes.
- Requer intervenção manual de um administrador para reenviar eventos após janelas de indisponibilidade superiores a 15 horas.
- Não inclui notificação proativa por e-mail ao cliente em caso de falhas consecutivas (explicitamente adiada para fase futura).

### Opção 2: Retry indefinido ou apenas 3 tentativas (~30 minutos) (Descartada)

**Prós:**

- Com 3 tentativas, falhas permanentes são encerradas rapidamente com menor retenção na outbox.
- Com retry indefinido, nenhum evento exige replay manual caso o cliente volte dias depois.
- Menor janela temporal de acompanhamento de estados intermediários.

**Contras:**

- 3 tentativas em ~30 minutos descartariam notificações legítimas durante manutenções planejadas de 2 horas já observadas em clientes reais.
- Retry indefinido acumula carga perpétua de eventos mortos na outbox para clientes que deixam de existir ou trocam de URL sem atualizar o cadastro.
- Ambas as variantes desequilibram o trade-off entre resiliência operacional e higiene da fila.

### Opção 3: Manter falhas permanentes na própria `webhook_outbox` (Descartada)

**Prós:**

- Evita criar e migrar uma tabela adicional no MySQL (`webhook_dead_letter`).
- Simplifica o replay, bastando alterar o status do registro na mesma tabela.
- Reduz a quantidade de modelos Prisma a manter.

**Contras:**

- Mistura fila operacional ativa com registros mortos de investigação, aumentando o volume e o custo de manutenção dos índices da outbox.
- Dificulta isolar metadados específicos de falha definitiva, auditoria de debug e políticas distintas de retenção entre fila ativa e DLQ.
- Degrada a clareza arquitetural entre eventos em processamento e eventos em estado terminal de erro.

## Consequências

### Positivas

- Resiliência calibrada para a realidade dos clientes B2B (protegendo contra quedas de até ~15 horas) sem comprometer o worker com requisições lentas (timeout de 10s) ou filas infinitas.
- Separação limpa entre fluxo operacional (`webhook_outbox`) e quarentena/investigação (`webhook_dead_letter`), com recuperação controlada e auditável via `requireRole('ADMIN')`.
- Preserva evidência estruturada (payload, motivo da falha e timestamp) para suporte aos clientes e diagnóstico de incidentes.

### Negativas / Trade-offs

- Atualmente `src/routes/index.ts` não possui namespace `/admin` e expõe todas as rotas sob `/api/v1`, exigindo padronização explícita do caminho da rota de replay.
- Existe um risco de segurança pré-existente na codebase: `POST /api/v1/auth/register` (`src/modules/auth/auth.routes.ts`) é público e permite cadastrar usuários com `role: ADMIN`, o que enfraquece a barreira de privilégio do replay caso não seja mitigado em produção.
- Ficam na fronteira do RFC/FDD definições complementares não fechadas na reunião: classificação exata de códigos HTTP que disparam retry versus falha imediata, desambiguação se "5 tentativas" equivale a 1 inicial + 4 retries ou 1 inicial + 5 retries, e política de retenção/limite de replays da DLQ.

## Referências

- `src/middlewares/auth.middleware.ts` (`authenticate`, `requireRole`)
- `src/routes/index.ts`
- `src/modules/auth/auth.routes.ts`
- `prompts/contexto/documento.contexto.arquitetural.md`
- `TRANSCRICAO.md` (`[09:15] Diego`, `[09:16] Diego`, `[09:17] Larissa`, `[09:18] Diego`, `[09:36] Sofia`, `[09:42] Diego`)
