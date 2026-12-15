# Desafio de Design Docs com IA

## Sobre o desafio

## Ferramentas de IA utilizadas

- Gemini para uso geral
- Antigravity IDE e Gemini 4 Neon High
- Repo da Full Cycle https://github.com/devfullcycle/claude-mkt-place

## Workflow adotado

1. Criar a prompt que gera o Documento de Contexto Arquitetural (Diagnóstico Técnico Inicial)
- Executar a prompt e analisar o Documento de Contexto Arquitetural
- Conferir se todos os requisitos que estão na transcrição `TRANSCRICAO.md` estão mapeados no documento.

2. Criar o prompt customizado para geração dos ADRs (`prompts/gerar.adrs.md`)
- Executar prompt e analisar ADRs
- Conferir se ADRs estão conforme checklist do enunciado
- Conferir se cada ADR responde a questão principal **Por que decidimos exatamente assim?** e se não há informações que extrapolem o escopo do ADR, tais como detalhes de implementação que deveriam constar em um RFC/FDD.

3. Criar e executar o prompt de Tracker de Rastreabilidade (`prompts/gerar.tracker.rastreabilidade.md`) para os ADRs
- Mapear cada item dos 6 ADRs em `docs/TRACKER.md` contra `TRANSCRICAO.md` e o código-fonte, salvando o relatório de auditoria em `.generated/relatorio.tracker.20261214-204914.md`.
- **Objetivo de rastreabilidade dos ADRs atingido** (metas do enunciado superadas):
  - **Cobertura geral:** **88,5%** (54 de 61 itens identificáveis; todos os 6 ADRs entre 81,8% e 92,3%, acima da meta de ≥ 80%).
  - **Fontes:** **79,6% `TRANSCRICAO`** (43 linhas válidas no formato `[hh:mm] Nome`, meta ≥ 70%) e **11 linhas `CODIGO`** (11 arquivos reais verificados, meta ≥ 5).
  - **Auditoria anti-alucinação:** **0 itens sem origem verificável**; os 7 itens deixados sem linha própria são apenas ponteiros de questões em aberto para o RFC/FDD ou referências cruzadas já rastreadas em outro ADR.

4. Criar e executar o prompt que gera RFC (Request for Comments) (`prompts/gerar.rfc.md`)
  - Conferir prompt e analisar RFC gerada
  - Conferir se RFC está conforme checklist do enunciado
  - Conferir se cada RFC responde a questão principal **Como vamos implementar essa decisão?** e se não há informações que extrapolem o escopo do RFC, tais como detalhes de implementação que deveriam constar em um FDD.

5. Executar o prompt de Tracker de Rastreabilidade (`prompts/gerar.tracker.rastreabilidade.md`) para RFC
- Atualizar incrementalmente `docs/TRACKER.md` com os itens de `docs/RFC.md` contra `TRANSCRICAO.md` e o código-fonte (preservando intactas as 47 linhas dos ADRs), salvando o relatório de auditoria em `.generated/relatorio.tracker.20261215-151555.md`.
- **Objetivo de rastreabilidade do RFC atingido** (metas do enunciado superadas):
  - **Cobertura:** **96,6%** no RFC (56 de 58 itens identificáveis; consolidado em `docs/TRACKER.md`: **98,1%**, 103 de 105 itens, acima da meta de ≥ 80%).
  - **Fontes:** **80,4% `TRANSCRICAO`** (45 linhas válidas `[hh:mm] Nome` no RFC; consolidado: **80,6%**, 83 linhas, meta ≥ 70%) e **11 linhas `CODIGO`** no RFC (consolidado: **20 linhas** de arquivos reais verificados, meta ≥ 5).
  - **Auditoria anti-alucinação:** **0 decisões, requisitos ou caminhos fabricados**; os 2 itens deixados fora da tabela são inferências técnicas pontuais nos diagramas da Seção 5 (*existência do `customer`* no Fluxo 1 e `HTTP 2xx` no Fluxo 2), reportadas junto a recomendações editoriais na coluna *Direcionamento de Mitigação* de Riscos para decisão humana.

## Prompts customizados


### Prompt de geração de Documento de Contexto Arquitetural (Diagnóstico Técnico Inicial)

O Documento de Contexto Arquitetural `prompts/contexto/documento.contexto.arquitetural.md` consolida o cruzamento entre a arquitetura atual do sistema legado e os requisitos, decisões e restrições discutidos na transcrição da reunião técnica para a implementação do Sistema de Webhooks de Notificação de Pedidos. Ele está estruturado em três dimensões complementares:

- Mapa da Arquitetura Atual
Identifica a topologia modular, o modelo de dados,mudança de status de pedidos e os padrões transversais existentes, destacando também divergências e riscos pré-existentes.

- Síntese de Escopo da Reunião
Problemas de negócios, métricas, decisões fechadas, questões em aberto e itens explicitamente descartados ou adiados.

- Matriz de Endereçamento (Código × Transcrição)
conecta cada demanda da feature aos arquivos reais do repositório, classificando o impacto arquitetural (Estender, Reutilizar ou Criar) e apontando os riscos técnicos imediatos de cada integração.

O prompt que gera o documento está em `prompts/gerar.documento.contexto.arquitetural.md`

### Prompt de geração de ADRs (Architecture Decision Records)

O prompt `prompts/gerar.adrs.md` foi construído com apoio da IA a partir do requisitos e critérios de aceite de `EnunciadoDesafio.md` tendo como contexto o Documento de Contexto Arquitetural, a transcrição e o código-fonte.

### Prompt de geração do Tracker de Rastreabilidade

O prompt `prompts/gerar.tracker.rastreabilidade.md` audita incrementalmente os documentos do pacote contra `TRANSCRICAO.md` e o código base, atualiza a tabela em `docs/TRACKER.md` no formato exigido pelo enunciado e salva em `.generated/` um relatório em Markdown com cobertura por arquivo, itens excluídos e auditoria anti-alucinação (itens sem origem verificável).

### Prompt de geração do RFC (Request for Comments)

O prompt `prompts/gerar.rfc.md` foi elaborado com apoio da IA seguindo a mesma estrutura de `prompts/gerar.documento.contexto.arquitetural.md`, usando como entradas `TRANSCRICAO.md`, o Documento de Contexto Arquitetural, o código-fonte (somente leitura) e os 6 ADRs oficiais em `docs/adrs/`.

Ele foi desenhado diretamente sobre o **Requisito 2** de `EnunciadoDesafio.md`: operar na altura de **Arquitetura** respondendo **"Como pretendemos resolver, e o que ainda está em aberto?"**, de forma concisa (**2 a 4 páginas**) e sem duplicar o detalhamento de implementação do FDD, cobrindo obrigatoriamente Metadados (com os participantes da reunião como revisores), Resumo Executivo, Contexto e Problema, Proposta Técnica, Fluxos e Diagramas (diagrama de sequência em Mermaid), Alternativas Consideradas (pelo menos 2 descartadas com trade-offs), Questões em Aberto (pelo menos 2 pontos não decididos ou adiados), Impacto e Riscos e Decisões Relacionadas (com links para os ADRs).

Como **Persona e Escopo**, foi escolhida uma **Staff Software Engineer / Tech Lead especialista em Arquitetura de Backend e Sistemas Distribuídos**, por representar o papel real de quem submete uma proposta técnica à revisão por pares (alinhado à condução da Larissa na reunião) — mantendo visão arquitetural de ponta a ponta, clareza de trade-offs e transparência sobre riscos e pendências abertas sem descer ao nível de código do FDD.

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