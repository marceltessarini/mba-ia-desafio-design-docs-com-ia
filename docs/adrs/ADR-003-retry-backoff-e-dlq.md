# ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue

**Status:** Aceito
**Data:** 2026-12-14
**Relacionado a:**
- [ADR-001: Padrão Outbox no MySQL](./ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-004: Garantia de Entrega At-Least-Once com X-Event-Id](./ADR-004-entrega-at-least-once-e-event-id.md)
- [ADR-006: Reuso dos Padrões Existentes do Projeto](./ADR-006-reuso-de-padroes-do-projeto.md)

## Contexto

As notificações de webhook dependem da disponibilidade de servidores externos mantidos pelos clientes B2B, onde já foram observadas janelas de manutenção planejada de cerca de duas horas, além de possíveis indisponibilidades definitivas.

Era necessário definir uma política de retentativas capaz de absorver quedas temporárias sem manter eventos pendurados indefinidamente na outbox principal, além de um mecanismo seguro e auditável para tratar falhas permanentes.

## Decisão

Adotar **política de retry com backoff exponencial de 5 tentativas** na progressão **`1m / 5m / 30m / 2h / 12h`** (janela total próxima de 15 horas entre a primeira falha e a última tentativa). Esgotadas as tentativas, o evento é considerado falha permanente e movido para uma **Dead Letter Queue (DLQ) em tabela separada**, preservando evidência para investigação e reprocessamento.

O reprocessamento de eventos na DLQ será **manual** via operação administrativa que recoloca o evento na outbox como pendente, restrita obrigatoriamente à role **`ADMIN`** (reutilizando `requireRole` em `src/middlewares/auth.middleware.ts`) e com registro em log de quem acionou o replay para auditoria.

## Alternativas Consideradas

- **Retry indefinido com backoff (descartada):** deixaria eventos pendurados para sempre caso um cliente ficasse definitivamente fora do ar.
- **Política agressiva de 3 tentativas (descartada):** encerraria as tentativas em cerca de 30 minutos, descartando eventos durante janelas reais de manutenção planejada de ~2 horas.
- **Marcar falha permanente apenas na própria tabela da outbox (descartada):** manter uma tabela separada de DLQ deixa a leitura da outbox principal mais limpa e isola evidências para debug e reprocessamento.

## Consequências

### Positivas

- Cobre com folga indisponibilidades temporárias e manutenções planejadas (~2 horas) sem acumular eventos infinitamente.
- Mantém a outbox principal enxuta para o polling e garante controle administrativo auditado sobre reprocessamentos.

### Negativas e Trade-offs

- Indisponibilidades superiores a ~15 horas exigem intervenção manual de um administrador para reenviar os eventos, uma vez que notificações por e-mail como fallback foram adiadas para fase futura.
- Introduz uma tabela adicional (DLQ) e um fluxo administrativo dedicado para operação e suporte.
