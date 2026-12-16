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

6. Criar o prompt que gera o FDD (Feature Design Document) (`prompts/gerar.fdd.md`)
- Executar o prompt e analisar FDD
- Conferir se o FDD está conforme checklist do enunciado
- Conferir se cada FDD responde a questão principal **Como vamos implementar essa decisão?** e se não há informações que extrapolem o escopo do FDD, tais como detalhes de implementação que deveriam constar em um RFC/FDD.

7. Executar o prompt de Tracker de Rastreabilidade (`prompts/gerar.tracker.rastreabilidade.md`) para FDD
- Atualizar incrementalmente `docs/TRACKER.md` com os itens de `docs/FDD.md` contra `TRANSCRICAO.md` e o código-fonte (preservando intactas as 103 linhas de ADRs e RFC), salvando o relatório de auditoria em `.generated/relatorio.tracker.20261216-155047.md`.
- **Objetivo de rastreabilidade do FDD atingido** (metas do enunciado superadas):
  - **Cobertura:** **89,3%** no FDD (67 de 75 itens identificáveis; consolidado em `docs/TRACKER.md`: **94,4%**, 170 de 180 itens, acima da meta de ≥ 80%).
  - **Fontes:** **68,7% `TRANSCRICAO`** no FDD (46 linhas `[hh:mm] Nome`; consolidado: **75,9%**, 129 de 170 linhas, meta ≥ 70%) e **21 linhas `CODIGO`** no FDD (consolidado: **41 linhas** de arquivos reais verificados, meta ≥ 5).
  - **Auditoria anti-alucinação:** **0 decisões, requisitos, métricas ou caminhos fabricados**; os 8 itens deixados fora da tabela correspondem às 7 premissas técnicas herdadas das Questões em Aberto `#2` a `#8` do RFC e aos 5 códigos `WEBHOOK_*` derivados por convenção, mantidos fora para não fabricar timestamps.
