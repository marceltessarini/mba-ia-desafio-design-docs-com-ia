# PRD: Sistema de Webhooks de Notificação de Pedidos

> **Documento:** Product Requirements Document (PRD)  
> **Produto / Sistema:** Order Management System (OMS)  
> **Data:** 2026-12-16  
> **Documentos relacionados:** [RFC](./RFC.md) | [FDD](./FDD.md) | [ADRs](./adrs/ADR-001-outbox-no-mysql.md)

---

## 1. Resumo e Contexto da Feature

O **Sistema de Webhooks de Notificação de Pedidos** será entregue como evolução do **Order Management System (OMS)** já existente em produção — plataforma responsável pela gestão de usuários, clientes B2B, produtos, estoque e ciclo de vida de pedidos. Atualmente, o OMS não possui nenhum mecanismo de eventos, filas ou notificações externas.

O público-alvo principal são os **clientes B2B integradores** (com demanda formal inicial de **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo**), além dos **operadores/representantes autenticados** que gerenciam cadastros pela API e dos **administradores internos** responsáveis pelo reprocessamento manual de falhas permanentes.

O objetivo de negócio desta feature é fornecer notificações automáticas (*outbound*) em tempo real (latência abaixo de 10 segundos) sempre que o status de um pedido mudar, eliminando consultas repetitivas de polling pelos clientes, melhorando a qualidade da integração e mitigando o risco comercial de migração da Atlas Comercial para um concorrente até o fim do trimestre (meta de entrega para fim de novembro).

---

## 2. Problema e Motivação

### Cenário atual
Hoje, quando o status de um pedido muda no OMS, os clientes B2B não são avisados automaticamente. Para acompanhar seus pedidos, **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** precisam consultar periodicamente o endpoint de listagem de pedidos em modelo de polling. Esse modelo torna a integração lenta e custosa para os integradores e exige acompanhamento manual quando ocorre atraso na atualização.

### Evidências e impactos reais
- **Demanda formal de 3 clientes B2B:** Atlas Comercial, MaxDistribuição e Nova Cargo solicitaram formalmente notificações em tempo real de mudança de status de pedidos.
- **Risco comercial imediato:** a **Atlas Comercial** sinalizou que pode migrar para um concorrente caso a capacidade não seja entregue até o **fim do trimestre** (meta acordada de **fim de novembro**).
- **Expectativa de "tempo real":** os clientes confirmaram que entregas **abaixo de 10 segundos** atendem plenamente à expectativa operacional, eliminando atualizações manuais.
- **Realidade operacional já observada nos clientes:**
  - Já ocorreram janelas reais de **manutenção planejada de cerca de 2 horas** nos servidores de clientes, exigindo tolerância a indisponibilidades temporárias sem perda de eventos.
  - Já ocorreu incidente anterior de **cliente vazando credencial (secret) em log de aplicação**, reforçando a necessidade de isolamento por endpoint e troca segura de chave sem interromper a integração.

### Por que o modelo atual não atende
O polling periódico sobre a API de pedidos transfere custo e latência para os clientes sem oferecer notificação reativa. Como o OMS não possui hoje nenhum mecanismo prévio de notificação externa, a construção de webhooks *outbound* confiáveis e seguros é necessária para atender à demanda comercial dentro do prazo acordado.

---

## 3. Público-Alvo e Cenários de Uso

### Perfis e atores envolvidos
- **Clientes B2B Integradores (Atlas Comercial, MaxDistribuição e Nova Cargo):** consomem notificações HTTPS enviadas pela plataforma sempre que seus pedidos mudam para status assinados; validam a autenticidade/integridade da mensagem e garantem processamento idempotente em seus sistemas.
- **Usuários Autenticados (Operadores / Representantes de Clientes):** interagem diretamente com a API REST do OMS para cadastrar, listar, editar e remover configurações de webhooks de um cliente, rotacionar secrets e consultar o histórico recente de entregas.
- **Administradores Internos (`ADMIN`):** possuem permissão exclusiva para acionar o reprocessamento manual (replay) de eventos em falha permanente na Dead Letter Queue (DLQ), sob registro obrigatório de auditoria.

### Cenários principais de uso
1. **Onboarding e configuração seletiva de eventos:** um representante autenticado cadastra a URL HTTPS do cliente e escolhe receber apenas os status relevantes para sua operação (por exemplo, `SHIPPED` e `DELIVERED`), recebendo na resposta a secret única gerada pela plataforma para validação das entregas.
2. **Acompanhamento de pedidos em tempo real:** assim que um pedido do cliente muda de status no OMS, o sistema registra o evento atomicamente e entrega a notificação assinada em menos de 10 segundos, com os dados básicos do pedido (sem precisar realizar polling contínuo).
3. **Resiliência durante manutenção planejada do cliente:** se o servidor do cliente ficar indisponível por cerca de 2 horas durante uma janela de manutenção, a plataforma retenta automaticamente com intervalos crescentes até a entrega ser concluída, sem exigir intervenção manual.
4. **Diagnóstico de integração pelo histórico de entregas:** quando um cliente precisa verificar o comportamento de seu endpoint, consulta as entregas recentes (aproximadamente as últimas 100), visualizando sucesso ou falha, payload enviado, resposta recebida e tempo de resposta.
5. **Troca segura de credencial sem indisponibilidade:** diante de rotação periódica ou suspeita de vazamento de chave, o cliente solicita uma nova secret pela API e dispõe de 24 horas em que a chave antiga e a nova permanecem válidas em paralelo para migrar seus sistemas sem perder notificações.
6. **Recuperação após indisponibilidade prolongada:** caso um cliente fique fora do ar por mais de ~15 horas e seus eventos sigam para a DLQ, um administrador interno aciona o reprocessamento manual assim que o cliente restabelece seu endpoint, com registro de auditoria.

---

## 4. Objetivos e Métricas de Sucesso

| Objetivo de Negócio / Produto | Métrica | Meta Alvo Quantitativa |
| --- | --- | --- |
| Entregar notificações de mudança de status em "tempo real" para clientes B2B, eliminando polling contínuo | Latência entre a mudança de status do pedido e a entrega da notificação no endpoint do cliente | **`< 10 segundos`** em operação normal (com ciclo de leitura de `2 segundos` no pior caso validado com Produto) |
| Reter a Atlas Comercial e atender os 3 clientes B2B dentro da janela comercial | Prazo de conclusão da entrega completa (incluindo revisão obrigatória de Segurança antes do deploy) | **`3 sprints`** até **fim de novembro**, com reserva mínima de **`2 dias úteis`** para revisão de Segurança |
| Garantir entrega confiável durante indisponibilidades temporárias dos integradores | Janela total de retentativas automáticas com backoff exponencial e tempo limite por tentativa | **`5 tentativas`** (`1m / 5m / 30m / 2h / 12h`, janela total de **`~15 horas`**) cobrindo manutenções planejadas de `~2 horas`, com timeout de **`10 segundos`** por disparo |
| Permitir troca de credenciais sem interromper integrações ativas | Janela de convivência paralela entre a secret antiga e a nova após rotação | ***Grace period* de `24 horas`** |
| Evitar envio de eventos anômalos e manter notificações enxutas | Tamanho máximo do payload do evento enviado | **`<= 64KB`** (falhando com erro explícito caso ultrapasse, sem truncamento) |

---

## 5. Escopo e Fora de Escopo

### 5.1 Escopo Incluso
Precisa obrigatoriamente estar pronto nesta entrega:
- Notificações exclusivamente **outbound** (do OMS para endpoints HTTPS dos clientes B2B).
- API autenticada para gestão de webhooks por cliente (criação com geração e retorno de secret única, listagem por cliente, edição de URL/status assinados/estado ativo e remoção), recebendo o identificador do cliente explicitamente na requisição.
- Rotação de secret via API com *grace period* de 24 horas mantendo a chave anterior válida em paralelo.
- Filtro por status assinados no momento do registro do evento (não gravar eventos quando nenhum webhook ativo do cliente assinar o status).
- Persistência atômica de eventos na mudança de status do pedido com snapshot enxuto do payload (campos básicos do pedido, sem lista de itens) e limite máximo de 64KB.
- Processamento assíncrono em worker separado da API em polling de 2 segundos (modelo de worker único), com entrega *at-least-once* e identificador único de evento para deduplicação no cliente.
- Assinatura `HMAC-SHA256` sobre o corpo da notificação, secret única por endpoint e exigência obrigatória de URL `https`.
- Política de retentativas com timeout de 10 segundos, backoff exponencial (`1m / 5m / 30m / 2h / 12h`), encaminhamento de falhas permanentes para Dead Letter Queue (DLQ) dedicada e replay manual restrito à role `ADMIN` com log de auditoria.
- Consulta de histórico recente de entregas por webhook (aproximadamente as últimas 100 entregas, com sucesso/falha, payload, resposta e tempo de resposta).
- Documentação de integração via API destacada no portal de desenvolvedor (incluindo orientação sobre entrega *at-least-once* e deduplicação pelo cliente).

### 5.2 Fora de Escopo
Itens explicitamente descartados ou adiados durante a reunião:
- **Webhooks inbound (recebimento de eventos dos clientes):** descartado — os clientes desejam apenas receber notificações da plataforma, não enviar eventos.
- **Dashboard visual / painel frontend para clientes:** fora de escopo desta entrega — a entrega restringe-se à API e documentação no portal; o painel visual pertence a projeto separado do time de frontend.
- **Notificação por e-mail como fallback de falha:** adiado para fase futura — o time decidiu avaliar após medir o impacto real da primeira entrega.
- **Arquivamento automático de eventos entregues (~30 dias):** explicitamente declarado fora de escopo desta entrega.
- **Múltiplos workers em paralelo, particionamento por pedido, lock pessimista e garantia de ordenação global:** adiados para fase futura — clientes não demandaram ordenação global e a operação inicial com worker único atende à necessidade atual.
- ***Rate limiting* de saída para clientes:** adiado / mantido em observação nesta entrega para avaliar comportamento real antes de implementar.
- **Restrição de acesso por role no CRUD de webhooks:** adiada — qualquer usuário autenticado pode gerenciar configurações de webhook nesta fase, ficando o endurecimento para momento posterior.
- **Envio da lista de itens do pedido no payload e truncamento de payloads acima de 64KB:** descartados — o payload permanece enxuto (clientes consultam os detalhes do pedido pela API de pedidos caso necessário) e eventos acima de 64KB devem falhar com erro explícito.

---

## 6. Requisitos Funcionais

### RF-01 — Cadastro de Webhook por Cliente
- **Descrição:** Permitir que um usuário autenticado cadastre um endpoint de webhook para um cliente específico, informando URL HTTPS e lista de status assinados, recebendo a secret única gerada pela plataforma.
- **Fluxo principal:**
  1. O usuário autenticado envia a solicitação de cadastro informando o identificador do cliente, a URL de destino, os status de pedido desejados (ex.: `PAID`, `SHIPPED`, `DELIVERED`) e o estado ativo.
  2. O sistema valida autenticação, URL em formato HTTPS obrigatório, validade dos status e existência do cliente.
  3. O sistema gera uma secret única exclusiva para esse endpoint e persiste a configuração.
  4. O sistema confirma o cadastro retornando os dados do webhook e a secret gerada.
- **Variações comuns e exceções:** Um mesmo cliente pode cadastrar múltiplos endpoints com listas de status distintas; um endpoint pode ser cadastrado inicialmente inativo.
- **Condições de bloqueio ou erro:** Bloquear requisições sem autenticação válida, URL que utilize `http` ou formato inválido, lista vazia ou com status inexistentes no ciclo de pedidos, ou cliente inexistente.
- **Prioridade:** Alta (obrigatória nesta entrega).

### RF-02 — Listagem de Webhooks por Cliente
- **Descrição:** Permitir que um usuário autenticado liste os webhooks cadastrados para um cliente específico.
- **Fluxo principal:**
  1. O usuário autenticado solicita a listagem informando o identificador do cliente.
  2. O sistema recupera os endpoints configurados para aquele cliente.
  3. O sistema retorna a lista contendo URL, status assinados, estado ativo e metadados cadastrais, **sem expor a secret**.
- **Variações comuns e exceções:** Caso o cliente ainda não possua webhooks cadastrados, retornar lista vazia normalmente; suportar paginação padrão da API.
- **Condições de bloqueio ou erro:** Bloquear requisições não autenticadas ou sem identificador de cliente válido.
- **Prioridade:** Alta (obrigatória nesta entrega).

### RF-03 — Edição de Configuração de Webhook
- **Descrição:** Permitir que um usuário autenticado atualize a URL, a lista de status assinados ou o estado ativo/inativo de um webhook existente.
- **Fluxo principal:**
  1. O usuário autenticado informa o identificador do webhook e os campos que deseja alterar (URL, status assinados e/ou estado ativo).
  2. O sistema valida que o webhook existe e que os novos dados obedecem às regras de validação (incluindo HTTPS obrigatório caso a URL seja alterada).
  3. O sistema persiste as alterações e retorna a configuração atualizada sem expor a secret.
- **Variações comuns e exceções:** Atualização parcial apenas para pausar/reativar (`active`) ou ajustar o filtro de status sem alterar a URL nem a secret.
- **Condições de bloqueio ou erro:** Bloquear requisições não autenticadas, webhook inexistente, URL não-HTTPS ou filtro de status inválido.
- **Prioridade:** Alta (obrigatória nesta entrega).

### RF-04 — Remoção de Webhook
- **Descrição:** Permitir que um usuário autenticado remova uma configuração de webhook existente.
- **Fluxo principal:**
  1. O usuário autenticado solicita a remoção informando o identificador do webhook.
  2. O sistema verifica se o webhook existe e efetua a remoção da configuração.
  3. O sistema confirma que o endpoint deixou de receber novas notificações.
- **Variações comuns e exceções:** Remoção de endpoint que já possui histórico de entregas ou eventos pendentes (comportamento detalhado sujeito ao fechamento técnico no [RFC](./RFC.md) e [FDD](./FDD.md)).
- **Condições de bloqueio ou erro:** Bloquear requisições não autenticadas ou identificador de webhook inexistente.
- **Prioridade:** Alta (obrigatória nesta entrega).

### RF-05 — Rotação de Secret com *Grace Period* de 24 Horas
- **Descrição:** Permitir que um usuário autenticado gere uma nova secret para um webhook mantendo a secret anterior válida em paralelo por 24 horas.
- **Fluxo principal:**
  1. O usuário autenticado aciona a rotação de secret para um webhook existente.
  2. O sistema gera uma nova secret única, move a secret vigente para validade temporária de 24 horas e atualiza o cadastro.
  3. O sistema retorna a nova secret e o prazo de expiração da chave anterior.
  4. Durante 24 horas, as entregas permitem validação tanto pela secret nova quanto pela antiga; após esse prazo, a antiga é invalidada.
- **Variações comuns e exceções:** Caso ocorra nova rotação antes de encerrar as 24 horas, a chave recém-substituída assume o papel de chave anterior em *grace period* e a mais antiga deixa de valer.
- **Condições de bloqueio ou erro:** Bloquear requisições não autenticadas ou webhook inexistente.
- **Prioridade:** Alta (obrigatória nesta entrega).

### RF-06 — Registro Atômico de Eventos com Filtro de Status e Snapshot
- **Descrição:** Registrar atomicamente na outbox os eventos de mudança de status de pedido apenas para webhooks ativos que assinam o novo status, preservando um snapshot enxuto do pedido.
- **Fluxo principal:**
  1. Um pedido tem seu status alterado no OMS dentro da transação principal de atualização do pedido.
  2. Dentro dessa mesma transação, o sistema verifica quais webhooks ativos do cliente assinam o novo status.
  3. Para cada webhook assinante, o sistema gera um identificador único de evento, renderiza o snapshot enxuto (dados básicos do pedido, como número, status anterior/novo, cliente e valor total, sem lista de itens) e valida o teto de 64KB.
  4. O sistema grava os eventos na outbox e confirma a transação de forma atômica.
- **Variações comuns e exceções:** Se nenhum webhook ativo do cliente assinar o novo status, nenhum evento é gravado e a mudança de status conclui normalmente; se a mudança de status sofrer rollback, nenhum evento é persistido.
- **Condições de bloqueio ou erro:** Se o payload ultrapassar 64KB (sem truncamento) ou ocorrer falha na gravação da outbox, a operação falha explicitamente e desfaz a transação da mudança de status para evitar inconsistência.
- **Prioridade:** Alta (obrigatória nesta entrega).

### RF-07 — Disparo Assíncrono Outbound Assinado
- **Descrição:** Consumir continuamente os eventos pendentes da outbox em processo separado e enviar notificações HTTPS assinadas aos endpoints dos clientes em menos de 10 segundos.
- **Fluxo principal:**
  1. O worker separado consulta periodicamente (a cada 2 segundos) os eventos pendentes mais antigos em lotes pequenos.
  2. Para cada evento, o worker assina o corpo JSON com `HMAC-SHA256` usando a secret do endpoint (considerando a janela de 24h caso haja rotação ativa).
  3. O worker envia a notificação HTTPS incluindo assinatura, identificador único do evento (para deduplicação), timestamp de envio e identificador do webhook, respeitando timeout de 10 segundos.
  4. Diante de confirmação de sucesso do cliente, o sistema registra o resultado da entrega e marca o evento como entregue.
- **Variações comuns e exceções:** Entregas podem ocorrer mais de uma vez em cenários de timeout ou replay (*at-least-once*), cabendo ao receptor deduplicar pelo identificador único do evento; em worker único, eventos de um mesmo pedido são processados em ordem cronológica de emissão.
- **Condições de bloqueio ou erro:** Bloquear qualquer tentativa de disparo sem secret configurada; respostas fora de sucesso, erros de rede ou estouro do timeout de 10 segundos acionam o fluxo de retentativa (RF-08).
- **Prioridade:** Alta (obrigatória nesta entrega).

### RF-08 — Retentativa com Backoff Exponencial e Encaminhamento para DLQ
- **Descrição:** Reagendar automaticamente entregas falhas em 5 intervalos crescentes e mover falhas permanentes para uma Dead Letter Queue (DLQ) dedicada.
- **Fluxo principal:**
  1. Ao detectar falha ou timeout (10 segundos) na entrega de um evento, o worker registra a tentativa falha.
  2. Enquanto houver tentativas disponíveis, o worker reagenda o evento seguindo a progressão de backoff exponencial (`1m`, `5m`, `30m`, `2h`, `12h`).
  3. Se o cliente responder com sucesso em qualquer retentativa, o evento é concluído como entregue.
  4. Esgotadas as tentativas (após ~15 horas), o sistema move o evento para a tabela dedicada de DLQ contendo o payload, o motivo da falha e o timestamp, marcando o registro na outbox como falha permanente.
- **Variações comuns e exceções:** Indisponibilidades temporárias (como manutenções planejadas de ~2 horas) recuperam-se automaticamente nas retentativas intermediárias sem intervenção humana.
- **Condições de bloqueio ou erro:** Nenhuma falha externa pode impactar ou reverter o status já confirmado do pedido no OMS; falhas após o teto de retentativas deixam de ser tentadas automaticamente.
- **Prioridade:** Alta (obrigatória nesta entrega).

### RF-09 — Consulta ao Histórico Recente de Entregas
- **Descrição:** Permitir que um usuário autenticado consulte o histórico recente de entregas realizadas para um webhook específico.
- **Fluxo principal:**
  1. O usuário autenticado solicita o histórico informando o identificador do webhook.
  2. O sistema recupera as entregas mais recentes (aproximadamente as últimas 100 entregas).
  3. O sistema retorna, para cada entrega, indicação de sucesso ou falha, payload enviado, resposta recebida e tempo de resposta.
- **Variações comuns e exceções:** Webhook recém-criado sem envios retorna lista vazia; entregas com múltiplas tentativas exibem o histórico correspondente.
- **Condições de bloqueio ou erro:** Bloquear requisições não autenticadas ou identificador de webhook inexistente.
- **Prioridade:** Alta (obrigatória nesta entrega).

### RF-10 — Replay Manual Administrativo de Eventos da DLQ
- **Descrição:** Permitir que um usuário com perfil `ADMIN` reenvie manualmente um evento da DLQ para a fila pendente da outbox, com registro obrigatório de auditoria.
- **Fluxo principal:**
  1. Um administrador autenticado solicita o replay informando o identificador do registro na DLQ.
  2. O sistema valida que o solicitante possui role `ADMIN` e que o registro na DLQ existe.
  3. O sistema recoloca o evento na outbox como pendente para novo processamento pelo worker (preservando o identificador único do evento para deduplicação pelo cliente).
  4. O sistema grava log de auditoria identificando quem acionou o replay e confirma a solicitação.
- **Variações comuns e exceções:** O evento pode ser reprocessado novamente caso o cliente volte a falhar e corrija seu endpoint posteriormente.
- **Condições de bloqueio ou erro:** Bloquear com erro de permissão qualquer usuário autenticado que não possua role `ADMIN` (como operadores); bloquear caso o registro na DLQ ou o webhook associado não exista.
- **Prioridade:** Alta (obrigatória nesta entrega).

---

## 7. Requisitos Não Funcionais

- **Performance e Latência:**
  - Entrega ponta a ponta das notificações em **menos de 10 segundos** em operação normal, sustentada por ciclo de polling de **2 segundos** (latência mínima de 2s no pior caso).
  - Timeout máximo de **10 segundos** por requisição HTTP enviada ao endpoint do cliente.
  - Tamanho máximo de **64KB** por payload de evento, com falha explícita caso ultrapasse (sem truncamento).
- **Segurança e Controle de Acesso:**
  - Obrigatoriedade de **HTTPS (TLS)** para todos os endpoints cadastrados, recusando URLs `http`.
  - Autenticidade e integridade garantidas por assinatura **`HMAC-SHA256`** sobre o corpo da notificação com **secret única por endpoint** gerada pela plataforma e rotação com ***grace period* de 24 horas**.
  - Autenticação via JWT em todos os endpoints; CRUD e histórico abertos a qualquer role autenticada nesta fase e **replay de DLQ restrito exclusivamente à role `ADMIN`** com trilha de auditoria.
  - Proteção obrigatória contra vazamento de secrets e assinaturas nos logs internos da aplicação e **revisão obrigatória de Segurança (mínimo de 2 dias úteis)** antes do deploy.
- **Observabilidade (Logs):**
  - Reuso exclusivo do mecanismo de logs estruturados já existente no projeto (sem introduzir nova biblioteca de logging) e registro obrigatório de auditoria identificando o administrador em cada replay de DLQ.
  - *Nota:* métricas dedicadas de monitoramento e tracing distribuído não foram especificados na reunião e não compõem o escopo desta entrega.
- **Confiabilidade e Resiliência:**
  - Consistência atômica entre a atualização do status do pedido e o registro do evento na outbox (commit ou rollback conjunto).
  - Isolamento do consumo assíncrono em processo worker separado da API HTTP, garantindo que reinicializações da API não interrompam entregas.
  - Garantia de entrega ***at-least-once*** com identificador único de evento, política de 5 retries com backoff exponencial (`1m / 5m / 30m / 2h / 12h`) e tabela dedicada de DLQ.
  - Ordenação implícita por pedido enquanto operar em modelo de worker único (sem garantia de ordenação global).
- **Compatibilidade e Manutenibilidade:**
  - Retrocompatibilidade total com os contratos e fluxos existentes do OMS, sem afetar o comportamento atual de criação e gestão de pedidos para clientes que não utilizam webhooks.
  - Reuso integral dos padrões arquiteturais, de validação, de tratamento de erros e de logging já estabelecidos no sistema (detalhados no [ADR-006](./adrs/ADR-006-reuso-de-padroes-do-projeto.md) e no [FDD](./FDD.md)).
- **Dimensões não especificadas na reunião:** metas percentuais formais de disponibilidade (SLA de uptime), requisitos regulatórios de compliance e requisitos de acessibilidade (a entrega é exclusivamente via API) não foram definidos na reunião.

---

## 8. Decisões e Trade-offs Principais

As seis decisões arquiteturais abaixo foram fechadas pela equipe e consolidadas no [RFC](./RFC.md) e nos ADRs do pacote:

| Decisão Assumida | Por que foi decidida | Trade-off Principal Aceito | Referência |
| --- | --- | --- | --- |
| **Padrão *Transactional Outbox* no MySQL** | Garante atomicidade com a mudança de status do pedido sem travar transações com HTTP síncrono e sem subir nova infraestrutura (como Redis Cluster) para um time pequeno. | A tabela de outbox cresce continuamente enquanto o arquivamento (~30 dias) permanecer fora de escopo; erro na outbox reverte a mudança de status. | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| **Worker em processo separado com polling de 2s** | Evita que reinicializações da API derrubem entregas e atende ao SLA `< 10s` sem improvisar triggers no MySQL. | Limitação inicial a worker único (sem garantia de ordenação global; escala horizontal futura exigirá particionamento ou lock pessimista) e operação de um segundo processo. | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| **Backoff exponencial (5 tentativas: `1m/5m/30m/2h/12h`) + DLQ separada + replay `ADMIN`** | Absorve manutenções planejadas de ~2h sem deixar eventos pendurados indefinidamente e mantém a fila principal limpa para debug e reprocessamento seguro. | Indisponibilidades acima de ~15h exigem replay manual administrativo (fallback por e-mail adiado para fase futura). | [ADR-003](./adrs/ADR-003-retry-backoff-e-dlq.md) |
| **Entrega *at-least-once* com identificador único de evento** | Padrão consolidado de mercado (como Stripe e GitHub), evitando a alta complexidade bilateral de *exactly-once*. | Transfere ao cliente receptor a responsabilidade de implementar deduplicação idempotente, exigindo documentação clara no portal. | [ADR-004](./adrs/ADR-004-entrega-at-least-once-e-event-id.md) |
| **Assinatura `HMAC-SHA256`, secret por endpoint e rotação com 24h de *grace period*** | Comprova autenticidade/integridade fora da infraestrutura interna e isola o impacto de eventual vazamento de chave em cliente. | Exige controle simultâneo de duas secrets por endpoint durante 24h e proteção redobrada contra exposição em logs e em repouso. | [ADR-005](./adrs/ADR-005-hmac-sha256-e-secret-por-endpoint.md) |
| **Reuso máximo dos padrões existentes do OMS** | Mantém consistência arquitetural, reduz risco de fragmentação e viabiliza a entrega nas 3 sprints com time pequeno. | Herda limitações atuais da autenticação (ausência de vínculo entre usuário e cliente no JWT, mantendo o CRUD aberto a qualquer role autenticada nesta fase). | [ADR-006](./adrs/ADR-006-reuso-de-padroes-do-projeto.md) |

---

## 9. Dependências

### Dependências entre áreas, papéis e revisões
- **Segurança (Sofia):** reserva obrigatória de pelo menos **2 dias úteis** antes do deploy para revisão do código de assinatura `HMAC-SHA256`, geração/rotação de secrets e proteção contra vazamento em logs, além de alinhamento sobre a exposição atual de auto-cadastro de usuários `ADMIN` e proteção das secrets em repouso.
- **Produto / Documentação (Marcos):** publicação da documentação destacada no **portal de desenvolvedor** (orientando integração via API, validação de assinatura `HMAC-SHA256`, entrega *at-least-once* e deduplicação por identificador de evento) e comunicação de prazo e validação com Atlas Comercial, MaxDistribuição e Nova Cargo.
- **Alinhamento dos revisores do RFC (Larissa, Marcos, Bruno, Diego e Sofia):** fechamento das **Questões em Aberto** registradas no [RFC](./RFC.md) (como localização definitiva do identificador de cliente nas rotas, formato exato da assinatura durante o *grace period* de 24h, emissão ou não na criação de pedidos em `PENDING`, parâmetros de lote/recuperação do worker e política de exclusão/retenção de histórico e DLQ) antes do congelamento final dos contratos no [FDD](./FDD.md).

### Dependências técnicas internas no OMS
- Extensão controlada do fluxo transacional de mudança de status de pedidos para gravar na outbox, criação das novas estruturas de persistência no MySQL existente, ampliação da proteção contra vazamento de secrets nos logs internos e disponibilização operacional do processo worker separado em instância única (todos especificados em detalhe no [FDD](./FDD.md)).

---

## 10. Riscos e Mitigação

| Risco | Probabilidade | Impacto | Ações de Mitigação e Contingência |
| --- | :---: | :---: | --- |
| **Perda comercial (churn) da Atlas Comercial** caso a entrega ultrapasse o prazo estimado de 3 sprints / fim de novembro | Média | Alto | - Acompanhar de perto a divisão planejada nas 3 sprints (outbox/DLQ, worker/retry, CRUD/histórico, integração e testes ponta a ponta);<br>- Agendar antecipadamente a janela obrigatória de 2 dias úteis de revisão da Sofia no fim da entrega para evitar gargalo de última hora;<br>- Alinhar expectativas e cronograma de integração diretamente com a Atlas Comercial (Marcos). |
| **Exposição indevida de privilégio `ADMIN`** via auto-cadastro público de usuários no sistema atual (identificado no [RFC](./RFC.md) e [FDD](./FDD.md)), enfraquecendo a proteção do replay da DLQ | Alta *(se exposto em produção)* | Alto | - Sinalizar formalmente à Segurança (Sofia) antes da entrada em produção;<br>- Restringir a criação de usuários `ADMIN` fora do cadastro público antes do lançamento da funcionalidade de replay. |
| **Acesso *cross-customer* no CRUD de webhooks** nesta entrega, pois a autenticação atual identifica o operador e não possui vínculo direto com o cliente B2B | Média | Médio / Alto | - Validar formalmente com Segurança e Produto a aceitação controlada desse risco nesta primeira fase (conforme Questão em Aberto no [RFC](./RFC.md)), dado que operadores internos representam os clientes;<br>- Planejar o vínculo entre usuário e cliente e o endurecimento de permissões para fase posterior. |
| **Vazamento de secrets ou assinaturas em logs internos** caso o mascaramento de logs do sistema não seja ampliado antes do deploy | Média | Alto | - Estender obrigatoriamente a redação de campos sensíveis nos logs antes de qualquer teste com credenciais reais;<br>- Validar a proteção durante a revisão dedicada de Segurança (2 dias úteis);<br>- **Contingência:** em caso de suspeita de exposição de chave de um cliente, acionar imediatamente a rotação de secret via API para o endpoint afetado (impacto isolado pela secret única por endpoint). |
| **Crescimento contínuo da outbox e quebra de ordenação por pedido** (arquivamento ~30 dias fora de escopo; subir mais de 1 instância do worker quebra a ordenação implícita) | Média | Médio | - Garantir indexação adequada na outbox por status e data de criação para manter o polling performático;<br>- Restringir a operação desta fase a exatamente 1 instância do processo worker;<br>- Priorizar o arquivamento automático (~30 dias) na próxima fase. |
| **Processamento duplicado nos sistemas dos clientes B2B** caso não implementem deduplicação pelo identificador único do evento | Média | Médio | - Destacar o comportamento *at-least-once* e a obrigação de deduplicação no portal de desenvolvedor (Marcos);<br>- Validar a integração ponta a ponta com Atlas Comercial, MaxDistribuição e Nova Cargo antes de encerrar o onboarding;<br>- **Contingência:** em caso de divergência ou falha no receptor, utilizar o histórico recente de entregas e o replay manual administrativo para reconciliação controlada. |

---

## 11. Critérios de Aceitação

A feature será considerada pronta para entrega quando todos os critérios objetivos abaixo forem verificados:

- [ ] **Gestão de webhooks via API:** usuários autenticados conseguem criar, listar por cliente, editar e remover webhooks, com URLs `http` bloqueadas na validação e secret única gerada e exibida exclusivamente na criação e na rotação.
- [ ] **Filtragem e atomicidade na mudança de status:** mudanças de status de pedidos geram eventos na outbox somente para webhooks ativos que assinam o novo status, com snapshot enxuto sem itens, garantindo rollback conjunto em caso de erro (incluindo payloads acima de 64KB).
- [ ] **Latência de entrega em tempo real:** em operação normal com endpoint do cliente respondendo rapidamente, as notificações chegam ao cliente em **menos de 10 segundos** após a mudança de status.
- [ ] **Segurança e rotação de credenciais:** todas as notificações saem sobre HTTPS assinadas com `HMAC-SHA256`, usando secret única por endpoint; ao rotacionar a secret, a chave antiga permanece válida em paralelo por **24 horas** e deixa de ser aceita após esse prazo.
- [ ] **Resiliência e recuperação:** chamadas sem resposta em **10 segundos** são tratadas como falha; falhas acionam **5 retentativas** com backoff exponencial (`1m / 5m / 30m / 2h / 12h`); após esgotamento, o evento é movido para a DLQ dedicada preservando payload, motivo e timestamp.
- [ ] **Replay administrativo auditado:** apenas usuários com role `ADMIN` conseguem acionar o replay manual da DLQ (operadores são bloqueados), devolvendo o evento para reprocessamento com o mesmo identificador único e gerando log de auditoria com quem executou a ação.
- [ ] **Histórico de entregas:** usuários autenticados conseguem consultar as entregas recentes (aproximadamente as últimas 100) de um webhook visualizando sucesso/falha, payload, resposta e tempo de resposta.
- [ ] **Proteção de logs e revisão de Segurança:** secrets e assinaturas não aparecem em texto puro nos logs da aplicação e o código de segurança (`HMAC-SHA256` e geração de secret) recebe aprovação formal na **revisão obrigatória de Segurança (mínimo de 2 dias úteis)** antes do deploy.
- [ ] **Documentação publicada:** guia de integração via API, validação de assinatura e deduplicação *at-least-once* publicado no portal de desenvolvedor para os clientes B2B.

---

## 12. Estratégia de Testes e Validação

A validação da entrega combina três camadas alinhadas ao planejamento das 3 sprints e aos documentos técnicos ([RFC](./RFC.md) e [FDD](./FDD.md)):

1. **Testes automatizados (unitários, de integração e ponta a ponta):**
   - **Regras de negócio e segurança:** validação de URL HTTPS obrigatória, geração e rotação de secret com janela de 24 horas, cálculo e verificação de assinatura `HMAC-SHA256`, rejeição sem truncamento de payloads acima de 64KB e progressão do backoff exponencial.
   - **Fluxos ponta a ponta (previstos no planejamento de 3 sprints):** atomicidade entre mudança de status do pedido e gravação na outbox (incluindo filtro por status assinados e rollback em erro), ciclo assíncrono do worker (entrega com sucesso em `< 10s`, estouro de timeout de `10s`, retentativas e movimentação para DLQ), operações de CRUD e histórico de entregas autenticadas, e restrição do replay manual à role `ADMIN` com geração do log de auditoria.
2. **Revisão obrigatória de Segurança (`>= 2 dias úteis` antes do deploy):**
   - Revisão dedicada conduzida pela Engenharia de Segurança (Sofia) sobre a geração/rotação de secrets, assinatura `HMAC-SHA256`, bloqueio de URLs inseguras e ausência de vazamento de credenciais nos logs.
3. **Validação de integração com os clientes B2B:**
   - Publicação prévia da documentação no portal de desenvolvedor (Marcos) e validação ponta a ponta dos contratos de assinatura e deduplicação por identificador único de evento junto à **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** antes do encerramento do rollout.
