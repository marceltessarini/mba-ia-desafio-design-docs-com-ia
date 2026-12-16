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


## Como navegar a entrega