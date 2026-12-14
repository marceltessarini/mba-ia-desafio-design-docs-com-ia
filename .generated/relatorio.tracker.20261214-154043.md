# Relatório de Auditoria do Tracker de Rastreabilidade

- **Data/Hora:** 2026-12-14 15:40:43 (-03:00)
- **Escopo auditado:** `docs/adrs/ADR-*.md` (6 arquivos oficiais; ignorados `docs/adrs/README.md`, `docs/adrs/v1/` e `docs/adrs/v2/`)
- **Tracker atualizado:** `docs/TRACKER.md`

---

## 1. Cobertura por Arquivo e Aderência aos Critérios de Aceite

| Arquivo | Itens Identificáveis | Itens no Tracker | Cobertura (%) | Linhas `TRANSCRICAO` | Linhas `CODIGO` | Status (≥ 80%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `docs/adrs/ADR-001-outbox-no-mysql.md` | 13 | 12 | 92,3% | 10 | 2 | ✅ |
| `docs/adrs/ADR-002-worker-separado-em-polling.md` | 9 | 8 | 88,9% | 6 | 2 | ✅ |
| `docs/adrs/ADR-003-retry-backoff-e-dlq.md` | 12 | 11 | 91,7% | 9 | 2 | ✅ |
| `docs/adrs/ADR-004-entrega-at-least-once-e-event-id.md` | 7 | 6 | 85,7% | 5 | 1 | ✅ |
| `docs/adrs/ADR-005-hmac-sha256-e-secret-por-endpoint.md` | 9 | 8 | 88,9% | 7 | 1 | ✅ |
| `docs/adrs/ADR-006-reuso-de-padroes-do-projeto.md` | 11 | 9 | 81,8% | 6 | 3 | ✅ |
| **Total (escopo ADRs)** | **61** | **54** | **88,5%** | **43 (79,6%)** | **11 (20,4%)** | **✅** |

### Verificação consolidada das 3 metas obrigatórias (`EnunciadoDesafio.md`)
- **Cobertura mínima geral ≥ 80%:** **88,5%** (54 de 61 itens identificáveis; todos os 6 ADRs individualmente ≥ 80%) — **ATENDIDO ✅**
- **Proporção de linhas `Fonte = TRANSCRICAO` (formato `[hh:mm] Nome`) ≥ 70%:** **79,6%** (43 de 54 linhas, todas conferidas literalmente contra `TRANSCRICAO.md`) — **ATENDIDO ✅**
- **Quantidade de linhas `Fonte = CODIGO` (caminho real) ≥ 5 linhas:** **11 linhas** (cobrindo 11 arquivos reais verificados no repositório) — **ATENDIDO ✅**

---

## 2. O que Ficou de Fora

Nenhum requisito, decisão fechada ou alternativa descartada ficou sem linha no tracker. Os **7 itens** sem linha própria correspondem apenas a ponteiros de fronteira para questões em aberto no RFC/FDD ou a itens já rastreados em outro ADR:

- **`docs/adrs/ADR-001-outbox-no-mysql.md` (1 item):**
  - Ponteiro final para o RFC/FDD sobre a lista definitiva de "campos básicos da order" além de `total_cents` e sobre a confirmação de emissão de evento em `OrderService.create` (`PENDING`) — será rastreado formalmente quando documentado em `docs/RFC.md`. *(A ausência de lock pessimista/otimista em `OrderService.changeStatus` não recebeu linha separada por integrar o contexto transacional já coberto em `ADR-001-COD-01`.)*
- **`docs/adrs/ADR-002-worker-separado-em-polling.md` (1 item):**
  - Ponteiro final para o RFC/FDD sobre tamanho exato do batch de polling, recuperação de eventos presos em `processando` após queda do worker e avaliação futura de *rate limiting* de saída — será rastreado em `docs/RFC.md`.
- **`docs/adrs/ADR-003-retry-backoff-e-dlq.md` (1 item):**
  - Ponteiro final para o RFC/FDD sobre desambiguação de 5 execuções totais vs. 1 inicial + 5 retries, classificação de status HTTP retentáveis e política de retenção/limite de replays da DLQ — será rastreado em `docs/RFC.md`.
- **`docs/adrs/ADR-004-entrega-at-least-once-e-event-id.md` (1 item):**
  - Referência cruzada contextual à geração do evento em `OrderService.changeStatus` (já rastreada em `ADR-001-COD-01`) e consequência operacional derivada de clientes não idempotentes (desdobramento direto de `ADR-004-TRD-01`).
- **`docs/adrs/ADR-005-hmac-sha256-e-secret-por-endpoint.md` (1 item):**
  - Ponteiro final para o RFC/FDD sobre formato exato de `X-Signature` durante o *grace period* de 24h, inclusão de `X-Timestamp` no cálculo do HMAC e estratégia de proteção da secret em repouso — será rastreado em `docs/RFC.md`.
- **`docs/adrs/ADR-006-reuso-de-padroes-do-projeto.md` (2 itens):**
  - Dois trade-offs compartilhados que consolidam achados já rastreados nos ADRs de origem: lacuna de `redactPaths`/nome de serviço em `src/shared/logger/index.ts` (rastreada em `ADR-005-COD-01`) e ausência de namespace `/admin` em `src/routes/index.ts` (rastreada em `ADR-003-COD-01`).

---

## 3. Itens sem Origem Verificável (Auditoria Anti-Alucinação)

- **Nenhum item sem origem verificável foi encontrado nos 6 ADRs auditados.**
- Todas as 43 referências de `TRANSCRICAO` foram validadas literalmente quanto a timestamp e falante em `TRANSCRICAO.md`, e todos os 11 caminhos registrados em `CODIGO` existem no repositório e refletem o comportamento verificado do código-fonte.
- Arquivos futuros mencionados nas decisões (como `src/worker.ts` e `src/modules/webhooks/*`) foram corretamente atribuídos à `TRANSCRICAO`, e não à `CODIGO`.
