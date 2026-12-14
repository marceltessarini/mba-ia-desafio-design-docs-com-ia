# ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue

**Status:** Aceito
**Data:** 2026-12-10
**Relacionado a:**
- [ADR-001: Padrão Outbox no MySQL](./ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-004: Garantia de Entrega At-Least-Once com X-Event-Id](./ADR-004-entrega-at-least-once-e-event-id.md)
- [ADR-006: Reuso dos Padrões Existentes do Projeto](./ADR-006-reuso-de-padroes-do-projeto.md)

## Contexto

Os disparos de webhook ocorrem para endpoints externos operados pelos clientes B2B, que estão sujeitos a lentidão, falhas temporárias de rede e manutenções planejadas — na reunião foi citado histórico de clientes com indisponibilidade de cerca de duas horas em manutenção planejada. Também é possível que um cliente fique definitivamente offline.

O sistema precisava de uma política clara de timeout, retentativas, tratamento de falhas permanentes e reprocessamento manual controlado, evitando tanto a perda prematura de eventos quanto o acúmulo infinito na tabela `webhook_outbox`.

## Decisão

Adotar **timeout HTTP de 10 segundos** por tentativa (respostas acima de 10s são tratadas como falha e marcadas para retry) e **política de retry com backoff exponencial de 5 tentativas** na progressão **`1m / 5m / 30m / 2h / 12h`** — totalizando quase 15 horas entre a primeira falha e a última tentativa.

Esgotadas as tentativas, o evento é considerado falha permanente e movido para uma **Dead Letter Queue (DLQ) em tabela separada** (`webhook_dead_letter`), armazenando o payload, o motivo da falha e o timestamp. O reprocessamento será manual por meio do endpoint administrativo `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente. Esse endpoint exige obrigatoriamente a role `ADMIN` (reaproveitando `authenticate` e `requireRole` em `src/middlewares/auth.middleware.ts`) e deve registrar em log quem executou o replay para auditoria (`req.user.id`).

## Alternativas Consideradas

- **Retry indefinido com backoff (descartada):** faria eventos de clientes que saíram do ar definitivamente ficarem pendurados para sempre no ciclo de processamento.
- **Política mais agressiva de 3 tentativas (descartada):** encerraria as tentativas em cerca de 30 minutos, descartando notificações durante janelas reais de manutenção planejada de ~2 horas já observadas em clientes.
- **Marcar falha permanente como `failed` na própria `webhook_outbox` (descartada):** manter a DLQ em uma tabela separada (`webhook_dead_letter`) deixa a leitura da outbox principal mais limpa e preserva evidência dedicada para debug e reprocessamento.

## Consequências

### Positivas

- A janela aproximada de 15 horas absorve indisponibilidades temporárias e manutenções planejadas dos clientes sem manter eventos eternamente na fila.
- O timeout de 10 segundos impede que clientes lentos bloqueiem o worker por tempo indeterminado.
- A tabela `webhook_dead_letter` mantém a `webhook_outbox` enxuta para o polling e guarda evidência (payload, motivo da falha e timestamp) para investigação e replay manual.
- O controle por `requireRole('ADMIN')` com log de auditoria impede que operadores comuns manipulem a fila de entregas.

### Negativas e Trade-offs

- Eventos que falharem por mais de ~15 horas dependem de intervenção manual de um administrador para replay; o envio de e-mail como fallback de alerta ao cliente ficou fora de escopo desta fase.
- No código atual, `src/routes/index.ts` monta todas as rotas sob `/api/v1` e não possui namespace `/admin`, exigindo definir o encaixe exato da rota de replay.
- **Risco pré-existente no código:** `POST /api/v1/auth/register` (`src/modules/auth/auth.routes.ts` e `src/modules/auth/auth.schemas.ts`) é público e permite criar usuários com `role: ADMIN`, o que enfraquece a barreira de privilégio do endpoint de replay se mantido aberto em produção.
- Ficam em aberto para o RFC/FDD a desambiguação de contagem entre 5 execuções totais versus 1 inicial + 5 retries, quais status HTTP disparam retry versus falha imediata e a política de retenção/limite de replays da DLQ.

## Referências

- **Código:** `src/middlewares/auth.middleware.ts` (`authenticate`, `requireRole`), `src/routes/index.ts`, `src/modules/auth/auth.routes.ts`, `src/modules/auth/auth.schemas.ts`.
- **Transcrição:** `[09:14] Larissa`, `[09:15] Diego`, `[09:16] Bruno`, `[09:16] Diego`, `[09:17] Diego`, `[09:17] Marcos`, `[09:17] Larissa`, `[09:18] Diego`, `[09:18] Bruno`, `[09:19] Larissa`, `[09:35] Diego`, `[09:36] Sofia`, `[09:36] Larissa`, `[09:37] Marcos`, `[09:37] Larissa`, `[09:42] Sofia`, `[09:42] Diego`.

