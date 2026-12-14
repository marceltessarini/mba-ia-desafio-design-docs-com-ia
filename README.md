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
- Executar prompt e analisar ADRs
- Conferir se ADRs estão conforme checklist do enunciado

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

O prompt `prompts/gerar.adrs.md` foi construído com apoio da IA a partir do requisitos e critérios de aceite de `EnunciadoDesafio.md` tendo como contexto o Documento de Contexto Arquitetural, a transcrição e o código-fonte.

## Iterações e ajustes

### Prompt de geração de Documento de Contexto Arquitetural 
- O prompt sofreu alguns ajustes, pois a primeira versão gerou um documento com muitos detalhes de implementação (próximos de um documento FDD), fugindo do objetivo de ser um documento de contexto arquitetural.

### Prompt de geração de ADRs
- A primeira versão do prompt foi gerada com base no material da Full Cycle [`adrs-management`](https://github.com/devfullcycle/claude-mkt-place/tree/main/plugins/adrs-management). Ao avaliar o prompt notei que ele tinha mais seções do que o solicitado no trabalho, tais como **Referências** e **Fatores de Decisão**. Além disso, nas ADRs geradas, eu encontrei algumas informações que não estavam na transcrição, deduzi que tinham sido geradas por extrapolação ou excesso de dedução do modelo. Avaliei o problema com ajuda do próprio modelo e cheguei à conclusão de que o problema estava nas instruções do prompt, tais como metas fixas de linhas **100-200**, **4–6 bullets de drivers** e **3–4 prós/contras por opção**, ou seja, falta de restrições claras. Conclui que esta versão não era a mais adequada para o trabalho.

- Na sequência, um outro prompt foi gerado com ajuda da IA. Solicitei que levasse em conta as instruções do enunciado do desafio e como contexto o Documento de Contexto Arquitetural, a transcrição e o código-fonte. Também foram incluídos critérios anti-alucinação. Essa versão ficou muito melhor e mais alinhada com o solicitado, além de ter gerado ADRs com o tamanho mais adequado, sem informações extras e sem deduções estranhas.


## Como navegar a entrega