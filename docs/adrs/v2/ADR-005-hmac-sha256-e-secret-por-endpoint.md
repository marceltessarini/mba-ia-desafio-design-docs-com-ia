# ADR-005: Autenticação HMAC-SHA256 e Secret por Endpoint

**Status:** Aceito
**Data:** 2026-12-10
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-006: Reuso dos Padrões Existentes do Projeto](./ADR-006-reuso-de-padroes-do-projeto.md)

## Contexto

O sistema de webhooks passa a enviar dados de pedidos para endpoints externos fora da infraestrutura da plataforma. Os clientes precisam validar que cada requisição recebida realmente partiu da nossa plataforma e que o payload não foi adulterado em trânsito.

Além disso, já ocorreu anteriormente vazamento de credencial em logs de aplicação de um cliente, evidenciando a necessidade de isolar credenciais por endpoint e suportar troca de secret sem interromper a operação dos clientes.

## Decisão

Adotar **assinatura `HMAC-SHA256`** calculada sobre o corpo do request e enviada no header **`X-Signature`**, utilizando uma **secret única por endpoint de webhook** — gerada pela plataforma e devolvida ao cliente no momento da criação do cadastro.

A API disponibilizará um endpoint para **rotação de secret com *grace period* de 24 horas**, período durante o qual a secret antiga permanece válida em paralelo à nova para que o cliente migre seus sistemas antes da invalidação definitiva da chave anterior. Complementam essa fronteira de segurança a obrigatoriedade de URL `https` (validada em schema Zod), o envio de `X-Timestamp` (permitindo detecção de *replay attack* pelo cliente) e a reserva de pelo menos dois dias úteis para revisão dedicada de Segurança sobre a geração de secret e o HMAC antes do deploy.

## Alternativas Consideradas

- **Secret global única da plataforma (descartada):** se uma única secret compartilhada vazasse (como já aconteceu em log de aplicação de cliente), comprometeria todos os clientes e endpoints simultaneamente.

## Consequências

### Positivas

- Permite que cada cliente verifique autenticidade e integridade do payload com algoritmo padrão de mercado (`HMAC-SHA256`), suportado amplamente pelas bibliotecas dos clientes.
- Isola o impacto de eventuais vazamentos ao endpoint afetado, sem comprometer outros clientes ou outros webhooks do mesmo cliente.
- O *grace period* de 24 horas permite rotação segura de secret sem quebra abrupta da integração durante a troca de chave pelo cliente.

### Negativas e Trade-offs

- Exige persistência e controle de vigência simultânea da secret anterior e da nova durante a janela de 24 horas de rotação.
- **Lacuna identificada no código atual:** `redactPaths` em `src/shared/logger/index.ts` mascara headers de autorização, cookies, senhas e tokens, mas ainda não mascara campos de secret de webhook nem o header `X-Signature`, exigindo extensão para evitar vazamento interno em logs.
- Permanecem em aberto para detalhamento no RFC/FDD (e validação na revisão de Segurança) o formato exato de `X-Signature` durante o *grace period* de 24h, se `X-Timestamp` compõe a entrada do HMAC e a estratégia de proteção da secret em repouso no MySQL.

## Referências

- **Código:** `src/shared/logger/index.ts` (`redactPaths`, `logger`), `src/middlewares/validate.middleware.ts` (`validate`).
- **Transcrição:** `[09:19] Sofia`, `[09:20] Sofia`, `[09:20] Bruno`, `[09:21] Sofia`, `[09:21] Bruno`, `[09:22] Diego`, `[09:22] Sofia`, `[09:23] Sofia`, `[09:31] Marcos`, `[09:44] Diego`, `[09:46] Sofia`.

