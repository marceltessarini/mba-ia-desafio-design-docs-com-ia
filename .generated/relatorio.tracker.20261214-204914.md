# Relatório de Auditoria do Tracker de Rastreabilidade

- **Data/Hora:** 2026-12-14 20:49:14 (-03:00)
- **Escopo auditado:** `docs/adrs/ADR-*.md` (6 ADRs oficiais finais; ignorados `docs/adrs/README.md` e subpastas `v1/`, `v2/`, `v3/`)
- **Documentos ainda indisponíveis (em template):** `docs/RFC.md`, `docs/FDD.md`, `docs/PRD.md` — não processados nesta rodada (serão incluídos incrementalmente quando elaborados).
- **Tracker atualizado:** `docs/TRACKER.md`

---

## 1. Cobertura por Arquivo e Aderência aos Critérios de Aceite

| Arquivo | Itens Identificáveis | Itens no Tracker | Cobertura (%) | Linhas `TRANSCRICAO` | Linhas `CODIGO` | Status (≥ 80%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `docs/adrs/ADR-001-outbox-no-mysql.md` | 10 | 10 | 100,0% | 9 | 1 | ✅ |
| `docs/adrs/ADR-002-worker-separado-em-polling.md` | 8 | 8 | 100,0% | 6 | 2 | ✅ |
| `docs/adrs/ADR-003-retry-backoff-e-dlq.md` | 9 | 9 | 100,0% | 8 | 1 | ✅ |
| `docs/adrs/ADR-004-entrega-at-least-once-e-event-id.md` | 5 | 5 | 100,0% | 4 | 1 | ✅ |
| `docs/adrs/ADR-005-hmac-sha256-e-secret-por-endpoint.md` | 6 | 6 | 100,0% | 6 | 0 | ✅ |
| `docs/adrs/ADR-006-reuso-de-padroes-do-projeto.md` | 9 | 9 | 100,0% | 5 | 4 | ✅ |
| **Total (escopo ADRs)** | **47** | **47** | **100,0%** | **38 (80,9%)** | **9 (19,1%)** | **✅** |

### Verificação consolidada das 3 metas obrigatórias (`EnunciadoDesafio.md`)
- **Cobertura mínima geral ≥ 80%:** **100,0%** (47 de 47 itens identificáveis nos 6 ADRs) — **ATENDIDO ✅**
- **Proporção de linhas `Fonte = TRANSCRICAO` (formato `[hh:mm] Nome`) ≥ 70%:** **80,9%** (38 de 47 linhas, todas conferidas literalmente em `TRANSCRICAO.md`) — **ATENDIDO ✅**
- **Quantidade de linhas `Fonte = CODIGO` (caminho real) ≥ 5 linhas:** **9 linhas** (cobrindo 9 arquivos reais distintos verificados no repositório) — **ATENDIDO ✅**

---

## 2. O que Ficou de Fora

- **Nos 6 ADRs auditados:** nenhum requisito, decisão, alternativa descartada ou trade-off principal ficou sem linha no tracker. Ficaram sem linha isolada apenas citações secundárias agrupadas em linhas já registradas ou consequências conectivas redundantes:
  - `docs/adrs/ADR-001-outbox-no-mysql.md`: referência auxiliar a `src/modules/orders/order.status.ts` (agrupada no contexto transacional de `ADR-001-COD-01`) e consequência de rollback por erro na outbox (já coberta na decisão atômica `ADR-001-DEC-01`).
  - `docs/adrs/ADR-002-worker-separado-em-polling.md`: consequência operacional geral de manter um segundo processo e consultas periódicas a cada 2s (desdobramento direto de `ADR-002-DEC-01` e `ADR-002-DEC-02`).
  - `docs/adrs/ADR-003-retry-backoff-e-dlq.md`: consequência operacional de introduzir uma tabela adicional e fluxo administrativo dedicado (desdobramento direto de `ADR-003-DEC-02` e `ADR-003-DEC-03`).
  - `docs/adrs/ADR-006-reuso-de-padroes-do-projeto.md`: observação final de que utilitários compartilhados demandarão ajustes pontuais de extensibilidade na implementação detalhada (detalhamento reservado ao FDD).
- **No restante do pacote:** `docs/RFC.md`, `docs/FDD.md` e `docs/PRD.md` ainda estão em estado de template (`<!-- documento a ser elaborado -->`) e não possuem conteúdo auditável nesta rodada.

---

## 3. Itens sem Origem Verificável (Auditoria Anti-Alucinação)

- **Nenhum item sem origem verificável foi encontrado nos 6 ADRs auditados.**
- Todas as 38 localizações de `TRANSCRICAO` foram validadas literalmente quanto a timestamp e falante em `TRANSCRICAO.md`, e todos os 9 caminhos registrados em `CODIGO` existem no repositório e correspondem ao comportamento real do código-fonte.
