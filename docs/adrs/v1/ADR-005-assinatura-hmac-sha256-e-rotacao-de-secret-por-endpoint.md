# ADR-005: Assinatura HMAC-SHA256 e Rotação de Secret por Endpoint

**Status:** Aceito
**Data:** 2026-12-10
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling no MySQL](./ADR-002-worker-separado-em-polling.md)
- [ADR-006: Reuso dos Padrões Arquiteturais e Estrutura Modular do Repositório](./ADR-006-reuso-de-padroes-e-estrutura-modular-do-repositorio.md)

## Contexto e Declaração do Problema

O sistema de webhooks passa a enviar dados de pedidos (identificadores, status e valores monetários) para URLs públicas operadas fora da infraestrutura da plataforma. Como endpoints receptores ficam expostos na internet, qualquer terceiro poderia enviar requisições forjadas simulando mudanças de status caso não exista autenticação criptográfica da origem e verificação de integridade do corpo transmitido.

Além disso, já houve histórico real de vazamento de credencial em logs de aplicação de um cliente. Se a plataforma utilizasse uma única chave compartilhada para todos os clientes ou não permitisse troca segura de credenciais sem tempo de inatividade, o comprometimento de um único integrador exigiria intervenção emergencial de alto impacto em toda a base B2B.

Também é necessário garantir que o canal de transporte utilize criptografia obrigatória (`https`) e que a geração e o manuseio das credenciais passem por validação formal de Segurança antes de chegar à produção.

## Fatores de Decisão

- Permitir que o cliente valide criptograficamente que cada requisição veio da plataforma e que o payload não foi adulterado em trânsito.
- Conter o raio de impacto (*blast radius*) em caso de vazamento de credencial de um cliente ou endpoint específico.
- Viabilizar rotação periódica ou emergencial de secrets sem causar janela de indisponibilidade nos sistemas dos clientes.
- Adotar um algoritmo padrão de mercado suportado nativamente pela maioria das linguagens e bibliotecas dos clientes B2B.
- Garantir revisão formal de segurança antes do deploy em produção.

## Opções Consideradas

1. **Assinatura `HMAC-SHA256` por payload (`X-Signature`), secret única por endpoint e rotação com *grace period* de 24 horas** — Cada webhook cadastrado recebe uma secret própria gerada pela plataforma, assinando os envios com HMAC-SHA256 e permitindo convivência de 24h entre secret antiga e nova durante a rotação.
2. **Secret global única da plataforma compartilhada entre todos os clientes** — Utilizar uma única chave da plataforma para assinar os webhooks enviados a todos os clientes.
3. **Confiar apenas em transporte TLS (`https`) sem assinatura criptográfica de payload** *(alternativa plausível de arquitetura para comparação)* — Exigir HTTPS na URL de destino sem assinar o corpo da requisição.

## Decisão

Adotamos **autenticação de payload via `HMAC-SHA256`** enviada no header **`X-Signature`**, utilizando uma **secret única por endpoint de webhook**, gerada pela plataforma e devolvida no cadastro do webhook. Em conjunto com o header `X-Timestamp` (para permitir detecção de *replay attack* pelo receptor) e com a validação obrigatória de URL `https` (TLS obrigatório via schema Zod), o cliente consegue verificar autenticidade, integridade e atualidade de cada notificação.

Para responder a vazamentos ou políticas internas de troca de chaves sem quebrar integrações ativas, a API oferecerá um endpoint de **rotação de secret com *grace period* de 24 horas**, período no qual a secret anterior permanece válida em paralelo à nova até expirar automaticamente. A implementação da geração de secrets e da assinatura HMAC passará obrigatoriamente por revisão dedicada de Segurança (mínimo de dois dias úteis reservados antes do deploy).

## Prós e Contras das Opções

### Opção 1: `HMAC-SHA256` + secret única por endpoint + rotação com *grace period* de 24h (Escolhida)

**Prós:**

- Padrão amplamente adotado no mercado, com suporte nativo em praticamente todas as stacks de clientes B2B.
- Isola completamente o risco de vazamento: comprometer a secret de um endpoint não afeta outros endpoints nem outros clientes.
- O *grace period* de 24 horas permite migração controlada sem downtime quando o cliente rotaciona sua credencial.
- Garante autenticidade e integridade do payload independentemente de proxies ou terminações TLS intermediárias no cliente.

**Contras:**

- Exige gestão de ciclo de vida de até duas secrets ativas simultaneamente por endpoint durante a janela de transição de 24 horas.
- Como o worker precisa da secret para calcular o HMAC no disparo, a plataforma precisa armazená-la de forma recuperável (não apenas hash unidirecional), aumentando a sensibilidade do dado no banco.
- Acrescenta esforço de especificação e validação conjunta com Segurança antes do lançamento.

### Opção 2: Secret global única da plataforma (Descartada)

**Prós:**

- Simplifica o modelo de dados, dispensando geração, persistência e rotação de secrets por endpoint.
- Reduz complexidade no worker, que utilizaria sempre uma única chave de ambiente para assinar envios.
- Elimina necessidade de endpoint de rotação individual na API.

**Contras:**

- Um único vazamento em log ou código de um cliente compromete instantaneamente a autenticidade de todos os clientes da plataforma.
- Impossibilita rotacionar a chave comprometida sem obrigar todos os clientes B2B a atualizar suas integrações ao mesmo tempo.
- Inaceitável sob os critérios de segurança definidos para exposição de dados de pedidos.

### Opção 3: Apenas TLS (`https`) sem assinatura de payload (Alternativa Plausível Não Adotada)

**Prós:**

- Elimina gestão de secrets, cálculo de HMAC e fluxo de rotação.
- Reduz atrito inicial na integração dos clientes.
- Protege a confidencialidade dos dados em trânsito contra interceptação passiva.

**Contras:**

- TLS protege o canal de transporte, mas não autentica o remetente perante o servidor do cliente: qualquer agente na internet pode enviar requisições HTTPS falsas para a URL do webhook.
- Não protege contra adulteração de payload após terminação TLS em gateways ou balanceadores intermediários.
- Não atende ao requisito explícito de Segurança de comprovar origem e integridade do payload.

## Consequências

### Positivas

- Elevado nível de segurança na fronteira externa da plataforma, com isolamento por endpoint e resposta segura a vazamentos sem interrupção operacional para o cliente.
- Compatibilidade direta com práticas consolidadas de validação de webhooks e proteção contra *replay* via `X-Timestamp`.
- Revisão dedicada de Segurança incorporada formalmente no cronograma de três sprints, reduzindo risco de vulnerabilidades na geração de chaves ou na verificação criptográfica.

### Negativas / Trade-offs

- O logger estruturado atual (`src/shared/logger/index.ts`) ainda não inclui campos de secret de webhook nem o header `X-Signature` em `redactPaths`, sendo obrigatório estender a lista de mascaramento para evitar exposição acidental em logs internos.
- Permanecem fora do escopo fechado desta decisão — devendo ser consolidados no RFC e especificados no FDD junto à revisão de Segurança — o formato exato do header `X-Signature` durante o *grace period* de 24h (como coexistência das duas assinaturas e eventual inclusão de `X-Timestamp` no texto assinado) e a estratégia de proteção da secret em repouso no MySQL.
- Como o CRUD de webhooks (incluindo rotação) aceita inicialmente qualquer role autenticada sem vínculo `User <-> Customer` no JWT, o endurecimento de autorização por cliente fica registrado como risco a acompanhar.

## Referências

- `src/shared/logger/index.ts` (`redactPaths`, `logger`)
- `src/middlewares/validate.middleware.ts` (`validate`)
- `prompts/contexto/documento.contexto.arquitetural.md`
- `TRANSCRICAO.md` (`[09:19] Sofia`, `[09:20] Sofia`, `[09:21] Sofia`, `[09:22] Sofia`, `[09:23] Sofia`, `[09:44] Diego`, `[09:46] Sofia`)
