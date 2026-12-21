# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Feature | Sistema de Webhooks de Notificação de Pedidos |
| Autor | Leonardo Fraga |
| Data | 2026-12-20 |
| Status | Em revisão |
| Reunião de origem | Reunião técnica de quinta-feira, 09:00 (a transcrição não traz a data); prazos citados são relativos a ela |
| Stakeholders | Larissa (Tech Lead, conduziu a reunião), Marcos (Product Manager), Bruno (Engenheiro Pleno, time de Pedidos), Diego (Engenheiro Sênior, time de Plataforma), Sofia (Engenheira de Segurança) |
| Clientes solicitantes | Atlas Comercial, MaxDistribuição e Nova Cargo (`[09:00] Marcos`) |
| Prazo citado | "A Atlas quer pra fim de novembro" (`[09:45] Marcos`). Na abertura, Marcos também citou "fim do trimestre" (`[09:00] Marcos`) |
| Estimativa | Três sprints, com a revisão de segurança da Sofia incluída no fim (`[09:46] Larissa`, `[09:47] Larissa`) |
| Documentos relacionados | [RFC](./RFC.md), [FDD](./FDD.md), [ADRs](./adrs/), [Tracker](./TRACKER.md) |

**Convenções.** Cada requisito, número, restrição e risco cita a origem: uma fala da reunião no formato `[hh:mm] Nome` ou um caminho do código. O que é avaliação ou proposta do autor vem marcado como tal. Este documento responde **por que e o quê**; a arquitetura está no [RFC](./RFC.md), cada decisão no seu ADR e o detalhe de implementação (contratos, dados, erros) no [FDD](./FDD.md).

---

## 1. Resumo e contexto da feature

O Order Management System passa a **avisar os clientes B2B, por webhook, sempre que o status de um pedido deles muda**. Hoje a plataforma não tem nenhum mecanismo de notificação externa, e os clientes descobrem mudanças consultando a API de pedidos repetidamente (`[09:00] Marcos`).

Com a feature, o cliente cadastra pela API um ou mais endereços HTTPS, escolhe quais status quer receber e passa a receber uma chamada assinada a cada mudança, em menos de 10 segundos (`[09:02] Marcos`, `[09:20] Sofia`, `[09:23] Sofia`, `[09:31] Marcos`, `[09:33] Marcos`, `[09:44] Sofia`). Se o endereço estiver fora do ar, a plataforma tenta de novo por cerca de 15 horas; depois disso, o evento fica guardado e um administrador pode reenviá-lo (`[09:17] Diego`, `[09:18] Diego`). O fluxo é só de saída: a plataforma notifica, o cliente não envia eventos para a plataforma (`[09:02] Marcos`, `[09:03] Sofia`).

## 2. Problema e motivação

**A dor.** Três clientes B2B, Atlas Comercial, MaxDistribuição e Nova Cargo, fizeram na semana anterior à reunião um pedido formal para serem notificados em tempo real quando o status dos pedidos muda. Hoje eles consultam a listagem de pedidos da API "de tempos em tempos" para ver se algo mudou, o que deixa a integração "lenta e cara pra eles" (`[09:00] Marcos`).

**O que "tempo real" significa para eles.** Marcos perguntou diretamente: "qualquer coisa abaixo de 10 segundos já é 'tempo real'". O importante é que a informação não fique pendurada e que eles não precisem ficar atualizando manualmente (`[09:02] Marcos`).

**Por que agora.** Na abertura da reunião, Marcos relatou que a Atlas sugeriu que pode migrar para um concorrente se a entrega não sair até o "fim do trimestre" (`[09:00] Marcos`). Na discussão de prazo, Marcos citou: "A Atlas quer pra fim de novembro" (`[09:45] Marcos`). A reunião não relacionou as duas datas.

**Quem pediu.** Os três clientes, via Marcos (Product Manager), que trouxe o contexto (`[09:00] Marcos`) e assumiu atualizar os clientes depois da reunião (`[09:47] Marcos`, `[09:49] Marcos`).

## 3. Público-alvo e cenários de uso

### 3.1 Personas

| Persona | Quem é | O que precisa | Origem |
| --- | --- | --- | --- |
| Cliente B2B integrador | Atlas Comercial, MaxDistribuição, Nova Cargo: empresas que integram com a plataforma via API | Saber em menos de 10 s que um pedido mudou de status, sem polling | `[09:00] Marcos`, `[09:02] Marcos` |
| Usuário que representa o cliente | Usuário da plataforma, autenticado com o JWT do sistema, que cadastra e mantém os webhooks em nome de um cliente pela API (não há painel) | Cadastrar, editar, remover e listar webhooks; rotacionar a secret; consultar entregas | `[09:32] Marcos`, `[09:32] Larissa`, `[09:40] Larissa` |
| Desenvolvedor do lado do cliente | Quem implementa o endpoint que recebe as notificações | Validar a assinatura, deduplicar eventos repetidos, seguir a documentação do portal | `[09:19] Sofia`, `[09:25] Diego`, `[09:26] Marcos`, `[09:40] Marcos` |
| Administrador (role `ADMIN`) | Usuário interno com permissão de administrador | Reenviar eventos que falharam definitivamente, com registro de quem fez | `[09:18] Diego`, `[09:36] Sofia` |
| Operação / suporte | Time interno que investiga falhas de entrega | Evidência de cada falha (conteúdo, motivo, horário) para debug e reprocessamento | `[09:18] Diego` |

Observação: mexer na fila de entrega "não é coisa de operador" (`[09:36] Sofia`); por isso o reenvio é restrito a `ADMIN`, enquanto o restante da gestão de webhooks fica aberto a qualquer usuário autenticado nesta fase (`[09:36] Marcos`, `[09:37] Sofia`).

### 3.2 Cenários de uso

1. **Cadastrar um webhook.** Um usuário que representa a Nova Cargo cadastra pela API o endereço HTTPS que vai receber as notificações e escolhe os status de interesse, por exemplo só `SHIPPED` e `DELIVERED`. A plataforma gera a secret e a devolve na resposta (`[09:31] Marcos`, `[09:33] Marcos`).
2. **Receber a notificação de mudança de status.** Um pedido da Atlas passa para `SHIPPED`. Em menos de 10 segundos, o endpoint da Atlas recebe uma notificação com o pedido, o status anterior e o novo, sem precisar consultar a API (`[09:02] Marcos`, `[09:43] Diego`). Se quiser os itens, consulta o pedido depois (`[09:43] Diego`).
3. **Validar a assinatura.** O endpoint do cliente recalcula a assinatura HMAC com a secret do webhook e descarta qualquer chamada que não confira, garantindo que veio da plataforma e não foi adulterada (`[09:19] Sofia`, `[09:20] Sofia`).
4. **Lidar com evento repetido.** Por causa da garantia at-least-once, o cliente pode receber o mesmo evento duas vezes e descarta a repetição pelo identificador único do evento (`[09:24] Diego`, `[09:25] Diego`).
5. **Rotacionar a secret.** O cliente suspeita que a secret vazou em um log da aplicação dele, algo que já aconteceu com um cliente (`[09:22] Diego`). Ele pede uma nova secret pela API; a antiga continua valendo por 24 horas para dar tempo de migrar os sistemas, e depois deixa de valer (`[09:21] Sofia`).
6. **Consultar o histórico de entregas.** O cliente quer entender por que não recebeu uma notificação e consulta as últimas 100 entregas do webhook, com sucesso ou falha, conteúdo enviado, resposta e tempo de resposta (`[09:34] Marcos`).
7. **Endpoint fora do ar, retentativas, DLQ e reenvio.** O endpoint da MaxDistribuição fica fora por duas horas numa manutenção planejada, situação que já aconteceu com um cliente (`[09:16] Diego`). A plataforma tenta de novo com intervalos crescentes e entrega quando ele volta. Se ficasse fora por mais de ~15 horas, o evento iria para a fila de falhas definitivas (DLQ), com conteúdo, motivo e horário; um administrador reenviaria depois que o cliente se normalizasse, e o reenvio ficaria registrado com quem o fez (`[09:17] Diego`, `[09:17] Marcos`, `[09:18] Diego`, `[09:36] Sofia`).

## 4. Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta | Origem |
| --- | --- | --- | --- |
| Notificação percebida como "tempo real" | Tempo entre a mudança de status e a chegada da notificação ao endpoint do cliente, com o endpoint disponível | **< 10 s** | `[09:02] Marcos` |
| Atender os clientes que pediram a feature | Clientes solicitantes recebendo notificações em produção | **3 de 3** (Atlas Comercial, MaxDistribuição, Nova Cargo). *Proposta do autor* (meta derivada dos três clientes solicitantes, `[09:00] Marcos`) | `[09:00] Marcos` |
| Cumprir o prazo comercial da Atlas | Feature em produção, com a revisão de segurança concluída | Até o **fim de novembro** (relativo à reunião; prazo a confirmar com a Atlas, `[09:47] Marcos`) | `[09:45] Marcos`, `[09:46] Sofia`, `[09:47] Larissa`, `[09:47] Marcos` |
| Nenhuma mudança de status sem notificação | Mudanças de status confirmadas sem o evento correspondente registrado, para webhooks interessados no status | **0** | `[09:40] Bruno`, `[09:41] Diego` |
| Não perder eventos em indisponibilidades comuns do cliente | Janela coberta por retentativas automáticas antes de o evento ir para a DLQ | **~14 h 36 min** (o "quase 15 horas" da reunião), cobrindo manutenções como a de 2 h já vista | `[09:16] Diego`, `[09:17] Diego`, `[09:17] Marcos` |
| Substituir o polling dos clientes | Uso da consulta periódica de pedidos pelos três clientes | Sem meta numérica: a reunião não definiu baseline nem alvo. Proposta do autor: medir antes e depois da adoção | `[09:00] Marcos` |

Notas:

- O intervalo de 2 s em que a plataforma busca eventos novos é o **meio** para a meta de latência, não uma meta de produto: "Polling de 2 segundos atende o requisito de 'abaixo de 10 segundos' tranquilo" (`[09:09] Diego`, `[09:10] Marcos`).
- A meta de latência vale para o envio com o cliente disponível; um cliente que não responde entra no ciclo de retentativas (seção 7).
- Como medir a latência e o acúmulo de eventos pendentes com os dados que a feature já grava: [FDD §9.1](./FDD.md#91-métricas). A janela de retentativas é verificada pelo teste da agenda de retry ([FDD §13.1](./FDD.md#131-unitários-sem-http)) e a ausência de mudança de status sem evento, pelo teste de atomicidade ([FDD §13.3](./FDD.md#133-integração-com-pedidos)). A meta "3 de 3" é validada com os clientes (seção 12).

## 5. Escopo

### 5.1 Incluso

- Notificação ao cliente a cada mudança de status de pedido, só nos status que ele escolheu (`[09:00] Marcos`, `[09:33] Marcos`).
- Gestão de webhooks pela API: cadastrar, editar, remover, listar e rotacionar secret (`[09:21] Sofia`, `[09:31] Marcos`, `[09:33] Bruno`).
- Assinatura de cada notificação com secret exclusiva do webhook (`[09:20] Sofia`, `[09:21] Sofia`).
- Entrega at-least-once com identificador único por evento (`[09:24] Diego`, `[09:25] Diego`).
- Retentativas automáticas, DLQ e reenvio manual por administrador (`[09:15] Diego`, `[09:18] Diego`, `[09:36] Sofia`).
- Histórico das últimas 100 entregas por webhook (`[09:34] Marcos`).

### 5.2 Fora de escopo

| Item | Classificação | Motivo | Origem |
| --- | --- | --- | --- |
| Painel visual (dashboard) para o cliente ver os webhooks | **Descartado** nesta feature | "Não, agora não. Só endpoints." O painel é projeto separado do time de frontend | `[09:39] Marcos`, `[09:40] Larissa`, `[09:48] Larissa` |
| Alerta por e-mail quando o webhook do cliente falha repetidamente | **Adiado** | Fora desta fase; talvez na próxima, "depois que a gente medir o impacto" | `[09:37] Marcos`, `[09:37] Larissa`, `[09:38] Marcos`, `[09:48] Larissa` |
| Limite de taxa de envio por cliente (rate limiting) | **Adiado** | Não faz parte do escopo; observar e implementar se virar problema | `[09:38] Diego`, `[09:39] Diego`, `[09:39] Larissa`, `[09:48] Larissa` |
| Múltiplos processos de entrega em paralelo | **Adiado** | Escalar (partição por pedido ou lock) é "problema do futuro, não agora" | `[09:12] Diego`, `[09:13] Diego` |
| Garantia de ordem global entre pedidos | **Descartado** (não requerido) | Registrada como limitação conhecida; "Os clientes nunca pediram garantia de ordering global". A ordem por pedido está em PRD-NFR-13 | `[09:13] Larissa`, `[09:14] Marcos` |
| Entrega exactly-once | **Descartado** | Exigiria coordenação dos dois lados e é muito mais complexo; at-least-once com deduplicação é o padrão de mercado | `[09:25] Diego`, `[09:26] Larissa` |
| Itens do pedido no conteúdo da notificação | **Descartado** | Não inflar a notificação; quem quiser detalhes consulta o pedido | `[09:43] Diego`, `[09:44] Bruno` |
| Arquivamento de eventos entregues (~30 dias) | **Adiado** | "Fora do escopo dessa feature" | `[09:08] Diego` |
| Restringir a gestão de webhooks por perfil de usuário | **Adiado** | Nesta fase qualquer usuário autenticado gerencia; "Mais pra frente a gente pode endurecer" | `[09:36] Marcos`, `[09:37] Sofia` |
| Webhooks de entrada (cliente enviando eventos à plataforma) | **Descartado** | Os clientes "querem receber, não mandar" | `[09:02] Marcos`, `[09:03] Sofia` |

Alternativas técnicas descartadas (envio síncrono, Redis, triggers de banco, retry indefinido, entre outras) estão no [RFC](./RFC.md#5-alternativas-consideradas). A geração de evento na **criação** do pedido não foi discutida e não faz parte desta fase até decisão (seção 13).

## 6. Requisitos funcionais

A reunião não priorizou os requisitos entre si; todos compõem esta fase, como no resumo final (`[09:48] Larissa`). Por isso não há coluna de prioridade.

| ID | Requisito | Origem |
| --- | --- | --- |
| PRD-FR-01 | O sistema notifica o cliente, em cada webhook ativo que ele cadastrou, quando o status de um pedido dele muda. | `[09:00] Marcos`, `[09:02] Marcos`, `[09:21] Bruno` (estado ativo) |
| PRD-FR-02 | O usuário que representa o cliente pode cadastrar um webhook pela API, informando o endereço de destino, os status de interesse e o cliente a que o webhook pertence (o cliente não é deduzido do usuário logado). | `[09:31] Marcos`, `[09:32] Marcos`, `[09:32] Larissa` |
| PRD-FR-03 | A plataforma gera a secret do webhook e a devolve ao cliente na criação. | `[09:31] Marcos` |
| PRD-FR-04 | O usuário pode editar um webhook cadastrado. | `[09:33] Bruno` |
| PRD-FR-05 | O usuário pode remover um webhook. | `[09:33] Bruno` |
| PRD-FR-06 | O usuário pode listar os webhooks de um cliente. | `[09:33] Bruno` |
| PRD-FR-07 | O cliente escolhe, por webhook, quais status de pedido quer receber, e só é notificado desses status. | `[09:33] Bruno`, `[09:33] Marcos` |
| PRD-FR-08 | Cada notificação é assinada, para que o cliente valide que veio da plataforma e não foi adulterada; algoritmo e secret conforme PRD-NFR-08 e PRD-NFR-09. | `[09:19] Sofia`, `[09:20] Sofia`, `[09:21] Sofia` |
| PRD-FR-09 | O cliente pode pedir uma nova secret pela API; a anterior continua válida por um período de transição e depois deixa de valer (prazo em PRD-NFR-10). | `[09:21] Sofia`, `[09:22] Sofia` |
| PRD-FR-10 | Cada notificação traz um identificador único do evento, que permite ao cliente descartar repetições, e a identificação de qual webhook a originou. | `[09:25] Diego`, `[09:44] Sofia` |
| PRD-FR-11 | A notificação informa o pedido (identificador e número), o status anterior e o novo, o cliente, o valor total e o momento do evento, refletindo o pedido no instante da mudança; não inclui os itens. | `[09:43] Diego`, `[09:44] Bruno`, `[09:52] Larissa` |
| PRD-FR-12 | Se o endpoint do cliente não confirmar o recebimento, o sistema tenta de novo automaticamente, com intervalos crescentes (quantidade, intervalos e janela em PRD-NFR-05). | `[09:15] Diego`, `[09:17] Diego`, `[09:17] Larissa` |
| PRD-FR-13 | Esgotadas as retentativas, o evento fica guardado numa fila de falhas definitivas (DLQ) com o conteúdo, o motivo da falha e o horário. | `[09:15] Diego`, `[09:18] Diego` |
| PRD-FR-14 | Um administrador pode reenviar um evento da DLQ; o reenvio fica registrado com quem o executou. | `[09:18] Diego`, `[09:36] Sofia`, `[09:36] Larissa` |
| PRD-FR-15 | O cliente pode consultar o histórico das últimas 100 entregas de um webhook, com sucesso ou falha, conteúdo enviado, resposta recebida e tempo de resposta. | `[09:34] Marcos` |

Contratos, campos e formatos de cada requisito: [FDD](./FDD.md#6-contratos-públicos).

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| PRD-NFR-01 | **Latência:** a notificação chega ao endpoint do cliente em menos de 10 segundos após a mudança de status, com o endpoint disponível. A busca de eventos novos a cada 2 s é o meio escolhido para cumprir a meta, não um requisito à parte (seção 4; [ADR-002](./adrs/ADR-002-worker-separado-com-polling.md)). | `[09:02] Marcos`, `[09:09] Diego`, `[09:10] Larissa` |
| PRD-NFR-02 | **Atomicidade com a mudança de status:** se o status mudou, o evento está registrado; se o registro do evento falhar, a mudança de status não acontece. Falha ou lentidão do cliente nunca desfaz uma mudança de status. | `[09:04] Bruno`, `[09:06] Diego`, `[09:40] Bruno`, `[09:41] Diego` |
| PRD-NFR-03 | **Isolamento:** a entrega das notificações não pode deixar mais lenta nem travar a mudança de status de outros pedidos, e roda em processo separado da API, de modo que um reinício da API não interrompe as entregas. | `[09:04] Bruno`, `[09:11] Diego` |
| PRD-NFR-04 | **Garantia at-least-once:** cada evento é enviado até ter o envio confirmado ou até se esgotarem as retentativas, quando vai para a DLQ (PRD-FR-13); o mesmo evento pode chegar mais de uma vez e o cliente deduplica pelo identificador do evento. | `[09:24] Diego`, `[09:25] Diego`, `[09:26] Larissa` |
| PRD-NFR-05 | **Retentativas:** depois do envio inicial, até 5 retentativas com intervalos de 1 min, 5 min, 30 min, 2 h e 12 h, somando ~14 h 36 min. A reunião fala em "5 tentativas" (`[09:17] Larissa`, `[09:48] Larissa`); a leitura "1 envio + 5 retentativas" é interpretação do autor a partir da soma dos intervalos ("quase 15 horas", `[09:17] Diego`), pendente de revisão, e está explicada no [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md). | `[09:15] Diego`, `[09:17] Diego`, `[09:17] Larissa` |
| PRD-NFR-06 | **Timeout de envio:** o cliente tem 10 segundos para responder; acima disso, a tentativa conta como falha e entra nas retentativas. | `[09:42] Diego`, `[09:42] Sofia` |
| PRD-NFR-07 | **Limite de tamanho:** a notificação tem no máximo 64 KB; acima disso não é enviada (erro, sem truncar). | `[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa` |
| PRD-NFR-08 | **Assinatura:** HMAC-SHA256 sobre o corpo da notificação. | `[09:20] Sofia`, `[09:22] Sofia` |
| PRD-NFR-09 | **Secret por endpoint:** cada webhook tem secret própria, nunca uma secret global da plataforma, para que um vazamento não comprometa os demais. | `[09:21] Sofia` |
| PRD-NFR-10 | **Rotação:** após a rotação, a secret anterior continua válida por 24 horas. | `[09:21] Sofia`, `[09:22] Sofia` |
| PRD-NFR-11 | **HTTPS obrigatório:** endereço que não seja HTTPS é recusado no cadastro com erro de validação. | `[09:23] Sofia` |
| PRD-NFR-12 | **Controle de acesso:** reenviar eventos da DLQ exige perfil de administrador e gera registro de auditoria; as demais operações exigem apenas usuário autenticado, nesta fase. | `[09:36] Sofia`, `[09:36] Larissa`, `[09:37] Sofia` |
| PRD-NFR-13 | **Ordem:** eventos de um mesmo pedido saem na ordem em que ocorreram, enquanto houver um único processo de entrega; não há garantia de ordem global. Limitação conhecida. Durante retentativas, eventos posteriores do mesmo pedido podem chegar antes; em aberto (RFC Q12). | `[09:12] Diego`, `[09:13] Larissa`, `[09:14] Marcos`, `[09:15] Diego` |
| PRD-NFR-14 | **Sem infraestrutura nova:** nenhuma infraestrutura nova (ex.: Redis); a feature usa o MySQL e a stack existentes. O processo de entrega é um processo novo da mesma aplicação, no mesmo banco ([ADR-002](./adrs/ADR-002-worker-separado-com-polling.md)). | `[09:07] Larissa`, `[09:07] Diego`, `[09:11] Diego` |

## 8. Decisões e trade-offs principais

| Decisão | Trade-off aceito | ADR |
| --- | --- | --- |
| Registrar o evento na mesma transação da mudança de status (outbox no MySQL) | Uma falha ao registrar o evento impede a mudança de status; em troca, nenhuma mudança fica sem notificação e nada de infraestrutura nova | [ADR-001](./adrs/ADR-001-outbox-transacional-no-mysql.md) |
| Entrega por um processo separado que busca eventos a cada 2 s | Até 2 s de espera antes do envio e um processo a mais para operar; ordem garantida só por pedido e com um único processo, e durante retentativas eventos posteriores do mesmo pedido podem chegar antes (em aberto, RFC Q12) | [ADR-002](./adrs/ADR-002-worker-separado-com-polling.md) |
| Retentativas por ~15 h e depois DLQ com reenvio manual | Cliente fora por mais de ~15 h depende de reenvio por um administrador; sem alerta automático nesta fase | [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| Assinatura HMAC-SHA256 com secret por endpoint e rotação com 24 h | O cliente precisa implementar a validação; a plataforma precisa guardar a secret de forma recuperável | [ADR-004](./adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) |
| Garantia at-least-once com identificador único por evento | A deduplicação fica com o cliente; exactly-once foi descartado pela complexidade | [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Reuso dos padrões existentes do projeto | Nenhuma ferramenta nova; a feature herda as limitações atuais (por exemplo, o modelo de permissões) | [ADR-006](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| Conteúdo enxuto, fixado no momento da mudança, e filtro por status no registro do evento | O cliente consulta o pedido para ver itens; mudar os status de interesse não tem efeito retroativo; a mudança de status fica um pouco mais pesada | [ADR-007](./adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md) |

## 9. Dependências

### 9.1 Internas

| Dependência | Por que | Origem |
| --- | --- | --- |
| Mudança de status de pedidos (`OrderService.changeStatus` em `src/modules/orders/order.service.ts`) | Ponto onde o evento nasce, dentro da transação existente | `[09:40] Bruno`, `[09:41] Bruno` |
| Máquina de estados de pedidos (`src/modules/orders/order.status.ts`) | Define os status que o cliente pode escolher | `[09:12] Larissa`, `[09:33] Marcos` |
| Banco MySQL existente (`prisma/schema.prisma`) | Guarda configuração, eventos, DLQ e histórico, sem infraestrutura nova | `[09:07] Diego`, `[09:11] Bruno` |
| Autenticação existente e perfil `ADMIN` (`src/middlewares/auth.middleware.ts`) | Toda a gestão é autenticada; o reenvio exige administrador | `[09:32] Marcos`, `[09:36] Larissa` |
| Cadastro de clientes (`Customer` em `prisma/schema.prisma`) | Cada webhook pertence a um cliente | `[09:21] Bruno`, `[09:32] Larissa` |

### 9.2 Externas e de pessoas

| Dependência | Responsável | Origem |
| --- | --- | --- |
| Revisão de segurança de pelo menos 2 dias úteis antes do deploy, com foco em HMAC e geração de secret | Sofia | `[09:46] Sofia`, `[09:49] Sofia` |
| Sessão de revisão do design antes de começar a codar | Larissa, com Bruno e Diego | `[09:50] Larissa` |
| Documentação de integração no portal de desenvolvedor, com destaque para a garantia at-least-once e a deduplicação | Marcos | `[09:26] Marcos`, `[09:40] Marcos` |
| Confirmação do prazo com a Atlas e atualização dos clientes | Marcos | `[09:47] Marcos`, `[09:49] Marcos` |
| Endpoints dos clientes: HTTPS, resposta em até 10 s, validação da assinatura e deduplicação | Times técnicos dos três clientes | `[09:23] Sofia`, `[09:42] Diego`, `[09:20] Sofia`, `[09:25] Diego` |

## 10. Riscos e mitigação

Probabilidade e impacto são **avaliação qualitativa do autor** (Alta / Média / Baixa); a reunião não os atribuiu. Riscos e mitigações vêm da reunião ou do código, conforme a coluna Origem. Riscos técnicos de operação estão no [FDD](./FDD.md#15-riscos-e-mitigação).

| Risco | Probabilidade | Impacto | Mitigação | Origem |
| --- | --- | --- | --- | --- |
| Cliente não deduplica e processa o mesmo evento duas vezes | Média | Médio | Identificador único por evento; documentação destacada no portal | `[09:24] Diego`, `[09:25] Sofia`, `[09:26] Marcos` |
| Endpoint do cliente fora por mais de ~15 h: o evento vai para a DLQ e o cliente não é avisado (e-mail adiado) | Baixa | Médio | DLQ com reenvio por administrador; histórico de entregas para o cliente diagnosticar; janela aceita pelo produto | `[09:16] Diego`, `[09:17] Marcos`, `[09:18] Diego`, `[09:37] Larissa` |
| Processo de entrega parado ou lento: notificações atrasam além de 10 s | Média | Alto | Processo separado da API; eventos ficam registrados e saem quando ele volta; busca em lotes pequenos com índices; acompanhamento do acúmulo de pendentes ([FDD](./FDD.md#9-observabilidade)) | `[09:07] Bruno`, `[09:08] Diego`, `[09:11] Diego` |
| Prazo: a Atlas quer a feature para o fim de novembro (`[09:45] Marcos`); na abertura, Marcos relatou que a Atlas pode migrar para um concorrente se a entrega não sair até o fim do trimestre (`[09:00] Marcos`) | Média | Alto | Escopo enxuto (itens adiados na seção 5.2); estimativa de três sprints já com a revisão de segurança; Marcos confirma o prazo com a Atlas | `[09:00] Marcos`, `[09:45] Marcos`, `[09:47] Larissa`, `[09:47] Marcos` |
| Não há vínculo entre usuário e cliente no código: qualquer usuário autenticado gerencia webhooks e vê o histórico de qualquer cliente | Alta | Médio | Aceito "por enquanto"; restrição por perfil adiada | `prisma/schema.prisma` (`User` sem `customerId`), `[09:32] Marcos`, `[09:37] Sofia` |
| Vazamento de secret (em log ou em repouso no banco): a assinatura exige guardar a secret de forma recuperável, e a proteção em repouso não foi discutida | Média | Alto | Secret por endpoint limita o alcance; rotação com 24 h; revisão de segurança antes do deploy | `[09:21] Sofia`, `[09:22] Diego`, `[09:46] Sofia` |
| Retentativas reordenam eventos do mesmo pedido: eventos posteriores podem chegar antes do que está em retentativa | Média | Médio | Limitação documentada; a notificação traz o status anterior e o novo; regra em aberto (RFC Q12); detalhe no [FDD](./FDD.md#15-riscos-e-mitigação) | `[09:12] Diego`, `[09:15] Diego` |
| Rajada de eventos sobrecarrega o endpoint do cliente (ex.: 50 pedidos mudando em um minuto) | Média | Baixo | Sem rate limiting nesta fase; observar o volume e decidir depois | `[09:38] Diego`, `[09:39] Larissa` |

## 11. Critérios de aceitação

1. **(PRD-FR-02, FR-03, NFR-11)** Dado um usuário autenticado, quando ele cadastra um webhook com endereço HTTPS e uma lista de status, então o webhook é criado e a resposta traz a secret gerada pela plataforma; quando o endereço não é HTTPS, o cadastro é recusado com erro de validação.
2. **(PRD-FR-04, FR-05, FR-06)** Dado um webhook cadastrado, o usuário consegue editá-lo, listá-lo entre os webhooks do cliente e removê-lo; depois de removido, o webhook não recebe notificações de mudanças de status posteriores à remoção (o destino das notificações já pendentes está em aberto, RFC Q11).
3. **(PRD-FR-01, FR-07, NFR-01)** Dado um webhook interessado em `SHIPPED`, quando um pedido do cliente passa para `SHIPPED` e o endpoint está disponível, então a notificação chega em menos de 10 segundos.
4. **(PRD-FR-07)** Dado um webhook interessado só em `SHIPPED` e `DELIVERED`, quando um pedido passa para `PAID`, então esse webhook não é notificado.
5. **(PRD-FR-08, NFR-08, NFR-09)** Dada uma notificação recebida, quando o cliente recalcula a assinatura HMAC-SHA256 do corpo com a secret do seu webhook, então ela confere; com a secret de outro webhook, não confere.
6. **(PRD-FR-09, NFR-10)** Dada uma rotação de secret, então a nova secret é devolvida ao cliente e a secret anterior continua aceita por 24 horas (`[09:21] Sofia`); passadas as 24 horas, a anterior deixa de valer. O mecanismo de assinatura durante esse período está em aberto (RFC Q8).
7. **(PRD-FR-10, FR-11, NFR-04)** Dada uma notificação, então ela traz o identificador único do evento, a identificação do webhook, o pedido, o status anterior e o novo, o cliente e o valor total, sem os itens; em cada retentativa do mesmo evento, o identificador é o mesmo (no reenvio manual da DLQ, ver RFC Q10).
8. **(PRD-NFR-02)** Dada uma falha ao registrar o evento, quando o status de um pedido é alterado, então a mudança de status não é confirmada; dado um endpoint do cliente fora do ar, a mudança de status é confirmada normalmente.
9. **(PRD-FR-12, NFR-05, NFR-06)** Dado um endpoint que não responde em 10 segundos ou responde com falha, então o sistema retenta após 1 min, 5 min, 30 min, 2 h e 12 h, e para de tentar assim que uma entrega for bem-sucedida.
10. **(PRD-FR-13)** Dado um evento que falhou em todas as tentativas, então ele aparece na DLQ com o conteúdo, o motivo da falha e o horário.
11. **(PRD-FR-14, NFR-12)** Dado um evento na DLQ, quando um administrador pede o reenvio, então o evento volta a ser entregue e o registro mostra quem fez o reenvio; quando um usuário sem perfil de administrador tenta, o pedido é negado.
12. **(PRD-FR-15)** Dado um webhook com entregas, quando o cliente consulta o histórico, então recebe no máximo as 100 entregas mais recentes, cada uma com sucesso ou falha, conteúdo, resposta e tempo de resposta.
13. **(PRD-NFR-07)** Dado um evento cuja notificação passaria de 64 KB, então ela não é enviada nem truncada, e a falha fica registrada.
14. **(Dependências)** A revisão de segurança da Sofia está concluída antes do deploy, com pelo menos 2 dias úteis reservados (`[09:46] Sofia`).

Os critérios técnicos correspondentes estão no [FDD](./FDD.md#14-critérios-de-aceite-técnicos).

## 12. Estratégia de testes e validação

- **Testes de aceitação automatizados.** Os critérios 1 a 13 da seção 11 viram testes ponta a ponta (o 14 é de processo), que já estão na estimativa do time (`[09:46] Larissa`). A estratégia técnica (unitários, integração da API, integração com pedidos e processo de entrega) segue o padrão de testes do projeto e está no [FDD](./FDD.md#13-estratégia-de-testes).
- **Revisão de segurança.** Pelo menos 2 dias úteis antes do deploy, com foco em HMAC e geração de secret (`[09:46] Sofia`, `[09:49] Sofia`). É condição para liberar.
- **Revisão do design.** Sessão com Bruno e Diego antes de começar a codar (`[09:50] Larissa`).
- **Validação com os clientes solicitantes.** *Proposta do autor:* antes de considerar a meta "3 de 3" atingida, cada cliente (Atlas Comercial, MaxDistribuição, Nova Cargo, `[09:00] Marcos`) cadastra seu webhook, recebe notificações de mudanças reais, valida a assinatura e confirma que trata eventos repetidos, seguindo a documentação do portal (`[09:26] Marcos`, `[09:40] Marcos`). A comunicação com os clientes fica com Marcos (`[09:47] Marcos`, `[09:49] Marcos`).
- **Verificação das metas.** *Proposta do autor:* a latência (< 10 s) é conferida pelos dados de entrega que a feature já registra (histórico de entregas, `[09:34] Marcos`), sem ferramenta nova ([FDD §9.1](./FDD.md#91-métricas)); a janela de retentativas, pelo teste da agenda de retry ([FDD §13.1](./FDD.md#131-unitários-sem-http)).

## 13. Questões em aberto

A lista completa, com origem e responsável, está no [RFC](./RFC.md#6-questões-em-aberto). As que afetam o produto:

- **Evento na criação do pedido:** não foi discutido se o cliente deve ser notificado quando um pedido é criado; decisão de produto pendente (RFC Q7).
- **Como o cliente é indicado no cadastro:** no corpo ou no caminho da chamada (`[09:32] Larissa`; RFC Q6). Não muda o comportamento para o cliente.
- **Assinatura durante as 24 h de rotação:** qual secret assina nesse período fica para a revisão de segurança (RFC Q8).
- **O que conta como falha e notificações acima de 64 KB:** quais respostas do cliente contam como falha e se a notificação acima de 64 KB vai direto para a DLQ; os critérios 9 e 13 da seção 11 dependem disso (RFC Q9).
- **Ordem durante retentativas:** se a retentativa de um evento segura os eventos seguintes do mesmo pedido; sem essa regra, eventos posteriores do mesmo pedido podem chegar antes (RFC Q12; PRD-NFR-13).
- **Reenvio manual e webhooks removidos:** se o reenvio da DLQ mantém o identificador original do evento (RFC Q10) e o que acontece com notificações pendentes de um webhook editado ou removido (RFC Q11).
- **Adiados para fases futuras:** rate limiting, alerta por e-mail, múltiplos workers, arquivamento e restrição de permissões (RFC Q1 a Q5; seção 5.2).

## 14. Referências

- [RFC: Sistema de Webhooks de Notificação de Pedidos](./RFC.md)
- [FDD — Sistema de Webhooks de Notificação de Pedidos](./FDD.md)
- [ADR-001: Outbox transacional no MySQL](./adrs/ADR-001-outbox-transacional-no-mysql.md)
- [ADR-002: Worker em processo separado com polling de 2 segundos](./adrs/ADR-002-worker-separado-com-polling.md)
- [ADR-003: Retry com backoff exponencial e DLQ em tabela separada](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-004: Assinatura HMAC-SHA256 com secret por endpoint](./adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: Entrega at-least-once com X-Event-Id para deduplicação no cliente](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões existentes do projeto no módulo de webhooks](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Payload renderizado na inserção (snapshot) e filtro de eventos na inserção da outbox](./adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md)
- [Tracker de rastreabilidade](./TRACKER.md)
- [Transcrição da reunião](../TRANSCRICAO.md)
