# ADR-001: Outbox transacional no MySQL

## Status

Aceito — fechado em `[09:08] Larissa` ("Tá decidido então: outbox em MySQL"); a inserção dentro da transação foi reafirmada em `[09:40] Bruno` e `[09:41] Diego`, e confirmada no resumo final `[09:48] Larissa`.

- **Data:** 2026-12-20 (registro). Decisão tomada na reunião técnica de quinta-feira, 09:00–09:53.
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos).
- **Relacionados:** [ADR-002](./ADR-002-worker-separado-com-polling.md), [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md), [ADR-007](./ADR-007-payload-snapshot-com-filtro-na-insercao.md)

## Contexto

Três clientes B2B pediram para ser notificados quando o status dos seus pedidos muda; hoje eles fazem polling em `GET /orders` (`[09:00] Marcos`). A primeira pergunta da reunião foi se o disparo seria síncrono no service de orders ou via algum tipo de fila/outbox (`[09:03] Larissa`).

Forças em jogo:

- **A transação de mudança de status já é pesada.** Ela atualiza `orders`, insere em `order_status_history` e ajusta `stock_quantity` (`[09:04] Bruno`). No código, isso é `OrderService.changeStatus` em `src/modules/orders/order.service.ts`, que executa tudo dentro de `this.prisma.$transaction(async (tx) => ...)`: `tx.order.update`, `tx.orderStatusHistory.create` e, conforme a transição, `debitStock`/`replenishStock` (regras em `src/modules/orders/order.status.ts`). Uma chamada HTTP no meio disso faria um cliente lento travar mudanças de status de outros pedidos (`[09:04] Bruno`).
- **Falha do cliente não pode desfazer a mudança de status.** "Se o cliente tiver fora do ar, o que a gente faz, dá rollback na mudança de status? Não dá." (`[09:04] Bruno`).
- **Não pode existir status alterado sem evento.** Se a transação commitou, o evento tem de estar registrado; se deu rollback, o evento some junto (`[09:06] Diego`, `[09:40] Bruno`).
- **Time pequeno, sem apetite para infraestrutura nova** (`[09:07] Diego`). O ambiente do projeto sobe apenas o MySQL (`docker-compose.yml`).
- **Volume da tabela.** A preocupação com o worker ficar lento com eventos acumulados (`[09:07] Bruno`) foi respondida com indexação da tabela e leitura apenas dos pendentes em batch pequeno (`[09:08] Diego`).

## Decisão

Adotamos o padrão **outbox no MySQL existente**:

- Quando o status de um pedido muda, gravamos o evento numa tabela de outbox (`webhook_outbox`) **dentro da mesma transação Prisma** de `changeStatus` que atualiza `orders` e `order_status_history` (`[09:06] Diego`, `[09:40] Bruno`).
- Se a inserção na outbox falhar, a transação inteira faz rollback: o status não muda sem evento (`[09:40] Bruno`, `[09:41] Diego`).
- A chamada HTTP ao cliente sai da transação e passa a ser responsabilidade de um worker separado ([ADR-002](./ADR-002-worker-separado-com-polling.md)).
- A tabela registra o estado de cada evento (pendente, processando, falhou, entregue) e é indexada para a leitura dos pendentes pelo worker (`[09:08] Diego`); o modelo detalhado fica para a especificação.
- O ponto de inserção é a função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o client da transação corrente ([ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md)).

Fica fora desta decisão o arquivamento de linhas entregues ("a gente arquiva depois de 30 dias ou assim, fora do escopo dessa feature", `[09:08] Diego`).

## Alternativas Consideradas

1. **Disparo HTTP síncrono dentro do service de orders.** Descartada: aumenta uma transação que já é pesada, um cliente lento bloqueia mudanças de status de outros pedidos, e não existe resposta aceitável para cliente fora do ar, já que não se pode desfazer a mudança de status (`[09:04] Bruno`). Diego encerrou o ponto: "Síncrono está fora de questão" (`[09:06] Diego`).
2. **Redis Streams / Redis Cluster como fila.** Descartada: exigiria subir infraestrutura nova para um time pequeno, o que Diego classificou como overengineering (`[09:07] Larissa`, `[09:07] Diego`).
3. **Gravar o evento fora da transação de `changeStatus`** (por exemplo, depois do commit). Descartada: "Se ficar fora da transação, perde a garantia toda" (`[09:41] Diego`); abriria a possibilidade de status alterado sem evento, que a reunião tratou como inaceitável (`[09:40] Bruno`).

## Consequências

### Positivas

- Atomicidade entre mudança de status e registro do evento, sem coordenação distribuída: commit e rollback valem para os dois (`[09:06] Diego`).
- Indisponibilidade ou lentidão do cliente não afeta a transação de pedidos (`[09:04] Bruno`).
- Nenhuma infraestrutura nova: reaproveita o MySQL e o Prisma já usados pelo projeto (`[09:07] Diego`).
- A tabela serve também como registro do que foi emitido, base para retry e DLQ ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)).

### Negativas

- A transação de `changeStatus` ganha mais uma escrita (e o trabalho de montar o evento, ver [ADR-007](./ADR-007-payload-snapshot-com-filtro-na-insercao.md)); um erro na outbox passa a impedir a mudança de status.
- O módulo de pedidos passa a depender do módulo de webhooks no ponto de escrita.
- A tabela cresce continuamente; o arquivamento ficou fora do escopo (`[09:08] Diego`).
- A entrega deixa de ser imediata e passa a depender do ciclo do worker ([ADR-002](./ADR-002-worker-separado-com-polling.md)), e o desacoplamento leva à semântica at-least-once ([ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md)).
- A reunião não definiu se a criação de um pedido gera evento. Hoje o pedido nasce em `PENDING` pelo método `create()` de `OrderService`, sem passar por `changeStatus`; a decisão cobre apenas as mudanças de status feitas por `changeStatus`.

### Trade-off

Trocamos latência e uma escrita a mais na transação de pedidos por consistência garantida entre status e evento, sem infraestrutura nova. Para um time pequeno e um requisito de "abaixo de 10 segundos" (`[09:02] Marcos`), consistência e simplicidade operacional valem mais do que a entrega imediata que um disparo síncrono ou um broker dedicado ofereceriam.

## Referências

- Transcrição: `[09:00] Marcos`, `[09:03] Larissa`, `[09:04] Bruno`, `[09:06] Diego`, `[09:07] Larissa`, `[09:07] Diego`, `[09:07] Bruno`, `[09:08] Diego`, `[09:08] Larissa`, `[09:40] Bruno`, `[09:41] Diego`, `[09:48] Larissa`
- Código: `src/modules/orders/order.service.ts` (`OrderService.changeStatus`, `create`), `src/modules/orders/order.status.ts`, `docker-compose.yml`
