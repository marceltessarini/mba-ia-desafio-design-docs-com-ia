# ADR-005: Autenticação HMAC-SHA256 e Secret por Endpoint

**Status:** Aceito
**Data:** 2026-12-14
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-006: Reuso dos Padrões Existentes do Projeto](./ADR-006-reuso-de-padroes-do-projeto.md)

## Contexto

O sistema de webhooks envia dados de pedidos para endpoints fora da infraestrutura da plataforma. Os clientes precisam comprovar que cada requisição recebida realmente partiu da plataforma e que o payload não foi adulterado no trajeto.

Além disso, já houve histórico de cliente vazando credencial em logs de aplicação, tornando indispensável isolar secrets por endpoint e permitir troca de chave sem interromper integrações ativas.

## Decisão

Adotar **assinatura `HMAC-SHA256`** sobre o corpo da requisição (enviada no header `X-Signature`), utilizando uma **secret única por endpoint de webhook**, gerada pela plataforma na criação do cadastro.

Para suportar troca segura de credenciais, a API permitirá **rotação de secret com *grace period* de 24 horas**, período em que a secret antiga permanece válida em paralelo à nova para que o cliente migre seus sistemas antes da invalidação da chave anterior.

## Alternativas Consideradas

- **Secret global única da plataforma (descartada):** se uma única chave compartilhada vazar (como já ocorreu em log de aplicação de cliente), todos os clientes e endpoints ficam comprometidos simultaneamente.

## Consequências

### Positivas

- Permite validação de autenticidade e integridade do payload com algoritmo padrão de mercado amplamente suportado nas bibliotecas dos clientes.
- Contém o impacto de eventuais vazamentos ao endpoint específico e viabiliza rotação de secret sem indisponibilidade durante o *grace period* de 24 horas.

### Negativas e Trade-offs

- Exige persistência e controle de validade simultânea de duas secrets por endpoint durante a janela de 24 horas de rotação.
- Requer atenção redobrada à proteção contra exposição de secrets em logs internos e em repouso, dado que a plataforma precisa da chave para assinar os envios.
