# Desafio de Design Docs com IA

## Sobre o desafio

## Ferramentas de IA utilizadas

- Gemini para uso geral
- Antigravity IDE e Gemini 4 Neon High

## Workflow adotado

1. Criar a prompt que gera o Documento de Contexto Arquitetural (Diagnóstico Técnico Inicial)
- Executar a prompt e analisar o Documento de Contexto Arquitetural
- Conferir se todos os requisitos que estão na transcrição `TRASCRICAO.md` estão mapeados no documento.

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

## Iterações e ajustes

### Prompt de geração de Documento de Contexto Arquitetural 
- O prompt sofreu alguns ajustes, pois a primeira versão gerou um documento com muitos detalhes de implementação (próximos de um documento FDD), fugindo do objetivo de ser um documento de contexto arquitetural.

## Como navegar a entrega