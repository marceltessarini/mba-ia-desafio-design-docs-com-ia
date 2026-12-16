# Relatório de Auditoria — Tracker de Rastreabilidade (`docs/FDD.md`)

- **Data/Hora da execução:** 2026-12-16 15:50:47 (-03:00)
- **Prompt executado:** `prompts/gerar.tracker.rastreabilidade.md`
- **Escopo desta rodada:** `docs/FDD.md` (atualização incremental em `docs/TRACKER.md`, preservando integralmente as 103 linhas previamente validadas de `docs/adrs/ADR-*.md` e `docs/RFC.md`)
- **Fontes de verdade verificadas:** `TRANSCRICAO.md`, `src/`, `prisma/schema.prisma`, `package.json`, `tsconfig.json` e `docker-compose.yml`

---

## 1. Cobertura por Arquivo e Aderência aos Critérios de Aceite

### Escopo auditado nesta rodada e consolidado em `docs/TRACKER.md`

| Arquivo | Itens Identificáveis | Itens no Tracker | Cobertura (%) | Linhas `TRANSCRICAO` | Linhas `CODIGO` | Status (≥ 80%) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| `docs/FDD.md` *(rodada atual)* | 75 | 67 | 89,3% | 46 | 21 | Aprovado |
| `docs/RFC.md` *(preservado)* | 58 | 56 | 96,6% | 45 | 11 | Aprovado |
| `docs/adrs/ADR-001-outbox-no-mysql.md` *(preservado)* | 10 | 10 | 100,0% | 9 | 1 | Aprovado |
| `docs/adrs/ADR-002-worker-separado-em-polling.md` *(preservado)* | 8 | 8 | 100,0% | 6 | 2 | Aprovado |
| `docs/adrs/ADR-003-retry-backoff-e-dlq.md` *(preservado)* | 9 | 9 | 100,0% | 8 | 1 | Aprovado |
| `docs/adrs/ADR-004-entrega-at-least-once-e-event-id.md` *(preservado)* | 5 | 5 | 100,0% | 4 | 1 | Aprovado |
| `docs/adrs/ADR-005-hmac-sha256-e-secret-por-endpoint.md` *(preservado)* | 6 | 6 | 100,0% | 6 | 0 | Aprovado |
| `docs/adrs/ADR-006-reuso-de-padroes-do-projeto.md` *(preservado)* | 9 | 9 | 100,0% | 5 | 4 | Aprovado |
| **Total Consolidado (`docs/TRACKER.md`)** | **180** | **170** | **94,4%** | **129 (75,9%)** | **41 (24,1%)** | **Aprovado** |

> **Nota sobre documentos pendentes:** `docs/PRD.md` ainda permanece em template e será incorporado incrementalmente na próxima rodada.

### Verificação consolidada das 3 metas obrigatórias de `EnunciadoDesafio.md`

| Critério Obrigatório | Meta | Resultado (`docs/FDD.md`) | Resultado Consolidado (`docs/TRACKER.md`) | Status |
| --- | :---: | :---: | :---: | :---: |
| Cobertura mínima de itens identificáveis | ≥ 80% | 89,3% (67 / 75) | 94,4% (170 / 180) | **Atendido** |
| Proporção de linhas `Fonte = TRANSCRICAO` (`[hh:mm] Nome`) | ≥ 70% | 68,7% (46 / 67)* | 75,9% (129 / 170) | **Atendido** |
| Quantidade de linhas `Fonte = CODIGO` (caminho real verificado) | ≥ 5 linhas | 21 linhas | 41 linhas | **Atendido** |

*\*Como esperado para um FDD (documento de altura de implementação com seção obrigatória de integração com o código existente), `docs/FDD.md` possui concentração maior de linhas `CODIGO` (21 caminhos reais); no consolidado de `docs/TRACKER.md`, a proporção `TRANSCRICAO` permanece confortavelmente acima da meta (**75,9% ≥ 70%**).*

---

## 2. O que Ficou de Fora

### `docs/FDD.md`

1. **Itens não rastreados por regra de critério (não exigem linha dedicada):**
   - Cabeçalho e links cruzados para `./RFC.md` e `./adrs/ADR-001`..`ADR-006` (Seção 1).
   - Diagramas Mermaid da Seção 4.3 (`stateDiagram-v2` e `sequenceDiagram`) e checklist de critérios de aceite da Seção 11, pois consolidam visualmente ou em formato de verificação itens já rastreados individualmente nas Seções 2 a 10.
   - Arquivo secundário `src/modules/auth/auth.schemas.ts` citado junto a `src/modules/auth/auth.routes.ts` na Seção 12 (consolidado em `FDD-RSK-01`).
   - Novos arquivos propostos na Seção 10.2 (`src/worker.ts` e `src/modules/webhooks/*`), corretamente marcados como `(novo — a criar)` e rastreados via `TRANSCRICAO` (`FDD-DEC-08`, `FDD-DEC-14`, `FDD-DEC-15`), nunca como `CODIGO`.

2. **Itens identificáveis mantidos propositalmente sem linha própria no tracker (8 grupos — premissas técnicas ou convenções de implementação sem fala literal na reunião):**
   - **Premissa 1 (Questão #8 do RFC — Seções 4.1 e 5.2 Endpoint 6):** criação da tabela dedicada `webhook_deliveries`, truncamento do armazenamento de `responseBody` em `4KB` e janela paginada dos 100 registros mais recentes.
   - **Premissa 2 (Questão #5 do RFC — Seções 4.1, 4.2 Fluxo 3, 7.5 e 10.1):** parâmetros default do worker (`BATCH_SIZE = 20`) e mecanismo de *crash recovery* via `lockedAt` com *lease* de `60s`.
   - **Premissa 3 (Questão #6 do RFC — Seções 4.2 Fluxo 4 e 7.2):** desambiguação para 1 tentativa inicial + 5 retries e classificação de códigos HTTP (`2xx` sucesso, `408`/`429`/`5xx` retentáveis, demais `4xx` + `redirect: 'manual'` para DLQ).
   - **Premissa 4 (Questão #4 do RFC — Seções 4.1 e 5.3):** formato multi-assinatura de `X-Signature` durante *grace period* (`sha256=<ativa>,sha256=<anterior>`) e hipótese de cifragem AES-256-GCM em repouso.
   - **Premissa 5 (Questão #2 do RFC — Seções 5.1 e 5.2):** convenção de rotas `/api/v1/admin/webhooks/...` e `/api/v1/webhooks/:id/rotate-secret`, além de `customer_id` no body (`POST`) e na query (`GET`).
   - **Premissa 6 (Questão #7 do RFC — Seções 4.2 Fluxo 2 e 5.3):** inclusão de `subtotal_cents` e `discount_cents` junto a `total_cents` no payload outbound e não emissão de evento em `OrderService.create`.
   - **Premissa 7 (Questão #8 do RFC — Seções 4.1, 5.2 Endpoint 4 e 12):** política `onDelete: Restrict` em `Customer` e encerramento como `FAILED` de eventos `PENDING` ao excluir um webhook via `DELETE`.
   - **Convenções de erro `WEBHOOK_*` (Seção 6):** os 5 códigos derivados para cobrir os fluxos da feature além dos 3 literais citados por Bruno (`WEBHOOK_INVALID_STATUS_FILTER`, `WEBHOOK_CUSTOMER_NOT_FOUND`, `WEBHOOK_DEAD_LETTER_NOT_FOUND`, `WEBHOOK_DELIVERY_TIMEOUT`, `WEBHOOK_DELIVERY_FAILED`).

---

## 3. Itens sem Origem Verificável (Auditoria Anti-Alucinação)

**Nenhuma decisão fechada, requisito de negócio, métrica, biblioteca externa inexistente, timestamp ou caminho de arquivo falso foi fabricado em `docs/FDD.md`.** Todas as 46 referências de transcrição e os 21 caminhos de arquivos reais registrados no tracker foram verificados literalmente; itens fora de escopo (inbound, arquivamento 30d, múltiplos workers, e-mail fallback, dashboard, rate limiting, métricas/tracing, circuit breaker e cache) não foram promovidos a requisitos da v1.

A auditoria registra apenas **3 observações de baixa severidade** (convenções de codificação do FDD e 1 pequena divergência interna entre exemplos JSON) para decisão humana:

| Arquivo / Local | Trecho Encontrado | Diagnóstico | Correção Recomendada (opcional) |
| --- | --- | --- | --- |
| `docs/FDD.md` (Seção 5.2 Endpoint 6, L409–419 vs. Seção 5.3, L474–486) | Exemplo de `payload` em `GET /api/v1/webhooks/:id/deliveries` traz apenas `total_cents`; exemplo outbound na Seção 5.3 traz `subtotal_cents`, `discount_cents` e `total_cents` | Pequena inconsistência interna entre dois exemplos JSON do mesmo evento no próprio FDD. | Incluir `subtotal_cents` e `discount_cents` no exemplo da L409–419 (ou remover ambos da L474–486 caso prefira manter apenas `total_cents` literal de `[09:43] Diego`). |
| `docs/FDD.md` (Seção 4.2 Fluxo 1 e Seção 8.2) | Formato `whsec_<64 hex>` (`crypto.randomBytes(32)`) e nomes exatos de eventos de log (`webhook_outbox_enqueued`, `webhook_delivery_succeeded`, `webhook_delivery_failed`, `webhook_moved_to_dlq`, `worker_started`) | Convenções concretas de implementação adotadas pelo FDD para torná-lo acionável; não foram verbalizadas literalmente na reunião, mas respeitam `ADR-005`/`ADR-006` e o padrão de nomes em `src/server.ts` (`server_started`, `shutdown_initiated`). | Nenhuma ação obrigatória; aceitável na altura de FDD por se tratar de convenção de código sem criar requisito novo. |
| `docs/FDD.md` (Seções 4, 5, 7 e 12) | 7 premissas técnicas herdadas das Questões em Aberto `#2` a `#8` de `docs/RFC.md` (listadas na Seção 2 acima) | Corretamente sinalizadas no texto como `[Premissa técnica — sujeita a confirmação na revisão do RFC (Questão #N)]` e mantidas fora do tracker para evitar atribuição artificial de timestamp. | Confirmar com os revisores antes do início do desenvolvimento; manter a sinalização explícita até a aprovação do RFC. |
