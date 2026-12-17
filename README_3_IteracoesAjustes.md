## Iterações e ajustes

### Prompt de geração de Documento de Contexto Arquitetural 
- O prompt sofreu alguns ajustes, pois a primeira versão gerou um documento com muitos detalhes de implementação (próximos de um documento FDD), fugindo do objetivo de ser um documento de contexto arquitetural.

### Prompt de geração de ADRs
- A primeira versão do prompt foi gerada com base no material da Full Cycle [`adrs-management`](https://github.com/devfullcycle/claude-mkt-place/tree/main/plugins/adrs-management). Ao avaliar o prompt notei que ele tinha mais seções do que o solicitado no trabalho, tais como **Referências** e **Fatores de Decisão**. Além disso, nas ADRs geradas, eu encontrei algumas informações que não estavam na transcrição, deduzi que tinham sido geradas por extrapolação ou excesso de dedução do modelo. Avaliei o problema com ajuda do próprio modelo e cheguei à conclusão de que o problema estava nas instruções do prompt, tais como metas fixas de linhas **100-200**, **4–6 bullets de drivers** e **3–4 prós/contras por opção**, ou seja, falta de restrições claras. Conclui que esta versão não era a mais adequada para o trabalho.

- Já na segunda versão, um outro prompt foi gerado com ajuda da IA. Solicitei que levasse em conta as instruções do enunciado do desafio e como contexto o Documento de Contexto Arquitetural, a transcrição e o código-fonte. Também foram incluídos critérios anti-alucinação. Essa versão ficou muito melhor e mais alinhada ao que foi solicitado, além de ter gerado ADRs com o tamanho mais adequado, sem informações extras e sem deduções estranhas.
- Durante a revisão dos ADRs, também removi a seção `## Referências` do `prompts/gerar.adrs.md` para concentrar a rastreabilidade formal exclusivamente em `docs/TRACKER.md`.

- Na última revisão dos ADRs (terceira versão do prompt), notei que o texto ainda trazia detalhes de implementação típicos de FDD (assinaturas de função, endpoints literais, arquivos futuros e validações secundárias) e pendências abertas que pertencem ao RFC. Com apoio do Gemini 4 Neon High, identifiquei os trechos frouxos do prompt e uma nova versão dele foi gerada com restrições claras por categoria e exemplos do projeto, mantendo os 6 ADRs enxutos e focados estritamente em **"Por que decidimos exatamente assim?"**.

### Prompt de geração do Tracker de Rastreabilidade
- A primeira execução foi feita com o prompt curto abaixo, voltado apenas aos ADRs:

```markdown
Ler os ADRs em docs/adrs

Para cada ADR, realizar o tracker de rastreabilidade descrito em "5. Tracker de Rastreabilidade" do enunciado `EnunciadoDesafio.md`

Após criar/editar a tabela de rastreabilidade, gerar um relatório informando:

1. Cobertura mínima de cada arquivo.
2. O que ficou de fora.
```

- Depois, esse prompt foi melhorado com ajuda da IA tendo como base `EnunciadoDesafio.md` e consolidado em `prompts/gerar.tracker.rastreabilidade.md` para funcionar de forma incremental (preservando linhas ao adicionar RFC, FDD e PRD), exigir validação literal de timestamps/caminhos reais, incluir seção de auditoria anti-alucinação e salvar o relatório automaticamente em `.generated/`.

### Prompt de geração do RFC (Request for Comments)

- A primeira versão do prompt gerou de início um bom RFC, necessitando apenas de alguns refinamentos no prompt e correções pontuais no `docs/RFC.md` com auxílio da IA:

**Refinamentos no prompt (`prompts/gerar.rfc.md`):** remoção de `(TL;DR)` no título do Resumo Executivo, explicitação da sigla **Order Management System (OMS)** e criação da seção dedicada `Fluxos e Diagramas`.

**Correções de fidelidade à transcrição em `docs/RFC.md`:**
  - Remoção da sigla `RBAC` (não dita na reunião) e correção da imprecisão que misturava restrição por role com isolamento por cliente no recorte de fora de escopo do CRUD de webhooks.
  - Remoção de extrapolações operacionais não mencionadas na reunião (*"monitoramento"* e *"reinício automático"*) e de detalhe de variável de ambiente (`DATABASE_URL`) em *Impactos no sistema existente*, mantendo apenas o processo separado sobre a mesma stack e o mesmo banco com instância própria de `PrismaClient`.

### RFC.md

- Na revisão visual da seção **5. Fluxos e Diagramas**, identifiquei que o diagrama de sequência único omitia o cadastro do webhook/entrega da secret e deixava implícita a filtragem por status na inserção da outbox. A seção foi dividida em dois diagramas de sequência complementares: **Fluxo 1** (cadastro via API com URL `https`, lista de status, geração/retorno da secret única e rotação com *grace period* de 24h) e **Fluxo 2** (mudança de status explicitando a consulta aos webhooks assinantes antes da inserção condicional na outbox, polling de 2s, disparo assinado, retry/DLQ e replay `ADMIN`).

### Prompt de geração de FDD e o arquivo FDD
- A primeira versão do prompt gerou um FDD bem estruturado, mas exigiu uma rodada de limpeza contra extrapolações vindas do template genérico do curso, tanto em `prompts/gerar.fdd.md` quanto na regeração de `docs/FDD.md`:

**Refinamentos no prompt (`prompts/gerar.fdd.md`):**
  - Remoção de menções a diretórios temporários (`v1/`, `v2/`, `v3/`) e da referência inexistente a `HLD` (recontextualizada para `docs/RFC.md`, os 6 ADRs e o OMS existente).
  - Padronização dos estados da outbox de português (`pendente, processando, falhou, entregue`) para o enum `UPPER_SNAKE_CASE` em inglês do projeto (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED`), ajuste replicado também em `docs/RFC.md` e `docs/TRACKER.md`.
  - Sinalização explícita da tabela `webhook_deliveries` como premissa técnica vinculada à Questão #8 do RFC (pois apenas `webhook_outbox` e `webhook_dead_letter` foram nomeadas na reunião).
  - Corte de itens herdados do template do curso sem origem na reunião (*circuit breaker*, cache dedicado, plano de contingência/runbooks e políticas prescritivas de amostragem, cardinalidade, alertas e painéis).

**Correção de fidelidade em `docs/FDD.md` (Seção 8 — Observabilidade):**
  - Na 1ª geração, a inclusão de instruções sobre **métricas, spans de tracing e alertas** induziu o modelo a gerar conteúdo não discutido em `TRANSCRICAO.md` e inexistente no código-fonte, incluindo menções a **Prometheus**, **OpenTelemetry**, *gauges* e contadores.
  - Constatado que a reunião citou **somente logs** (`Pino`, log de auditoria no replay `ADMIN` e proteção contra vazamento de secret), a Seção 8 de `prompts/gerar.fdd.md` foi restringida exclusivamente a logs (`Pino`, `X-Request-Id`, diferenciação de `base.service` entre API/worker e extensão de `redactPaths`), e `docs/FDD.md` foi regerado sem essas extrapolações.

### Prompt de geração de PRD e o arquivo PRD
- Antes da geração de `docs/PRD.md`, o prompt `prompts/gerar.prd.md` passou por três ajustes críticos para manter a altura correta de Produto / Negócio e evitar respostas pré-prontas dentro do próprio prompt:
  - **Remoção de código-fonte e detalhes de implementação:** retirado o item de leitura do código-fonte (`package.json`, `prisma/schema.prisma`, `src/`), a referência obsoleta a `docs/adrs/README.md`, nomes de classes/módulos e headers HTTP literais — mantendo em inglês apenas termos técnicos consolidados e os nomes de status de pedido do domínio (`SHIPPED`, `DELIVERED` etc.).
  - **Eliminação de pré-respostas no prompt:** na primeira versão, a IA preencheu respostas dentro do próprio prompt (nomes de clientes, metas, lista de requisitos funcionais, itens fora de escopo e riscos), transformando-o em um "mini-PRD". O prompt foi reescrito integralmente para manter **apenas diretrizes, perguntas orientadoras e critérios mínimos**, deixando que todas as respostas fossem extraídas das 4 fontes apenas na execução de `docs/PRD.md`.
  - **Padronização de vocabulário:** substituição do termo `v1` por *"nesta entrega"* / *"desta entrega"*, mais fiel à linguagem da transcrição.
- Com esses refinamentos prévios no prompt, `docs/PRD.md` foi gerado na 1ª execução já aprovado em todos os critérios do checklist do enunciado e sem vazamento de detalhes do FDD/código.


## Como navegar a entrega