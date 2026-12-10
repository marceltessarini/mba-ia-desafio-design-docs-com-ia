# Desafio de Design Docs com IA

## Sobre o desafio

## Ferramentas de IA utilizadas

- Gemini para uso geral
- Antigravity IDE e Gemini 4 Neon High
- Repo da Full Cycle https://github.com/devfullcycle/claude-mkt-place

## Workflow adotado

1. Criar a prompt que gera o Documento de Contexto Arquitetural (Diagnóstico Técnico Inicial)
- Executar a prompt e analisar o Documento de Contexto Arquitetural
- Conferir se todos os requisitos que estão na transcrição `TRASCRICAO.md` estão mapeados no documento.
2. Criar o prompt customizado para geração dos ADRs (`prompts/gerar.adrs.md`)
- Analisar, com apoio da IA, os prompts do plugin [`adrs-management`](https://github.com/devfullcycle/claude-mkt-place/tree/main/plugins/adrs-management) fornecidos nas aulas da Full Cycle para avaliar o que fazia sentido reaproveitar versus adaptar.
- Construir um prompt único orientado a design prospectivo (partindo de `prompts/contexto/documento.contexto.arquitetural.md`, `TRANSCRICAO.md` e do código base como referência somente leitura) para gerar os 6 ADRs principais em `docs/adrs/`.

## Prompts customizados


### Prompt de geração de Documento de Contexto Arquitetural (Diagnóstico Técnico Inicial)

O Documento de Contexto Arquitetural `prompts/contexto/documento.contexto.arquitetural.md` consolida o cruzamento entre a arquitetura atual do sistema legado e os requisitos, decisões e restrições discutidos na transcrição da reunião técnica para a implementação do Sistema de Webhooks de Notificação de Pedidos. Ele está estrutura do três dimensões complementares:

- Mapa da Arquitetura Atual
Identifica a topologia modular, o modelo de dados,mudança de status de pedidos e os padrões transversais existentes, destacando também divergências e riscos pré-existentes.

- Síntese de Escopo da Reunião
Problemas de negócios, métricas, decisões fechadas, questões em aberto e itens explicitamente descartados ou adiados.

- Matriz de Endereçamento (Código × Transcrição)
conecta cada demanda da feature aos arquivos reais do repositório, classificando o impacto arquitetural (Estender, Reutilizar ou Criar) e apontando os riscos técnicos imediatos de cada integração.

O prompt que gera o documento está em `prompts/gerar.documento.contexto.arquitetural.md`

### Prompt de geração de ADRs (Architecture Decision Records)

O prompt `prompts/gerar.adrs.md` foi construído com apoio da IA a partir da análise crítica do plugin [`adrs-management`](https://github.com/devfullcycle/claude-mkt-place/tree/main/plugins/adrs-management) fornecido pelos professores da Full Cycle (especialmente os agentes `adr-generator.md`, `adr-analyzer.md` e `adr-linker.md`). Como o material original de aula é voltado para engenharia reversa de sistemas legados extensos via análise de código e histórico de Git, foi feita uma adaptação dirigida para o cenário do desafio (decisões arquiteturais prospectivas vindas da reunião técnica):

- **Reaproveitado do material da Full Cycle:** template MADR estrito de 7 seções, regras de concisão e foco na decisão (sem invadir o nível de implementação do FDD), filtro de granularidade baseado na *Regra dos 3 E's* (*Estrutural, Evidente, Estável*) e *Red Flags* contra ADRs de configuração isolada, padronização de idioma (`pt-BR` preservando termos técnicos e caminhos de arquivo) e links bidirecionais relativos entre ADRs (`Depende de` / `Relacionado a`).
- **Adaptado/removido para o desafio:** substituição do fluxo em 4 fases (`/adr-map` → `/adr-identify` → `/adr-generate` → `/adr-link`) por um prompt único que consome `documento.contexto.arquitetural.md` e `TRANSCRICAO.md`; saída direta em `docs/adrs/ADR-NNN-titulo-em-kebab-case.md` (já numerados, sem subpastas de módulo ou `needs-input/`); remoção de dependência de `git log` e marcadores `[NEEDS INPUT]`; e flexibilização da proibição de citar módulos/classes para atender ao critério do desafio de referenciar arquivos e padrões reais do repositório.

O prompt está salvo em `prompts/gerar.adrs.md` e direciona a geração dos 6 ADRs principais definidos para a feature.

## Iterações e ajustes

### Prompt de geração de Documento de Contexto Arquitetural 
- O prompt sofreu alguns ajustes, pois a primeira versão gerou um documento com muitos detalhes de implementação (próximos de um documento FDD), fugindo do objetivo de ser um documento de contexto arquitetural.

### Prompt de geração de ADRs
- Antes da geração dos ADRs, foi feita uma revisão assistida por IA dos prompts do plugin `adrs-management` (Full Cycle) contra os critérios de aceite do `EnunciadoDesafio.md`.
- Identificou-se que aplicar o plugin sem adaptação geraria conflitos diretos com o desafio: estrutura de pastas incompatível (`generated/{MODULE}/`, `needs-input/`, `ADR-XXX`), dependência de `git log` inaplicável a uma feature ainda não implementada, excesso de marcadores `[NEEDS INPUT]` para decisões já fechadas na transcrição e proibição absoluta de nomes de classes/módulos (que violaria o critério de referenciar código real nos ADRs). A partir desse diagnóstico, consolidou-se o prompt customizado `prompts/gerar.adrs.md`.

## Como navegar a entrega