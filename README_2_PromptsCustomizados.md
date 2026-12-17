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

### Prompt de geração de FDD (Feature Design Document)

O prompt `prompts/gerar.fdd.md` foi construído com apoio da IA a partir do requisitos e critérios de aceite de `EnunciadoDesafio.md` tendo como contexto:
- Documento de Contexto Arquitetural
- A transcrição
- Código-fonte
- As ARDs
- O RFC

A definição detalhada do que cada seção de `docs/FDD.md` deve conter foi extraída do [prompt de geração de FDD fornecido pelo professor](https://devfullcycle.notion.site/Prompt-para-gera-o-de-um-FDD-29f1423c03888050adf3f00cf08646f2) e combinada ao **Requisito 3 (FDD da feature)** de `EnunciadoDesafio.md` — estruturada no formato de prompt especialista para operar na altura de **Implementação** (*"Como construir, em detalhe?"*), cobrindo as 12 seções obrigatórias (incluindo **Integração com o Sistema Existente** com caminhos reais do repositório, contratos HTTP com payloads de exemplo e status codes, e matriz de erros no padrão `WEBHOOK_*`).

Como **Persona e Escopo**, foi definido um **Engenheiro de Software Principal (*Principal Backend Engineer*) especialista em Node.js, TypeScript, Express, Prisma/MySQL e Sistemas Distribuídos**, com regras explícitas de fidelidade às fontes: distinguir arquivos `(existente)` de `(novo — a criar)` e sinalizar qualquer convenção adotada para pontos abertos do RFC como premissa técnica sujeita a confirmação.

### Prompt de geração de PRD (Product Requirements Document)

O prompt `prompts/gerar.prd.md` foi construído com apoio da IA a partir dos requisitos e critérios de aceite do **Requisito 1 (PRD da feature)** de `EnunciadoDesafio.md`, tendo como contexto exclusivamente:
- A transcrição (`TRANSCRICAO.md`)
- Os ADRs (`docs/adrs/ADR-*.md`)
- O RFC (`docs/RFC.md`)
- O FDD (`docs/FDD.md`)

A definição detalhada do que cada seção de `docs/PRD.md` deve conter foi retirada do [prompt de entrevista para gerar PRD fornecido em aula](https://devfullcycle.notion.site/Prompt-de-Entrevista-para-Gerar-PRD-para-desenvolvimento-de-Feature-2971423c038880f9bd94f3b46de9dd56) e combinada ao **Requisito 1 (PRD da feature)** de `EnunciadoDesafio.md` — estruturada no formato de prompt especialista para operar na altura de **Produto / Negócio** (*"Por que e o quê?"*), cobrindo as 12 seções obrigatórias (incluindo mínimo de 8 requisitos funcionais, objetivo com métrica e meta quantitativa, **Fora de Escopo** com itens descartados/adiados na reunião e **Riscos** com probabilidade, impacto e mitigação), sem duplicar o detalhamento técnico de implementação do FDD.

Como **Persona e Escopo**, foi definido um **Product Manager Sênior especialista em Produtos B2B e Plataformas de API**, com regras anti-alucinação explícitas para impedir a invenção de dados ausentes na transcrição (como custos financeiros, disponibilidade `99,9%`, `p95`, métricas/tracing, compliance, acessibilidade ou tentativas anteriores fictícias).

