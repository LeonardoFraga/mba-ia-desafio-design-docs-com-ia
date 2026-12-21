# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Autor | Leonardo Fraga |
| Data | 2026-12-20 |
| Status | Em revisão |
| Revisores | Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança), Marcos (Produto) |
| Documentos relacionados | [PRD](./PRD.md), [RFC](./RFC.md), [ADR-001](./adrs/ADR-001-outbox-transacional-no-mysql.md) a [ADR-007](./adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md) |

**Convenções deste documento**

- Cada número, header, campo e código de erro tem origem citada: uma fala da reunião técnica no formato `[hh:mm] Nome` ou um arquivo do código (`src/...`, `prisma/...`).
- O que a reunião não definiu e este documento precisa definir para ser implementável vem marcado como **[Proposta do autor — pendente de revisão]**. Essas propostas escolhem a opção mais simples e não são decisões do time até a revisão.
- Nomes de campos: o payload enviado ao cliente usa `snake_case`, como especificado em `[09:43] Diego`; os contratos REST da API seguem o `camelCase` dos módulos existentes (por exemplo `customerId`, `toStatus` em `src/modules/orders/order.schemas.ts`).

---

## 1. Contexto e motivação técnica

O problema de negócio e o público estão no [PRD](./PRD.md); a proposta de arquitetura, as alternativas e as questões em aberto estão no [RFC](./RFC.md). Este documento detalha **como construir**.

O ponto técnico central: a mudança de status de pedido acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de `this.prisma.$transaction(async (tx) => ...)`, que já atualiza `orders`, insere em `order_status_history` e ajusta estoque (`[09:04] Bruno`). A notificação não pode ser síncrona nessa transação (`[09:04] Bruno`, `[09:06] Diego`) e não pode existir status alterado sem evento (`[09:40] Bruno`, `[09:41] Diego`). Por isso a feature é composta por:

1. uma **outbox** no MySQL escrita dentro da transação de `changeStatus` ([ADR-001](./adrs/ADR-001-outbox-transacional-no-mysql.md));
2. um **worker em processo separado** que faz polling da outbox e envia os webhooks ([ADR-002](./adrs/ADR-002-worker-separado-com-polling.md));
3. **retry com backoff e DLQ** ([ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md));
4. **assinatura HMAC-SHA256** com secret por endpoint ([ADR-004](./adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md));
5. **entrega at-least-once** com `X-Event-Id` ([ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md));
6. um **novo módulo `webhooks`** dentro de `src/modules/`, com a mesma estrutura de `src/modules/orders/` (controller, service, repository, routes, schemas), que reaproveita os padrões do projeto (`[09:27] Bruno`, [ADR-006](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md));
7. **payload snapshot** e **filtro de eventos na inserção** ([ADR-007](./adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md)).

---

## 2. Objetivos técnicos

| # | Objetivo | Meta verificável | Origem |
| --- | --- | --- | --- |
| OT-01 | Latência entre o commit da mudança de status e o primeiro envio | < 10 s com o endpoint do cliente disponível e o worker sem backlog | `[09:02] Marcos` |
| OT-02 | Intervalo de polling do worker | 2 s entre ciclos; latência mínima de até 2 s no pior caso, aceita | `[09:09] Diego`, `[09:10] Larissa` |
| OT-03 | Atomicidade status × evento | 0 mudanças de status commitadas sem a linha de outbox correspondente (para endpoints interessados); falha na outbox faz rollback da mudança | `[09:40] Bruno`, `[09:41] Diego` |
| OT-04 | Timeout por chamada HTTP | 10 s; estouro conta como falha e agenda retry | `[09:42] Diego` |
| OT-05 | Política de retry | 1 envio inicial + até 5 retentativas, intervalos 1 min / 5 min / 30 min / 2 h / 12 h (14 h 36 min somados) | `[09:17] Diego`, `[09:17] Larissa`; contagem em [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| OT-06 | Limite de payload | Corpo serializado ≤ 64 KB; acima disso não envia (erro, sem truncar) | `[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa` |
| OT-07 | Grace period da secret | Secret anterior continua válida por 24 h após a rotação | `[09:21] Sofia` |
| OT-08 | Ordem por pedido | Eventos de um mesmo `order_id` processados em ordem de `createdAt` da outbox, com um único worker | `[09:12] Diego`, `[09:13] Larissa` |
| OT-09 | Infraestrutura | Nenhuma infraestrutura nova (só MySQL existente) e nenhuma dependência npm nova | `[09:07] Diego`, `[09:29] Bruno`, `[09:30] Larissa` (reuso máximo), `package.json` |
| OT-10 | Histórico de entregas | Consulta devolve as últimas 100 entregas de um webhook | `[09:34] Marcos` |

---

## 3. Escopo e exclusões

### 3.1 Incluso

- Modelos e migration para cadastro de webhooks, outbox, DLQ e histórico de entregas (seção 4).
- `publishWebhookEvent(tx, order, fromStatus, toStatus)` chamada dentro de `changeStatus` (`[09:41] Bruno`).
- Worker: um novo entry-point do worker, no mesmo molde de `src/server.ts`, executado por um script `npm run worker` (`[09:11] Larissa`), e o processador do worker, dentro do novo módulo `webhooks` (`[09:28] Bruno`).
- Endpoints: cadastrar, listar, editar, remover webhook (`[09:31] Marcos`, `[09:33] Bruno`); rotacionar secret (`[09:21] Sofia`); histórico de entregas (`[09:34] Marcos`); replay ADMIN da DLQ (`[09:18] Diego`, `[09:35] Diego`).
- Assinatura HMAC-SHA256, headers de saída, HTTPS obrigatório, limite de 64 KB.
- Logs Pino, métricas derivadas das tabelas, correlação por `X-Event-Id` (seção 9).

### 3.2 Descartados na reunião (não implementar)

Motivos completos nos ADRs e no [RFC](./RFC.md), seção 5 (Alternativas consideradas).

- Envio HTTP síncrono dentro de `changeStatus` — `[09:04] Bruno`, `[09:06] Diego`; [ADR-001](./adrs/ADR-001-outbox-transacional-no-mysql.md).
- Redis Streams / Redis Cluster — `[09:07] Larissa`, `[09:07] Diego`; [ADR-001](./adrs/ADR-001-outbox-transacional-no-mysql.md).
- Trigger de banco / NOTIFY-LISTEN — `[09:09] Bruno`, `[09:09] Diego`; [ADR-002](./adrs/ADR-002-worker-separado-com-polling.md).
- Worker no processo da API ou com o PrismaClient da API — `[09:11] Diego`, `[09:30] Bruno`; [ADR-002](./adrs/ADR-002-worker-separado-com-polling.md).
- Retry indefinido; só 3 tentativas — `[09:15] Diego`, `[09:16] Diego`; [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md).
- DLQ como flag "failed" na outbox — `[09:17] Larissa`, `[09:18] Diego`; [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md). O estado `FAILED` da outbox (`[09:08] Diego`) permanece; o descartado foi usar a flag no lugar da tabela separada `webhook_dead_letter` (`[09:18] Diego`).
- Secret global da plataforma — `[09:21] Sofia`; [ADR-004](./adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md).
- URL `http://`; truncar payload acima do limite — `[09:23] Sofia`, `[09:24] Larissa`.
- Exactly-once — `[09:25] Diego`; [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).
- `customer_id` vindo do JWT — `[09:32] Bruno`, `[09:32] Larissa`; RFC, questão Q6.
- Injetar repository inteiro no `OrderService`; ID auto-incremental — `[09:41] Diego`, `[09:51] Larissa`; [ADR-006](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md).
- Filtro de eventos no envio; `items` no payload; renderizar o payload no envio — `[09:34] Bruno`, `[09:43] Diego`, `[09:52] Larissa`; [ADR-007](./adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md).
- Dashboard/painel visual — `[09:40] Larissa` (projeto separado do frontend).
- Webhooks de entrada — a feature é só de saída (`[09:02] Marcos`, `[09:03] Sofia`).

### 3.3 Adiados (fases futuras, fora deste escopo)

Detalhes no [RFC](./RFC.md), seção 6 (Questões em aberto).

- E-mail ao cliente quando o webhook falha repetidamente — `[09:37] Larissa`, `[09:48] Larissa`.
- Rate limiting de envio por cliente ("observar e decidir depois") — `[09:39] Diego`, `[09:39] Larissa`.
- Múltiplos workers — `[09:13] Diego`.
- Arquivamento de linhas entregues — `[09:08] Diego`.
- Endurecer permissões do CRUD — `[09:37] Sofia`.

### 3.4 Tarefas paralelas (fora deste código)

- Documentação de integração no portal de desenvolvedor, assumida por Marcos: semântica at-least-once e deduplicação (`[09:26] Marcos`) e como integrar via API (`[09:40] Marcos`). Incluir nela a verificação do HMAC: **[Proposta do autor — pendente de revisão]**.
- Revisão de segurança de pelo menos 2 dias úteis antes do deploy — `[09:46] Sofia`.

### 3.5 Não discutido (não implementar sem decisão)

- Evento na **criação** do pedido (`PENDING`): `create()` em `src/modules/orders/order.service.ts` não passa por `changeStatus`; questão em aberto do RFC.
- Endpoint para **listar** a DLQ, endpoint de teste/ping de webhook, outros `event_type` além de `order.status_changed`: não discutidos. Para a DLQ, a reunião definiu só a tabela e o replay manual (`[09:18] Diego`); para o payload, só o `event_type` `order.status_changed` (`[09:43] Diego`). Listagem da DLQ e ping não foram mencionados.

---

## 4. Modelo de dados

Convenções seguidas, conferidas em `prisma/schema.prisma`: models em PascalCase com campos em camelCase (as colunas no MySQL ficam em camelCase, sem `@map` por campo, como em `prisma/migrations/20260519182739_init/migration.sql`); tabelas com `@@map` em snake_case; `id String @id @default(uuid()) @db.Char(36)`; FKs `@db.Char(36)` com `@@index` explícito; `createdAt DateTime @default(now())` e `updatedAt DateTime @updatedAt`; enums em maiúsculas (como `OrderStatus`).

### 4.1 Decisões de modelagem

| Ponto | Escolha | Origem / marcação |
| --- | --- | --- |
| Nome da outbox | `webhook_outbox` | `[09:06] Diego` |
| Nome da DLQ | `webhook_dead_letter` | `[09:18] Diego` |
| Estados da outbox | `PENDING`, `PROCESSING`, `FAILED`, `DELIVERED` (pendente, processando, falhou, entregue) | `[09:08] Diego` |
| Índices da outbox | `status` e `createdAt` | `[09:08] Diego` |
| IDs | UUID | `[09:51] Larissa` |
| Tabela de configuração | `webhooks` com url, secret, customer, estado ativo e lista de status | campos: `[09:21] Bruno`, `[09:21] Sofia`, `[09:33] Marcos`; nome: **[Proposta do autor — pendente de revisão]** |
| Histórico de entregas | tabela `webhook_deliveries`, uma linha por tentativa HTTP efetivamente feita; evento recusado antes do envio (payload acima de 64 KB) não gera linha (onde cada código é gravado: 7.3) | campos: `[09:34] Marcos`; nome e granularidade: **[Proposta do autor — pendente de revisão]** |
| Granularidade da outbox | **uma linha por (mudança de status × webhook interessado)**. Retry, timeout e DLQ são por destino, e um customer pode ter vários webhooks (`[09:44] Sofia`) com secrets diferentes; uma linha por destino mantém um único status, contador e agendamento por linha | **[Proposta do autor — pendente de revisão]** |
| `X-Event-Id` | é o `id` da linha da outbox, gerado na inserção e repetido no campo `event_id` do payload; estável em retries e no replay | `[09:25] Diego`; reuso no replay: **[Proposta do autor — pendente de revisão]** |
| Significado de `FAILED` | retentativas esgotadas (ou payload acima de 64 KB, ver 5.2 passo 5) e evento copiado para a DLQ. Falha com retentativas restantes volta a `PENDING` com `nextAttemptAt` futuro | **[Proposta do autor — pendente de revisão]** |
| Lista de status do webhook | coluna `Json` com array de `OrderStatus`. O Prisma não oferece listas escalares em MySQL, por isso `Json` em vez de `OrderStatus[]` | **[Proposta do autor — pendente de revisão]** |
| FK da outbox para `orders` | **sem FK**, só `orderId` indexado. `DELETE /api/v1/orders/:id` remove pedidos em `PENDING` ou `CANCELLED` (`src/modules/orders/order.service.ts`, método `delete`), e uma FK `Restrict` passaria a bloquear essa exclusão | **[Proposta do autor — pendente de revisão]** |
| Remoção de webhook | `onDelete: Cascade` em outbox e entregas (remover um webhook descarta eventos pendentes e o histórico dele). A DLQ é **preservada**: `webhook_dead_letter` não tem FK e guarda `webhookId`, `outboxId` e a `url` do destino, para continuar servindo de evidência (`[09:18] Diego`) | **[Proposta do autor — pendente de revisão]** |
| "Últimos 100" | limite de **exibição** da consulta; não é política de retenção (retenção está fora do escopo, `[09:08] Diego`) | `[09:34] Marcos`; interpretação: **[Proposta do autor — pendente de revisão]** |

### 4.2 Modelos Prisma propostos

```prisma
enum WebhookOutboxStatus {
  PENDING     // pendente   ([09:08] Diego)
  PROCESSING  // processando
  FAILED      // falhou: retentativas esgotadas ou payload acima de 64 KB (proposta, §5.2); copiado para a DLQ
  DELIVERED   // entregue
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(64)
  previousSecret          String?   @db.VarChar(64)
  previousSecretExpiresAt DateTime?
  events                  Json      // array de OrderStatus, ex.: ["SHIPPED","DELIVERED"]
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer   Customer          @relation(fields: [customerId], references: [id], onDelete: Cascade)
  outbox     WebhookOutbox[]
  deliveries WebhookDelivery[]

  @@index([customerId])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36) // = event_id = X-Event-Id
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36) // sem FK, ver 4.1
  payload       Json                // snapshot renderizado na inserção (ADR-007)
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0) // envios já realizados
  nextAttemptAt DateTime            @default(now())
  lastError     String?             @db.VarChar(500)
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  webhook    Webhook           @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  deliveries WebhookDelivery[]

  @@index([status])                 // [09:08] Diego
  @@index([createdAt])              // [09:08] Diego
  @@index([status, nextAttemptAt])  // consulta do worker (Proposta do autor)
  @@index([webhookId])
  @@index([orderId])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id           String   @id @default(uuid()) @db.Char(36)
  webhookId    String   @db.Char(36)
  outboxId     String   @db.Char(36)
  attempt      Int      // 1 a 6
  success      Boolean
  statusCode   Int?     // nulo em timeout/erro de rede
  durationMs   Int
  errorCode    String?  @db.VarChar(64) // WEBHOOK_DELIVERY_* (7.3)
  responseBody String?  @db.Text        // truncado
  createdAt    DateTime @default(now())

  webhook Webhook       @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  outbox  WebhookOutbox @relation(fields: [outboxId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@index([outboxId])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id        String   @id @default(uuid()) @db.Char(36)
  outboxId  String   @db.Char(36)     // = event_id; sem FK, ver 4.1
  webhookId String   @db.Char(36)     // sem FK, ver 4.1
  url       String   @db.VarChar(2048) // destino no momento da falha
  payload   Json                       // [09:18] Diego: payload
  reason    String   @db.VarChar(500)  // [09:18] Diego: motivo da falha
  failedAt  DateTime @default(now())   // [09:18] Diego: timestamp

  @@index([outboxId])
  @@index([webhookId])
  @@index([failedAt])
  @@map("webhook_dead_letter")
}
```

Alteração no model existente `Customer` (só o campo de relação inversa; nenhuma coluna muda em `customers`):

```prisma
model Customer {
  // ...campos existentes
  orders   Order[]
  webhooks Webhook[]
}
```

Notas:

- `webhook_dead_letter` sem FK, com `webhookId` e `url` copiados, para que a remoção do webhook não apague a evidência (4.1). **[Proposta do autor — pendente de revisão]**
- `secret` com 64 caracteres corresponde a 32 bytes aleatórios em hexadecimal (seção 10). **[Proposta do autor — pendente de revisão]**
- `url` com até 2048 caracteres: a reunião não deu número; o tamanho segue o padrão de colunas `VarChar` com tamanho de `prisma/schema.prisma`. **[Proposta do autor — pendente de revisão]**
- A migration é gerada com o script existente `db:migrate` (`prisma migrate dev`, `package.json`) e cria uma nova pasta em `prisma/migrations/`.

### 4.3 Ciclo de vida de uma linha da outbox

```mermaid
stateDiagram-v2
    [*] --> PENDING: publishWebhookEvent dentro de changeStatus
    PENDING --> PROCESSING: worker reivindica a linha
    PROCESSING --> DELIVERED: resposta 2xx
    PROCESSING --> PENDING: falha com retentativas restantes (nextAttemptAt futuro)
    PROCESSING --> FAILED: 6a falha ou payload acima de 64 KB (copia para a DLQ)
    PROCESSING --> PENDING: recuperação no start do worker após queda
    FAILED --> PENDING: replay ADMIN
    DELIVERED --> [*]
```

---

## 5. Fluxos detalhados

### 5.0 Constantes

Ficam em um arquivo de constantes dentro do novo módulo `webhooks`, no código, sem variáveis de ambiente novas (`src/config/env.ts` não muda). **[Proposta do autor — pendente de revisão]** quanto à localização; os valores têm a origem indicada.

| Constante | Valor | Origem |
| --- | --- | --- |
| `POLL_INTERVAL_MS` | `2_000` | `[09:09] Diego` |
| `HTTP_TIMEOUT_MS` | `10_000` | `[09:42] Diego` |
| `RETRY_DELAYS_MS` | `[60_000, 300_000, 1_800_000, 7_200_000, 43_200_000]` (1m/5m/30m/2h/12h) | `[09:17] Diego` |
| `MAX_SENDS` | `1 + RETRY_DELAYS_MS.length` = 6 | [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| `MAX_PAYLOAD_BYTES` | `64 * 1024` | `[09:24] Diego`, `[09:24] Larissa` (KB = 1024 bytes: **[Proposta do autor — pendente de revisão]**) |
| `SECRET_GRACE_PERIOD_MS` | `24 * 60 * 60 * 1000` | `[09:21] Sofia` |
| `DELIVERIES_HISTORY_LIMIT` | `100` | `[09:34] Marcos` |
| `WORKER_BATCH_SIZE` | `10` | "batch pequeno" (`[09:08] Diego`); valor: **[Proposta do autor — pendente de revisão]** |

### 5.1 (a) Criação do evento na outbox dentro de `changeStatus`

```mermaid
sequenceDiagram
    autonumber
    participant C as Operador (JWT)
    participant R as order.routes / controller
    participant S as OrderService.changeStatus
    participant P as publishWebhookEvent
    participant DB as MySQL (mesma transação)
    C->>R: PATCH /api/v1/orders/:id/status { toStatus, reason }
    R->>S: changeStatus(id, input, userId)
    S->>DB: BEGIN ($transaction)
    S->>DB: SELECT order + items
    S->>S: valida transição (canTransition)
    S->>DB: debita ou repõe estoque (se aplicável)
    S->>DB: UPDATE orders SET status
    S->>DB: INSERT order_status_history
    S->>P: publishWebhookEvent(tx, order, from, to)
    P->>DB: SELECT webhooks ativos do customer
    P->>P: filtra por events contendo toStatus
    alt nenhum webhook interessado
        P-->>S: retorna sem inserir
    else um ou mais interessados
        P->>DB: INSERT webhook_outbox (uma linha por webhook, payload snapshot)
    end
    S->>DB: SELECT order atualizado
    S->>DB: COMMIT
    S-->>C: 200 com o pedido
    Note over S,DB: qualquer erro antes do COMMIT faz rollback de tudo, inclusive da outbox
```

Passos:

1. `changeStatus` segue exatamente como hoje até o `tx.orderStatusHistory.create` (`src/modules/orders/order.service.ts`).
2. Logo depois, chama `publishWebhookEvent(tx, order, from, to)` com o mesmo `tx` (`[09:41] Bruno`, `[09:41] Diego`). `order` é o registro já lido no início da transação; `orderNumber`, `customerId` e `totalCents` não mudam com a troca de status.
3. `publishWebhookEvent` busca `webhooks` com `customerId = order.customerId` e `active = true`, e filtra em memória os que têm `to` em `events` (filtro na inserção: `[09:34] Bruno`).
4. Se nenhum webhook se interessa, retorna sem inserir nada ("nem insere", `[09:34] Bruno`).
5. Para cada webhook interessado, gera um UUID (`eventId`), monta o payload (seção 6.8) e insere uma linha em `webhook_outbox` com `id = eventId`, `status = PENDING`, `attempts = 0`, `nextAttemptAt = now()`. As linhas são inseridas com um único `createMany`.
6. O `timestamp` do payload é o instante em que `publishWebhookEvent` roda, isto é, o momento da mudança de status. **[Proposta do autor — pendente de revisão]** (a reunião disse apenas "timestamp ISO 8601", `[09:43] Diego`).
7. Qualquer exceção em `publishWebhookEvent` propaga, e o Prisma desfaz a transação: o status não muda sem evento (`[09:40] Bruno`).
8. Nada é logado dentro da transação, para não registrar eventos que depois sofrem rollback; a linha da outbox é o registro. **[Proposta do autor — pendente de revisão]**

Implementação de referência (publicador de eventos, dentro do novo módulo `webhooks`):

```ts
import type { Order, OrderStatus, Prisma } from '@prisma/client';
import { v4 as uuidv4 } from 'uuid'; // já usado em src/middlewares/request-logger.middleware.ts

export function buildWebhookPayload(
  eventId: string,
  occurredAt: Date,
  order: Order,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
) {
  return {
    event_id: eventId,
    event_type: 'order.status_changed',
    timestamp: occurredAt.toISOString(),
    order_id: order.id,
    order_number: order.orderNumber,
    from_status: fromStatus,
    to_status: toStatus,
    customer_id: order.customerId,
    total_cents: order.totalCents,
  };
}

export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Order,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void> {
  const webhooks = await tx.webhook.findMany({
    where: { customerId: order.customerId, active: true },
    select: { id: true, events: true },
  });
  const targets = webhooks.filter((w) => (w.events as OrderStatus[]).includes(toStatus));
  if (targets.length === 0) return;

  const occurredAt = new Date();
  await tx.webhookOutbox.createMany({
    data: targets.map((w) => {
      const eventId = uuidv4();
      return {
        id: eventId,
        webhookId: w.id,
        orderId: order.id,
        payload: buildWebhookPayload(eventId, occurredAt, order, fromStatus, toStatus),
      };
    }),
  });
}
```

### 5.2 (b) Processamento pelo worker

```mermaid
sequenceDiagram
    autonumber
    participant W as WebhookWorker
    participant DB as MySQL
    participant CL as Endpoint do cliente (HTTPS)
    loop a cada 2 s
        W->>DB: SELECT outbox PENDING já vencidos (nextAttemptAt até agora), ORDER BY createdAt, LIMIT 10
        loop para cada linha, em sequência
            W->>DB: UPDATE status = PROCESSING (WHERE status = PENDING)
            W->>W: serializa payload, checa 64 KB, assina HMAC
            W->>CL: POST url com headers e corpo (timeout 10 s)
            alt resposta 2xx
                CL-->>W: 2xx
                W->>DB: tx: INSERT webhook_deliveries (success) + UPDATE outbox DELIVERED
            else timeout, erro de rede ou não-2xx
                CL-->>W: falha
                W->>DB: tx: INSERT webhook_deliveries (falha) + reagenda ou move para DLQ (5.3)
            end
        end
        W->>W: aguarda POLL_INTERVAL_MS (só se o lote veio incompleto)
    end
```

Passos:

1. **Seleção**: `findMany({ where: { status: 'PENDING', nextAttemptAt: { lte: now } }, orderBy: { createdAt: 'asc' }, take: WORKER_BATCH_SIZE, include: { webhook: true } })`. Ordem por `createdAt` mantém a ordem por `order_id` com um único worker (`[09:12] Diego`).
2. **Processamento sequencial** das linhas do lote, uma de cada vez, para não quebrar a ordem. **[Proposta do autor — pendente de revisão]**
3. **Reivindicação**: `updateMany({ where: { id, status: 'PENDING' }, data: { status: 'PROCESSING' } })` imediatamente antes do envio, linha a linha. Se o worker cair no meio, no máximo a linha em curso fica presa em `PROCESSING` (recuperação em 5.6).
4. **Corpo**: `body = JSON.stringify(outbox.payload)`, serializado uma vez por envio. A assinatura é calculada sobre exatamente esses bytes.
5. **Limite de tamanho**: se `Buffer.byteLength(body) > MAX_PAYLOAD_BYTES`, não envia e move direto para a DLQ (5.4) com `WEBHOOK_PAYLOAD_TOO_LARGE`, sem retry e sem linha em `webhook_deliveries` (não houve tentativa HTTP), porque o payload é fixo (snapshot) e reenviar não muda o resultado. **[Proposta do autor — pendente de revisão]** quanto ao ponto da checagem e ao destino. Isso diverge do texto de [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) e [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md), em que a DLQ recebe o evento depois de esgotadas as retentativas; a regra do limite (erro, sem truncar) é de `[09:23] Sofia` e `[09:24] Larissa`, mas o destino do evento recusado não foi discutido (seção 16, item 11). Com os campos atuais do payload o limite é inalcançável; a checagem é uma salvaguarda.
6. **Assinatura**: HMAC-SHA256 do `body` com a secret atual e, durante o grace period, também com a anterior (seção 6.9).
7. **Envio**: `fetch(webhook.url, { method: 'POST', headers, body, signal: AbortSignal.timeout(HTTP_TIMEOUT_MS), redirect: 'manual' })`. A leitura do corpo da resposta fica sob o mesmo `signal`. Com `redirect: 'manual'` só a URL `https` cadastrada é chamada, e um 3xx conta como falha. **[Proposta do autor — pendente de revisão]**
8. **Classificação**: 2xx = sucesso; qualquer outro status, erro de rede/TLS ou timeout = falha (seção 6.10).
9. **Persistência**: em uma transação Prisma do worker, insere a linha em `webhook_deliveries` (`attempt = attempts + 1`, `success`, `statusCode`, `durationMs`, `errorCode`, `responseBody` truncado) e atualiza a outbox (`attempts + 1` e o novo `status`).
10. **Log** do resultado (seção 9.2).
11. Terminado o lote: se ele veio **incompleto** (menos de `WORKER_BATCH_SIZE` linhas), aguarda `POLL_INTERVAL_MS` (2 s, `[09:09] Diego`) e repete; se veio **cheio**, há backlog e a próxima leitura é imediata, sem esperar os 2 s. Assim uma rajada (como os "50 pedidos mudando de status em um minuto" de `[09:38] Diego`) não acumula 2 s de espera a cada 10 eventos, o que ajuda a meta de < 10 s (`[09:02] Marcos`); o intervalo de 2 s continua valendo sempre que não há backlog. A espera é feita entre o fim de um ciclo e o início do próximo, sem `setInterval`, para que ciclos não se sobreponham. **[Proposta do autor — pendente de revisão]**

O webhook usado no envio é lido no momento do envio (URL e secrets atuais), enquanto o payload vem do snapshot. Mudanças em `events` ou `active` não afetam linhas já gravadas, porque o filtro vale só na inserção ([ADR-007](./adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md)). **[Proposta do autor — pendente de revisão]** quanto a linhas já gravadas de webhooks desativados.

Esqueleto de referência (o processador do worker, dentro do novo módulo `webhooks`, `[09:28] Bruno`):

```ts
import { setTimeout as sleep } from 'node:timers/promises';
import type { Prisma, PrismaClient } from '@prisma/client';
import type { Logger } from 'pino';
// POLL_INTERVAL_MS e WORKER_BATCH_SIZE: constantes da seção 5.0, importadas do próprio módulo webhooks (novo)

type OutboxWithWebhook = Prisma.WebhookOutboxGetPayload<{ include: { webhook: true } }>;

export class WebhookWorker {
  private stopRequested = false;
  private loop: Promise<void> | null = null;

  constructor(
    private readonly prisma: PrismaClient,
    private readonly log: Logger,
    private readonly send: typeof fetch = fetch,      // injetável nos testes
    private readonly now: () => Date = () => new Date(), // injetável nos testes
  ) {}

  async recoverStuck(): Promise<number> {
    // 5.6, regra 1: PROCESSING volta a PENDING sem incrementar attempts
    const { count } = await this.prisma.webhookOutbox.updateMany({
      where: { status: 'PROCESSING' },
      data: { status: 'PENDING' },
    });
    return count;
  }

  start(): void { this.loop = this.run(); }
  async stop(): Promise<void> { this.stopRequested = true; await this.loop; }

  private async run(): Promise<void> {
    while (!this.stopRequested) {
      let size = 0;
      try {
        size = await this.runOnce();
      } catch (err) {
        this.log.error({ err }, 'worker_poll_failed'); // ex.: MySQL indisponível
      }
      if (size < WORKER_BATCH_SIZE) await sleep(POLL_INTERVAL_MS); // passo 11
    }
  }

  async runOnce(): Promise<number> {
    const batch = await this.prisma.webhookOutbox.findMany({ /* passo 1 */ });
    for (const event of batch) {
      if (this.stopRequested) break;
      await this.processEvent(event); // passos 3 a 10
    }
    return batch.length;
  }

  // Trecho omitido neste esqueleto: passos 3 a 10 de 5.2, com a regra de retry (5.3) e a DLQ (5.4).
  private async processEvent(event: OutboxWithWebhook): Promise<void> {
    /* omitido */
  }
}
```

### 5.3 (c) Retry com backoff exponencial

A reunião decidiu "5 tentativas, backoff 1m/5m/30m/2h/12h" (`[09:17] Larissa`). Este documento implementa **1 envio inicial + 5 retentativas**, conforme a nota de contagem de [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md), interpretação do autor (**[Proposta do autor — pendente de revisão]**): os cinco intervalos somam 14 h 36 min, o "quase 15 horas entre primeira falha e última tentativa" de `[09:17] Diego`; o resumo final fala em "total 5 tentativas" (`[09:48] Larissa`), e a divergência está explicada no ADR.

| Envio nº (`attempts` após o envio) | Se falhar | Espera até o próximo | Acumulado desde a 1ª falha |
| --- | --- | --- | --- |
| 1 (inicial) | reagenda | 1 min | 1 min |
| 2 | reagenda | 5 min | 6 min |
| 3 | reagenda | 30 min | 36 min |
| 4 | reagenda | 2 h | 2 h 36 min |
| 5 | reagenda | 12 h | 14 h 36 min |
| 6 | move para a DLQ | — | — |

Regra, aplicada no passo 9 de 5.2 quando o envio falha, com `n = attempts + 1`:

1. Se `n < MAX_SENDS` (6): `status = PENDING`, `nextAttemptAt = now + RETRY_DELAYS_MS[n - 1]`, `lastError = errorCode`.
2. Se `n == MAX_SENDS`: segue para 5.4.
3. O atraso real é o intervalo da tabela mais até 2 s de polling e o tempo de fila do lote. Os intervalos são medidos a partir do momento da falha. **[Proposta do autor — pendente de revisão]**
4. Não há jitter nem distinção entre falhas "retentáveis" e "definitivas": toda falha de envio entra no ciclo de retry. A única exceção é o payload acima de 64 KB, recusado antes do envio (5.2, passo 5). **[Proposta do autor — pendente de revisão]**

```mermaid
sequenceDiagram
    autonumber
    participant W as Worker
    participant DB as MySQL
    participant CL as Cliente
    W->>CL: envio 1
    CL-->>W: timeout (10 s)
    W->>DB: delivery (WEBHOOK_DELIVERY_TIMEOUT) + outbox PENDING, nextAttemptAt = +1 min
    Note over W: polls seguintes ignoram a linha até nextAttemptAt
    W->>CL: envio 2
    CL-->>W: 503
    W->>DB: delivery (WEBHOOK_DELIVERY_HTTP_ERROR) + nextAttemptAt = +5 min
    Note over W,CL: envios 3, 4 e 5 com esperas de 30 min, 2 h e 12 h
    W->>CL: envio 6
    CL-->>W: falha
    W->>DB: tx: delivery + outbox FAILED + INSERT webhook_dead_letter
```

Efeito sobre a ordem: enquanto uma linha espera o `nextAttemptAt`, linhas posteriores do mesmo pedido e do mesmo webhook podem ser enviadas antes dela. A reunião não tratou esse caso ([ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md), Consequências); este documento **não** bloqueia eventos posteriores, e a garantia de ordem de OT-08 vale para os envios iniciais. **[Proposta do autor — pendente de revisão]**, registrada como questão em aberto no RFC.

### 5.4 (d) DLQ e replay ADMIN

**Movimentação para a DLQ** (no worker, mesma transação do passo 9 de 5.2):

1. `INSERT webhook_dead_letter` com `outboxId`, `webhookId`, `url`, `payload` (cópia do snapshot), `reason` e `failedAt` (payload, motivo e timestamp: `[09:18] Diego`). `reason` traz o código do motivo e o detalhe da última falha, ex.: `WEBHOOK_RETRIES_EXHAUSTED: WEBHOOK_DELIVERY_TIMEOUT (no response in 10000 ms)` ou `WEBHOOK_PAYLOAD_TOO_LARGE: 70312 bytes`.
2. `UPDATE webhook_outbox SET status = FAILED, lastError = <código do motivo>`.
3. Log `webhook_moved_to_dead_letter` com `deadLetterId`, `eventId`, `webhookId`, `orderId`, `errorCode` (`WEBHOOK_RETRIES_EXHAUSTED` ou `WEBHOOK_PAYLOAD_TOO_LARGE`). Como não existe endpoint de listagem da DLQ, esse log e a própria tabela são o caminho para o ADMIN encontrar o `id` a reprocessar.

Onde cada código fica gravado está em 7.3. O comportamento (falha permanente após as retentativas; erro acima de 64 KB) vem da reunião; os nomes `WEBHOOK_RETRIES_EXHAUSTED` e `WEBHOOK_PAYLOAD_TOO_LARGE` são **[Proposta do autor — pendente de revisão]**.

**Replay** (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`, contrato em 6.7):

```mermaid
sequenceDiagram
    autonumber
    participant A as Usuário ADMIN
    participant MW as authenticate + requireRole('ADMIN')
    participant SV as WebhookService.replayDeadLetter
    participant DB as MySQL
    participant L as Pino
    A->>MW: POST /api/v1/admin/webhooks/dead-letter/:id/replay
    MW-->>A: 401 sem token ou 403 se não ADMIN
    MW->>SV: replayDeadLetter(id, req.user.id)
    SV->>DB: SELECT webhook_dead_letter por id
    SV-->>A: 404 WEBHOOK_DEAD_LETTER_NOT_FOUND se não existe
    SV->>DB: SELECT webhook_outbox por outboxId
    SV-->>A: 404 WEBHOOK_NOT_FOUND se o webhook foi removido (linha da outbox não existe mais)
    SV->>DB: UPDATE webhook_outbox SET status=PENDING, attempts=0, nextAttemptAt=now, lastError=null WHERE status=FAILED
    SV->>L: webhook_dead_letter_replayed { deadLetterId, eventId, webhookId, userId, requestId }
    SV-->>A: 200 com o status atual da linha da outbox
    Note over DB: o worker pega a linha no próximo ciclo
```

Passos e regras:

1. Autorização com `requireRole('ADMIN')` de `src/middlewares/auth.middleware.ts` (`[09:36] Sofia`, `[09:36] Larissa`).
2. "Recoloca na outbox como pendente" (`[09:18] Diego`): a linha original da outbox volta a `PENDING`. Reaproveitar a linha mantém o mesmo `X-Event-Id`, o que permite ao cliente deduplicar se já tiver recebido o evento ([ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) registra que a reunião não definiu isso). **[Proposta do autor — pendente de revisão]**
3. `attempts` volta a 0: o evento reprocessado ganha um novo ciclo completo de 1 + 5 envios. **[Proposta do autor — pendente de revisão]**
4. O item da DLQ **não é apagado** (fica como evidência, `[09:18] Diego`). Se a linha da outbox não está em `FAILED` (o evento já foi reprocessado e está pendente ou entregue), o `UPDATE` não altera nada e a resposta traz o status atual; não há estado extra na DLQ para controlar replays. Se o evento falhar de novo, um novo item de DLQ é criado. **[Proposta do autor — pendente de revisão]**
5. Auditoria: log estruturado com `userId` (`req.user.id`) e `requestId` (`req.id`, de `src/middlewares/request-logger.middleware.ts`), como pedido em `[09:36] Sofia` ("tem que logar quem fez o replay").
6. Payload acima de 64 KB reprocessado volta para a DLQ no envio seguinte, pelo mesmo passo 5 de 5.2.

### 5.5 (e) Rotação de secret com grace period de 24 h

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuário autenticado
    participant SV as WebhookService.rotateSecret
    participant DB as MySQL
    participant W as Worker
    participant CL as Cliente
    U->>SV: POST /api/v1/webhooks/:id/rotate-secret
    SV->>DB: SELECT webhook (404 WEBHOOK_NOT_FOUND se não existe)
    SV->>SV: gera nova secret (randomBytes)
    SV->>DB: UPDATE previousSecret = secret, previousSecretExpiresAt = now + 24 h, secret = nova
    SV-->>U: 200 { secret: nova, previousSecretExpiresAt }
    Note over W,CL: nas próximas 24 h
    W->>CL: X-Signature com duas assinaturas: nova e anterior
    CL->>CL: aceita se qualquer uma confere
    Note over W,CL: após previousSecretExpiresAt
    W->>CL: X-Signature só com a nova
```

Passos:

1. A rotação é pedida pela API (`[09:21] Sofia`); qualquer role autenticada (`[09:37] Sofia`).
2. A nova secret é gerada pela plataforma, como na criação (`[09:31] Marcos`).
3. A antiga continua válida por 24 h e depois "morre" (`[09:21] Sofia`): o worker só a usa enquanto `previousSecretExpiresAt > now`. Não precisa de job de limpeza; `previousSecret` pode ser anulado na próxima rotação ou ignorado depois de expirar.
4. **Qual secret assina durante as 24 h** não foi definido na reunião. Assinar só com a nova faria falhar a verificação de quem ainda usa a antiga, e o grace period não teria efeito; assinar só com a antiga quebraria quem já migrou. Por isso, durante o grace period o worker envia **as duas assinaturas** em `X-Signature`, separadas por vírgula, a nova primeiro (formato em 6.9). **[Proposta do autor — pendente de revisão]**, a validar na revisão de segurança (`[09:46] Sofia`).
5. Nova rotação dentro do grace period: a secret corrente vira a anterior (com novas 24 h) e a anterior a ela deixa de valer imediatamente. Isso permite rotação de emergência após vazamento (`[09:22] Diego`). **[Proposta do autor — pendente de revisão]**
6. Log `webhook_secret_rotated` com `webhookId`, `customerId`, `userId`, sem a secret (seção 9.2).

### 5.6 (f) Start, recuperação e shutdown gracioso do worker

`[09:11] Larissa` propôs o worker como entry-point nova no modelo de `src/server.ts`. Os detalhes vêm do código desse arquivo: `bootstrap()`, handlers de `SIGINT`/`SIGTERM`, `prisma.$disconnect()` e logs `server_started` / `shutdown_initiated` / `bootstrap_failed`.

```mermaid
sequenceDiagram
    autonumber
    participant OS as Sistema operacional
    participant E as Entry-point do worker
    participant W as WebhookWorker
    participant DB as MySQL
    E->>E: createPrismaClient() (instância própria)
    E->>W: recoverStuck()
    W->>DB: UPDATE outbox SET status=PENDING WHERE status=PROCESSING
    E->>W: start()
    E->>E: log worker_started
    OS->>E: SIGTERM ou SIGINT
    E->>E: log shutdown_initiated
    E->>W: stop()
    W->>W: termina o envio em curso (até 10 s) e sai do loop
    E->>DB: prisma.$disconnect()
    E->>OS: process.exit(0)
```

Entry-point de referência (um novo entry-point do worker, no mesmo molde de `src/server.ts`, executado por `npm run worker`, `[09:11] Larissa`):

```ts
import { createPrismaClient } from './config/database.js';
import { logger } from './shared/logger/index.js';
// WebhookWorker (5.2) e POLL_INTERVAL_MS / WORKER_BATCH_SIZE (5.0): importados do módulo webhooks (novo)

async function bootstrap(): Promise<void> {
  const prisma = createPrismaClient(); // PrismaClient próprio ([09:30] Bruno)
  const log = logger.child({ component: 'webhook-worker' });
  const worker = new WebhookWorker(prisma, log);

  const recovered = await worker.recoverStuck();
  log.info({ recovered }, 'worker_stuck_events_recovered');
  worker.start();
  log.info({ pollIntervalMs: POLL_INTERVAL_MS, batchSize: WORKER_BATCH_SIZE }, 'worker_started');

  const shutdown = async (signal: string): Promise<void> => {
    log.info({ signal }, 'shutdown_initiated');
    await worker.stop();
    await prisma.$disconnect();
    process.exit(0);
  };
  process.on('SIGINT', () => void shutdown('SIGINT'));
  process.on('SIGTERM', () => void shutdown('SIGTERM'));
}

bootstrap().catch((err) => {
  logger.fatal({ err }, 'bootstrap_failed');
  process.exit(1);
});
```

Regras:

1. **Recuperação**: no start, linhas em `PROCESSING` voltam a `PENDING` sem incrementar `attempts`. Com um único worker ([ADR-002](./adrs/ADR-002-worker-separado-com-polling.md)), qualquer linha em `PROCESSING` no start é resto de uma execução interrompida. Pode gerar reenvio de um evento que o cliente já recebeu, o que a semântica at-least-once admite ([ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)). **[Proposta do autor — pendente de revisão]**
2. **Shutdown**: diferente de `src/server.ts`, que não espera requisições em curso, o worker espera o envio atual terminar (limitado pelo timeout de 10 s) antes de desconectar. Se o processo for morto antes, a regra 1 cobre. **[Proposta do autor — pendente de revisão]**
3. `logger.child` é API do próprio Pino; não é dependência nova. **[Proposta do autor — pendente de revisão]**

---

## 6. Contratos públicos

### 6.0 Visão geral

Todas as rotas ficam sob `/api/v1` (`src/app.ts`, `app.use('/api/v1', buildApiRouter(controllers))`). Autenticação por `Authorization: Bearer <JWT>` via `authenticate` (`src/middlewares/auth.middleware.ts`). Erros no formato do `errorMiddleware` (`src/middlewares/error.middleware.ts`): `{ "error": { "code", "message", "details?" } }`. Status de sucesso seguem os controllers existentes: 201 na criação e 204 na exclusão (`src/modules/orders/order.controller.ts`), 200 nos demais.

Onde vai o `customerId` é questão em aberto do RFC ("no body ou no path", `[09:32] Larissa`). Este documento propõe **path com aninhamento raso**: criação e listagem sob `/customers/:customerId/webhooks`; operações sobre um webhook específico em `/webhooks/:id`, o que coincide com o path citado na reunião para o histórico (`GET /webhooks/:id/deliveries`, `[09:34] Marcos`). **[Proposta do autor — pendente de revisão]**

| # | Método e path | Auth | Origem da operação | Path |
| --- | --- | --- | --- | --- |
| 1 | `POST /api/v1/customers/:customerId/webhooks` | autenticado | `[09:31] Marcos` | **[Proposta do autor — pendente de revisão]** |
| 2 | `GET /api/v1/customers/:customerId/webhooks` | autenticado | `[09:33] Bruno` | **[Proposta do autor — pendente de revisão]** |
| 3 | `PATCH /api/v1/webhooks/:id` | autenticado | `[09:33] Bruno` | **[Proposta do autor — pendente de revisão]** |
| 4 | `DELETE /api/v1/webhooks/:id` | autenticado | `[09:33] Bruno` | **[Proposta do autor — pendente de revisão]** |
| 5 | `POST /api/v1/webhooks/:id/rotate-secret` | autenticado | `[09:21] Sofia` | **[Proposta do autor — pendente de revisão]** |
| 6 | `GET /api/v1/webhooks/:id/deliveries` | autenticado | `[09:34] Marcos` | citado na reunião (`/webhooks/:id/deliveries`) + prefixo `/api/v1` |
| 7 | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` | autenticado + `ADMIN` | `[09:18] Diego`, `[09:35] Diego`, `[09:36] Sofia` | citado na reunião + prefixo `/api/v1` |

"Qualquer role autenticada" vale para 1 a 6 (`[09:36] Marcos`, `[09:37] Sofia`). Como não há vínculo entre `User` e `Customer` em `prisma/schema.prisma`, nenhuma rota consegue restringir o usuário aos webhooks do "seu" customer (risco na seção 10).

Representação de um webhook nas respostas (nunca inclui `secret` nem `previousSecret`, exceto onde indicado):

```json
{
  "id": "5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90",
  "customerId": "a3d9c2e1-6f4b-4c8a-b1e7-0d2f9a6c3e58",
  "url": "https://integracoes.atlas.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "previousSecretExpiresAt": null,
  "createdAt": "2026-12-20T13:00:00.000Z",
  "updatedAt": "2026-12-20T13:00:00.000Z"
}
```

Regras de validação comuns (Zod, nos schemas do novo módulo `webhooks`):

- `url`: string até 2048 caracteres (limite sem número na reunião, igual ao `VarChar(2048)` de 4.2, seguindo o padrão de `VarChar` com tamanho de `prisma/schema.prisma`: **[Proposta do autor — pendente de revisão]**), URL válida com protocolo `https:` (`[09:23] Sofia`). A regra fica num schema Zod (`httpsUrlSchema`); falha gera `WEBHOOK_INVALID_URL` (ver 7.1).
- `events`: array não vazio, sem repetição, de valores entre `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`, os destinos possíveis de transição em `src/modules/orders/order.status.ts` (a união de `allowedTransitions(status)` para todos os status; o mapa `transitions` não é exportado, por isso o schema usa a lista literal). `PENDING` fica de fora porque não é destino de `changeStatus`, e o evento de criação não foi decidido. **[Proposta do autor — pendente de revisão]**
- Params `:customerId` e `:id`: `z.string().uuid()`, como `orderIdParamSchema` em `src/modules/orders/order.schemas.ts`.

### 6.1 Cadastrar webhook

`POST /api/v1/customers/:customerId/webhooks`

Request:

```http
POST /api/v1/customers/a3d9c2e1-6f4b-4c8a-b1e7-0d2f9a6c3e58/webhooks
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "url": "https://integracoes.atlas.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

O cliente não envia secret: ela é gerada pela plataforma e devolvida na criação (`[09:31] Marcos`). `active` começa em `true`.

Response `201 Created`:

```json
{
  "id": "5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90",
  "customerId": "a3d9c2e1-6f4b-4c8a-b1e7-0d2f9a6c3e58",
  "url": "https://integracoes.atlas.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "9f2c4e7a1b3d5f60718293a4b5c6d7e8f9012a3b4c5d6e7f8091a2b3c4d5e6f7",
  "previousSecretExpiresAt": null,
  "createdAt": "2026-12-20T13:00:00.000Z",
  "updatedAt": "2026-12-20T13:00:00.000Z"
}
```

Erros:

| Status | Código | Quando |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | body fora do schema (ex.: `events` vazio, status inválido, `customerId` não UUID) |
| 400 | `WEBHOOK_INVALID_URL` | `url` inválida ou não `https` |
| 401 | `UNAUTHORIZED` | sem token ou token inválido |
| 404 | `NOT_FOUND` | customer inexistente (`NotFoundError('Customer')`, já existente) |

### 6.2 Listar webhooks de um customer

`GET /api/v1/customers/:customerId/webhooks`

Request:

```http
GET /api/v1/customers/a3d9c2e1-6f4b-4c8a-b1e7-0d2f9a6c3e58/webhooks?page=1&pageSize=20
Authorization: Bearer <jwt>
```

Sem body. Paginação igual à de `listCustomersQuerySchema` (`src/modules/customers/customer.schemas.ts`) e resposta montada com `paginated()` (`src/shared/http/response.ts`).

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90",
      "customerId": "a3d9c2e1-6f4b-4c8a-b1e7-0d2f9a6c3e58",
      "url": "https://integracoes.atlas.example/webhooks/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "previousSecretExpiresAt": null,
      "createdAt": "2026-12-20T13:00:00.000Z",
      "updatedAt": "2026-12-20T13:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

Erros: 400 `VALIDATION_ERROR`; 401 `UNAUTHORIZED`; 404 `NOT_FOUND` (customer inexistente).

### 6.3 Editar webhook

`PATCH /api/v1/webhooks/:id`

Request (todos os campos opcionais, pelo menos um obrigatório):

```http
PATCH /api/v1/webhooks/5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "url": "https://integracoes.atlas.example/v2/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": false
}
```

`active` corresponde ao "estado ativo" da configuração (`[09:21] Bruno`); a edição dele por PATCH é **[Proposta do autor — pendente de revisão]**. A secret não é editável por aqui (só por 6.5).

Response `200 OK` (representação do webhook atualizado, sem `secret`):

```json
{
  "id": "5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90",
  "customerId": "a3d9c2e1-6f4b-4c8a-b1e7-0d2f9a6c3e58",
  "url": "https://integracoes.atlas.example/v2/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": false,
  "previousSecretExpiresAt": null,
  "createdAt": "2026-12-20T13:00:00.000Z",
  "updatedAt": "2026-12-20T15:00:00.000Z"
}
```

Erros: 400 `VALIDATION_ERROR` (body vazio ou inválido); 400 `WEBHOOK_INVALID_URL`; 401 `UNAUTHORIZED`; 404 `WEBHOOK_NOT_FOUND`.

### 6.4 Remover webhook

`DELETE /api/v1/webhooks/:id`

Request:

```http
DELETE /api/v1/webhooks/5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90
Authorization: Bearer <jwt>
```

Sem body. Response `204 No Content`, sem corpo. A remoção apaga em cascata a outbox e as entregas do webhook; os itens de DLQ são preservados (4.1). **[Proposta do autor — pendente de revisão]**

Erros: 400 `VALIDATION_ERROR` (`id` não UUID); 401 `UNAUTHORIZED`; 404 `WEBHOOK_NOT_FOUND`.

### 6.5 Rotacionar secret

`POST /api/v1/webhooks/:id/rotate-secret`

Request:

```http
POST /api/v1/webhooks/5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90/rotate-secret
Authorization: Bearer <jwt>
```

Sem body.

Response `200 OK`:

```json
{
  "id": "5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90",
  "secret": "0a1b2c3d4e5f60718293a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8f9",
  "previousSecretExpiresAt": "2026-12-21T15:30:00.000Z"
}
```

`previousSecretExpiresAt` = momento da rotação + 24 h (`[09:21] Sofia`). Fluxo em 5.5.

Erros: 400 `VALIDATION_ERROR`; 401 `UNAUTHORIZED`; 404 `WEBHOOK_NOT_FOUND`.

### 6.6 Histórico de entregas

`GET /api/v1/webhooks/:id/deliveries`

Request:

```http
GET /api/v1/webhooks/5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90/deliveries
Authorization: Bearer <jwt>
```

Sem body. Devolve as últimas 100 tentativas de envio do webhook, da mais recente para a mais antiga, com sucesso/falha, payload, resposta e tempo de resposta (`[09:34] Marcos`). Sem paginação: o limite de 100 é fixo. **[Proposta do autor — pendente de revisão]** quanto à ausência de paginação. `eventId` é o `WebhookOutbox.id` (coluna `outboxId` de `WebhookDelivery`), o mesmo valor de `X-Event-Id` e de `event_id` no payload; `payload` vem do snapshot da outbox (relação `outbox`).

Response `200 OK` (o envio 1 estourou o timeout às 14:32:17; o envio 2 saiu depois de 1 min de espera, 5.3):

```json
{
  "data": [
    {
      "id": "c81f2a9e-3b6d-4f0a-8e27-5d4c1b9a7e63",
      "eventId": "3f1c9a52-7d4e-4b8a-9c61-0e2f5a7b8d19",
      "attempt": 2,
      "success": true,
      "statusCode": 200,
      "durationMs": 184,
      "errorCode": null,
      "responseBody": "{\"received\":true}",
      "payload": {
        "event_id": "3f1c9a52-7d4e-4b8a-9c61-0e2f5a7b8d19",
        "event_type": "order.status_changed",
        "timestamp": "2026-12-20T14:32:05.123Z",
        "order_id": "e4b7a1c9-2d5f-4e8b-a3c6-9f0d1e2b7a54",
        "order_number": "ORD-000123",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "a3d9c2e1-6f4b-4c8a-b1e7-0d2f9a6c3e58",
        "total_cents": 18500
      },
      "createdAt": "2026-12-20T14:33:18.612Z"
    },
    {
      "id": "7d2e4f1a-9c3b-4a6e-b8d0-1f5c7a9e3b26",
      "eventId": "3f1c9a52-7d4e-4b8a-9c61-0e2f5a7b8d19",
      "attempt": 1,
      "success": false,
      "statusCode": null,
      "durationMs": 10002,
      "errorCode": "WEBHOOK_DELIVERY_TIMEOUT",
      "responseBody": null,
      "payload": { "...": "mesmo snapshot" },
      "createdAt": "2026-12-20T14:32:17.130Z"
    }
  ]
}
```

Erros: 400 `VALIDATION_ERROR`; 401 `UNAUTHORIZED`; 404 `WEBHOOK_NOT_FOUND`.

### 6.7 Replay de item da DLQ (ADMIN)

`POST /api/v1/admin/webhooks/dead-letter/:id/replay`

Middlewares: `authenticate, requireRole('ADMIN'), validate({ params })`, no mesmo formato de `src/modules/users/user.routes.ts`.

Request:

```http
POST /api/v1/admin/webhooks/dead-letter/f0a9b8c7-d6e5-4f43-a2b1-c0d9e8f7a6b5/replay
Authorization: Bearer <jwt de usuário ADMIN>
```

Sem body.

Response `200 OK` (`status` é o estado da linha da outbox depois do replay; `PENDING` quando o evento foi recolocado):

```json
{
  "deadLetterId": "f0a9b8c7-d6e5-4f43-a2b1-c0d9e8f7a6b5",
  "eventId": "9b6e2d4a-1c8f-4a3e-b5d7-6f0a2c4e8b13",
  "webhookId": "5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90",
  "status": "PENDING"
}
```

200 em vez de 202 segue o padrão dos controllers existentes, que não usam 202. **[Proposta do autor — pendente de revisão]**

Erros:

| Status | Código | Quando |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | `id` não é UUID |
| 401 | `UNAUTHORIZED` | sem token ou token inválido |
| 403 | `FORBIDDEN` | usuário não é `ADMIN` (mensagem "Insufficient permissions", `requireRole`) |
| 404 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | item da DLQ inexistente |
| 404 | `WEBHOOK_NOT_FOUND` | o webhook do item foi removido (5.4) |

### 6.8 Contrato de saída: o POST da plataforma para o cliente

```http
POST /webhooks/pedidos HTTP/1.1
Host: integracoes.atlas.example
Content-Type: application/json
X-Event-Id: 3f1c9a52-7d4e-4b8a-9c61-0e2f5a7b8d19
X-Webhook-Id: 5b0e8f43-2a7c-4d1e-9f36-8c4a1e7d2b90
X-Timestamp: 2026-12-20T14:32:07.002Z
X-Signature: 6b1f0c3e9a2d4f8b7c5e1a0d3f6b9c2e4a7d0f1b3c5e8a9d2f4b6c0e1a3d5f7b

{"event_id":"3f1c9a52-7d4e-4b8a-9c61-0e2f5a7b8d19","event_type":"order.status_changed","timestamp":"2026-12-20T14:32:05.123Z","order_id":"e4b7a1c9-2d5f-4e8b-a3c6-9f0d1e2b7a54","order_number":"ORD-000123","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"a3d9c2e1-6f4b-4c8a-b1e7-0d2f9a6c3e58","total_cents":18500}
```

**Headers**

| Header | Conteúdo | Origem |
| --- | --- | --- |
| `Content-Type` | `application/json` | `[09:44] Diego` |
| `X-Event-Id` | UUID do evento (id da linha da outbox); igual em todos os retries; no replay, ver 5.4 (proposta) | `[09:25] Diego`, `[09:44] Diego`; reuso no replay: **[Proposta do autor — pendente de revisão]** |
| `X-Webhook-Id` | id do webhook cadastrado que originou o envio | `[09:44] Sofia`, `[09:45] Diego` |
| `X-Timestamp` | instante **do envio** (muda a cada tentativa); formato ISO 8601 em UTC | conteúdo: `[09:44] Diego`; formato: **[Proposta do autor — pendente de revisão]** |
| `X-Signature` | HMAC-SHA256 do corpo, em hexadecimal minúsculo; durante o grace period, duas assinaturas separadas por vírgula | algoritmo e header: `[09:20] Sofia`; codificação e formato duplo: **[Proposta do autor — pendente de revisão]** |

**Payload**

| Campo | Tipo | Valor | Origem |
| --- | --- | --- | --- |
| `event_id` | string (UUID) | igual a `X-Event-Id` | `[09:43] Diego` |
| `event_type` | string | `"order.status_changed"` (único tipo nesta fase) | `[09:43] Diego` |
| `timestamp` | string ISO 8601 | momento da mudança de status (fixo no snapshot) | `[09:43] Diego`; semântica: **[Proposta do autor — pendente de revisão]** |
| `order_id` | string (UUID) | `Order.id` | `[09:43] Diego`, `prisma/schema.prisma` |
| `order_number` | string | `Order.orderNumber` (formato `ORD-000123`, `reserveOrderNumber` em `src/modules/orders/order.service.ts`) | `[09:43] Diego` |
| `from_status` | string (`OrderStatus`) | status anterior | `[09:43] Diego` |
| `to_status` | string (`OrderStatus`) | novo status | `[09:43] Diego` |
| `customer_id` | string (UUID) | `Order.customerId` | `[09:43] Diego` |
| `total_cents` | inteiro | `Order.totalCents` | `[09:43] Diego` ("campos básicos da order tipo total_cents") |

Sem `items` (`[09:43] Diego`, `[09:44] Bruno`): quem precisar de detalhes consulta `GET /api/v1/orders/:id` (`src/modules/orders/order.routes.ts`). Outros "campos básicos" além de `total_cents` não foram listados na reunião e não entram.

### 6.9 Como o cliente valida a assinatura

A assinatura é HMAC-SHA256 **sobre o corpo do request** (`[09:22] Sofia`), calculada sobre os bytes exatos enviados. O `X-Timestamp` **não** entra no cálculo: a decisão literal foi "sobre o corpo", e a inclusão do timestamp não foi discutida. **[Proposta do autor — pendente de revisão]**, questão em aberto no RFC.

A documentação de integração para os clientes é do portal de desenvolvedor (`[09:40] Marcos`); aqui fica só o mínimo para implementar e testar. O cliente lê o corpo cru, calcula `HMAC-SHA256(secret, corpoCru)` em hexadecimal, aceita se for igual (em tempo constante) a qualquer uma das assinaturas de `X-Signature` separadas por vírgula, e deduplica por `X-Event-Id` (`[09:25] Diego`). `X-Timestamp` pode ser usado para recusar envios antigos ("se quiser", `[09:44] Diego`), mas, fora da assinatura, não protege contra adulteração.

```ts
import { createHmac, timingSafeEqual } from 'node:crypto';
export function isValidSignature(rawBody: Buffer, header: string, secret: string): boolean {
  const expected = Buffer.from(createHmac('sha256', secret).update(rawBody).digest('hex'));
  return header.split(',').some((sig) => {
    const received = Buffer.from(sig.trim());
    return received.length === expected.length && timingSafeEqual(received, expected);
  });
}
```

Do lado da plataforma (assinatura no novo módulo `webhooks`, função `signBody`, ver 11.2): `createHmac('sha256', secret).update(body).digest('hex')` para cada secret válida, unidas por `,`.

### 6.10 Semântica da resposta do cliente

| Resposta do cliente | Tratamento | Código registrado |
| --- | --- | --- |
| Qualquer `2xx` em até 10 s | sucesso; outbox `DELIVERED` | — |
| Sem resposta em 10 s | falha; retry (`[09:42] Diego`) | `WEBHOOK_DELIVERY_TIMEOUT` (nome: proposta, 7.3) |
| `3xx`, `4xx`, `5xx` | falha; retry | `WEBHOOK_DELIVERY_HTTP_ERROR` |
| Erro de DNS, conexão ou TLS | falha; retry | `WEBHOOK_DELIVERY_NETWORK_ERROR` |

Só o timeout como falha foi decidido na reunião (`[09:42] Diego`). Tratar 2xx como sucesso e todo o resto como falha retentável é **[Proposta do autor — pendente de revisão]**; quais respostas contam como falha é questão em aberto no RFC. O corpo da resposta é guardado truncado em `webhook_deliveries.responseBody` para atender "response" no histórico (`[09:34] Marcos`).

---

## 7. Matriz de erros

### 7.1 Erros da API (`WEBHOOK_*`)

Classes novas em `src/shared/errors/http-errors.ts`, exportadas por `src/shared/errors/index.ts`, ao lado de `InvalidStatusTransitionError` e `InsufficientStockError`, para seguir o padrão existente (`[09:28] Bruno`). O `errorMiddleware` já serializa qualquer `AppError` sem mudança (`[09:29] Bruno`). Mensagens em inglês, como as existentes.

| Código | HTTP | Quando ocorre | Classe | Mensagem | Origem |
| --- | --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | `:id` de webhook inexistente em PATCH, DELETE, rotate-secret e deliveries; replay de item cujo webhook foi removido | `WebhookNotFoundError extends AppError` (404) | `Webhook not found` | `[09:28] Bruno` |
| `WEBHOOK_INVALID_URL` | 400 | `url` não parseável ou com protocolo diferente de `https:` | `WebhookInvalidUrlError extends BadRequestError` | `Webhook URL must be a valid https URL` | código: `[09:28] Bruno`; regra: `[09:23] Sofia` |
| `WEBHOOK_SECRET_REQUIRED` | — | **Não emitido** neste desenho: a secret é gerada pela plataforma (`[09:31] Marcos`), o cliente nunca a envia e a coluna é obrigatória. Citado antes dessa definição; fica reservado | — | — | `[09:28] Bruno`; destino: **[Proposta do autor — pendente de revisão]** |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `:id` inexistente no replay | `WebhookDeadLetterNotFoundError extends AppError` (404) | `Dead letter entry not found` | **[Proposta do autor — pendente de revisão]** |

Por que `WEBHOOK_NOT_FOUND` não usa `NotFoundError`: em `src/shared/errors/http-errors.ts`, `NotFoundError` recebe só o nome do recurso e fixa o código `NOT_FOUND`. Para emitir `WEBHOOK_NOT_FOUND`, a classe estende `AppError` direto com status 404. Já `BadRequestError` aceita código por parâmetro, como `ConflictError` faz em `InvalidStatusTransitionError`.

Por que `WEBHOOK_INVALID_URL` não sai do `validate()`: `src/middlewares/validate.middleware.ts` converte todo `ZodError` em `ValidationError` com código fixo `VALIDATION_ERROR`. Para manter o código citado na reunião sem alterar o middleware compartilhado, o schema da rota valida a forma do body e o service aplica `httpsUrlSchema.safeParse(url)` (regra Zod, como pediu `[09:23] Sofia`), lançando `WebhookInvalidUrlError`. **[Proposta do autor — pendente de revisão]**

Os services precisam checar a existência do webhook antes de `update`/`delete`: se deixarem o Prisma lançar `P2025`, o `errorMiddleware` devolve o genérico `NOT_FOUND`, não `WEBHOOK_NOT_FOUND`.

### 7.2 Códigos existentes reutilizados

| Código | HTTP | Quando | Origem |
| --- | --- | --- | --- |
| `VALIDATION_ERROR` | 400 | body, query ou params fora do schema Zod | `src/middlewares/validate.middleware.ts` |
| `UNAUTHORIZED` | 401 | sem token, token inválido ou expirado | `src/middlewares/auth.middleware.ts` |
| `FORBIDDEN` | 403 | replay por usuário não `ADMIN` | `requireRole` em `src/middlewares/auth.middleware.ts` |
| `NOT_FOUND` | 404 | customer inexistente em 6.1 e 6.2 (`NotFoundError('Customer')`) | `src/shared/errors/http-errors.ts` |
| `INTERNAL_SERVER_ERROR` | 500 | erro não tratado | `src/middlewares/error.middleware.ts` |

### 7.3 Erros internos do worker (estado e log, não HTTP)

O worker não passa pelo pipeline do Express, então nada aqui vira resposta HTTP nem é `AppError`. Os comportamentos vêm da reunião; **todos os nomes de código desta tabela são [Proposta do autor — pendente de revisão]** (a reunião só nomeou `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED`, `[09:28] Bruno`).

| Código | Quando ocorre | Efeito | Origem |
| --- | --- | --- | --- |
| `WEBHOOK_DELIVERY_TIMEOUT` | sem resposta em 10 s (`AbortSignal.timeout`) | falha, retry | comportamento: `[09:42] Diego`; nome do código: **[Proposta do autor — pendente de revisão]** |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | resposta fora de 2xx | falha, retry | **[Proposta do autor — pendente de revisão]** |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | DNS, conexão recusada, erro de TLS | falha, retry | **[Proposta do autor — pendente de revisão]** |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | corpo acima de 64 KB | não envia; outbox `FAILED` e DLQ direto (5.2 passo 5) | comportamento: `[09:23] Sofia`, `[09:24] Larissa`; nome do código e destino DLQ: **[Proposta do autor — pendente de revisão]** |
| `WEBHOOK_RETRIES_EXHAUSTED` | 6ª falha | outbox `FAILED`, item na DLQ | comportamento: `[09:15] Diego`, `[09:18] Diego`; nome do código: **[Proposta do autor — pendente de revisão]** |

Onde cada código é gravado (**[Proposta do autor — pendente de revisão]**):

| Código | `webhook_deliveries.errorCode` | `webhook_outbox.lastError` | `webhook_dead_letter.reason` | Log |
| --- | --- | --- | --- | --- |
| `WEBHOOK_DELIVERY_TIMEOUT`, `_HTTP_ERROR`, `_NETWORK_ERROR` | sim, na linha da tentativa | sim, enquanto houver retry | como detalhe da última falha, após o prefixo `WEBHOOK_RETRIES_EXHAUSTED` | `webhook_delivery_failed` |
| `WEBHOOK_RETRIES_EXHAUSTED` | não (a 6ª tentativa grava o código da falha real) | sim, ao virar `FAILED` | sim, como prefixo | `webhook_moved_to_dead_letter` |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | não (não há tentativa HTTP) | sim, ao virar `FAILED` | sim, como prefixo | `webhook_moved_to_dead_letter` |

O cliente vê os três primeiros no histórico de entregas (6.6). `WEBHOOK_RETRIES_EXHAUSTED` e `WEBHOOK_PAYLOAD_TOO_LARGE` ficam na DLQ e nos logs, acessíveis ao time.

Erros de infraestrutura do worker (por exemplo, MySQL indisponível) não têm código `WEBHOOK_*`: são logados como `worker_poll_failed` com o `err` original, e o ciclo seguinte tenta de novo.

---

## 8. Estratégias de resiliência

| Situação | Comportamento | Origem |
| --- | --- | --- |
| Endpoint do cliente lento | Timeout de 10 s por chamada; estouro = falha + retry | `[09:42] Diego` |
| Endpoint do cliente fora do ar | 1 envio + 5 retentativas em 1m/5m/30m/2h/12h; depois DLQ | `[09:15] Diego`, `[09:17] Larissa`, [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| Falha permanente | DLQ em `webhook_dead_letter` com payload, motivo e timestamp | `[09:18] Diego` |
| Fallback | **Replay manual** por ADMIN. Aviso por e-mail ficou para a próxima fase | `[09:18] Diego`, `[09:48] Larissa` |
| Duplicidade | At-least-once; `X-Event-Id` estável em retries e replay; deduplicação no cliente | `[09:24] Diego`, `[09:25] Diego`; reuso no replay: **[Proposta do autor — pendente de revisão]** (ver 5.4) |
| Falha ao gravar na outbox | Rollback da mudança de status inteira | `[09:40] Bruno` |
| Worker caído ou em deploy | Eventos acumulam como `PENDING` sem perda; ao voltar, processa em ordem de `createdAt`. A API não é afetada | acúmulo sem perda: [ADR-001](./adrs/ADR-001-outbox-transacional-no-mysql.md), [ADR-002](./adrs/ADR-002-worker-separado-com-polling.md); isolamento da API: `[09:11] Diego` |
| Worker morto no meio de um envio | Linha presa em `PROCESSING` volta a `PENDING` no start (5.6); pode haver reenvio | **[Proposta do autor — pendente de revisão]** |
| API reiniciando | Worker não é afetado (processo separado) | `[09:11] Diego` |
| MySQL indisponível | A API já não consegue mudar status (mesma transação), então não há evento perdido nem status sem evento. O worker loga `worker_poll_failed` e tenta no próximo ciclo de 2 s, sem encerrar o processo | consequência de [ADR-001](./adrs/ADR-001-outbox-transacional-no-mysql.md); comportamento do worker: **[Proposta do autor — pendente de revisão]** |
| Falha ao persistir o resultado depois do envio | A linha continua `PROCESSING` até o próximo start do worker: o ciclo só seleciona `PENDING`, então ela não é reenviada antes disso (o erro cai em `worker_poll_failed` e o worker segue). No start, a recuperação de 5.6 a devolve a `PENDING` e ela é reenviada (at-least-once) | **[Proposta do autor — pendente de revisão]** |
| Backlog grande | Lotes pequenos e índices em `status` e `createdAt`; arquivamento fora do escopo | `[09:08] Diego` |
| Ordem | Por `order_id`, com um único worker, nos envios iniciais; retries podem reordenar (5.3) | ordem por `order_id` com um único worker: `[09:12] Diego`, `[09:13] Larissa`; restrição aos envios iniciais / não bloquear eventos posteriores: **[Proposta do autor — pendente de revisão]** (5.3) |
| Volume alto para um cliente | Sem rate limiting nesta fase; observar | `[09:39] Larissa` |

Não há circuit breaker, desativação automática de endpoint nem jitter: nada disso foi discutido.

---

## 9. Observabilidade

Nenhuma ferramenta nova: logs com o Pino existente (`[09:29] Bruno`, "Não vamos botar nada novo") e métricas derivadas das tabelas.

### 9.1 Métricas

Derivadas por consulta SQL às tabelas novas e por contadores nos logs do worker. Não há biblioteca de métricas no projeto (`package.json`), e introduzir uma está fora do escopo. Todas as métricas abaixo são **[Proposta do autor — pendente de revisão]**; as que medem objetivos da reunião indicam a origem.

| Métrica | Como obter | Relação |
| --- | --- | --- |
| Backlog da outbox | `COUNT(*)` em `webhook_outbox` por `status` | volume (`[09:07] Bruno`) |
| Idade do evento pendente mais antigo | `NOW(3) - MIN(nextAttemptAt)` com `status = 'PENDING' AND nextAttemptAt <= NOW(3)`. No envio inicial `nextAttemptAt` = momento da inserção; em retries e replay conta só o atraso desde que a linha venceu, sem inflar com o `createdAt` antigo | OT-01 (< 10 s, `[09:02] Marcos`) |
| Latência até o 1º envio | início do primeiro envio por `outboxId` menos `webhook_outbox.createdAt`. Como `webhook_deliveries.createdAt` é gravado depois da resposta (5.2, passo 9), o início é `MIN(TIMESTAMPADD(MICROSECOND, -durationMs * 1000, webhook_deliveries.createdAt))`. Não filtrar por `attempt = 1`: o replay zera `attempts` (5.4) e geraria um segundo "1º envio" | OT-01 |
| Taxa de sucesso | `success` em `webhook_deliveries` por janela e por `webhookId` | saúde por cliente |
| Tempo de resposta do cliente | distribuição de `durationMs` (p50/p95) | "tempo de resposta" (`[09:34] Marcos`) |
| Timeouts | `COUNT(*)` com `errorCode = 'WEBHOOK_DELIVERY_TIMEOUT'` | OT-04 |
| Tamanho da DLQ | `COUNT(*)` em `webhook_dead_letter` por janela de `failedAt`; pendentes de replay = `webhook_outbox` com `status = 'FAILED'` | [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| Envios por customer por minuto | `webhook_deliveries` juntando `webhooks.customerId`, agrupado por minuto | insumo para decidir rate limiting (`[09:39] Larissa`) |
| Lote processado | log `webhook_batch_processed` com `size`, `delivered`, `failed`, `movedToDeadLetter`, `durationMs` | saúde do worker |

Exemplo (colunas em camelCase, como no schema atual):

```sql
SELECT TIMESTAMPDIFF(SECOND, MIN(nextAttemptAt), NOW(3)) AS oldest_pending_seconds
FROM webhook_outbox
WHERE status = 'PENDING' AND nextAttemptAt <= NOW(3);
```

### 9.2 Logs

Logger: `logger` de `src/shared/logger/index.ts` (Pino, JSON, `timestamp` ISO). Nomes de evento em `snake_case`, seguindo `server_started`, `http_request` e `shutdown_initiated` (`src/server.ts`, `src/middlewares/request-logger.middleware.ts`). No worker, `logger.child({ component: 'webhook-worker' })`. **[Proposta do autor — pendente de revisão]** para nomes e campos abaixo.

| Evento | Nível | Onde | Campos |
| --- | --- | --- | --- |
| `worker_started` | info | worker | `pollIntervalMs`, `batchSize` |
| `worker_stuck_events_recovered` | info/warn | worker | `recovered` |
| `webhook_batch_processed` | info (debug se vazio) | worker | `size`, `delivered`, `failed`, `movedToDeadLetter`, `durationMs` |
| `webhook_delivery_succeeded` | info | worker | `eventId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `durationMs` |
| `webhook_delivery_failed` | warn | worker | os mesmos + `errorCode`, `nextAttemptAt` |
| `webhook_moved_to_dead_letter` | error | worker | `deadLetterId`, `eventId`, `webhookId`, `orderId`, `errorCode`, `attempts` |
| `worker_poll_failed` | error | worker | `err` |
| `shutdown_initiated` / `bootstrap_failed` | info / fatal | worker | `signal` / `err` (mesmos nomes de `src/server.ts`) |
| `webhook_dead_letter_replayed` | info | API | `deadLetterId`, `eventId`, `webhookId`, `userId`, `requestId` (auditoria, `[09:36] Sofia`) |
| `webhook_secret_rotated` | info | API | `webhookId`, `customerId`, `userId`, `requestId` |

O que **não** logar: `secret`, `previousSecret`, o valor de `X-Signature`, o payload e o corpo de resposta do cliente (estes dois ficam nas tabelas).

**Redact** **[Proposta do autor — pendente de revisão]**: os `redactPaths` atuais de `src/shared/logger/index.ts` cobrem `authorization`, `cookie`, `password`, `passwordHash`, `token` e `accessToken`, mas não `secret`. A proposta é acrescentar `secret`, `*.secret`, `previousSecret` e `*.previousSecret` à lista, uma linha de configuração do logger existente, sem dependência nova. A reunião não tratou do log da plataforma; a motivação é o caso citado em `[09:22] Diego`, de um cliente que vazou a secret no log da aplicação dele.

### 9.3 Tracing

Tracing distribuído (OpenTelemetry ou similar) **não foi discutido** e não faz parte desta fase. A correlação é feita com identificadores que já existem ou que a feature cria:

- **`X-Request-Id`**: o `requestLogger` (`src/middlewares/request-logger.middleware.ts`) gera ou propaga esse header e o expõe em `req.id`; os logs da API (incluindo `webhook_dead_letter_replayed`) levam `requestId`.
- **`event_id` / `X-Event-Id`**: chave que liga a linha da outbox, cada tentativa em `webhook_deliveries`, o item da DLQ, os logs do worker e o request recebido pelo cliente, que pode citá-lo em contato com o suporte. **[Proposta do autor — pendente de revisão]**, como registrado em [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).
- **`orderId`**: liga o evento à mudança de status em `order_status_history` (mesmo `orderId`, `changedAt` próximo do `createdAt` da outbox). O `requestId` da mudança de status não é gravado na outbox, porque a assinatura `publishWebhookEvent(tx, order, fromStatus, toStatus)` acordada em `[09:41] Bruno` não o recebe.

---

## 10. Segurança

| Tema | Especificação | Origem |
| --- | --- | --- |
| Assinatura | HMAC-SHA256 do corpo em `X-Signature` | `[09:20] Sofia`, `[09:22] Sofia` |
| Secret por endpoint | Uma secret por webhook, nunca global | `[09:21] Sofia` |
| Geração | Pela plataforma: `randomBytes(32).toString('hex')` de `node:crypto` (64 caracteres) | geração pela plataforma: `[09:31] Marcos`; algoritmo e tamanho: **[Proposta do autor — pendente de revisão]** |
| Exibição | Secret devolvida na criação (`[09:31] Marcos`) e na rotação; nenhuma outra resposta a devolve (listagem, edição, histórico). Exibir só nesses dois momentos não foi dito na reunião | **[Proposta do autor — pendente de revisão]** |
| Rotação | Via API; anterior válida por 24 h; assinatura dupla no período | `[09:21] Sofia`; assinatura dupla: **[Proposta do autor — pendente de revisão]** |
| HTTPS | `url` precisa ser `https`; `http` é recusado com erro de validação | `[09:23] Sofia` |
| Roles | CRUD, rotação e histórico: qualquer role autenticada, por enquanto; replay: `ADMIN` com log de quem executou | `[09:36] Sofia`, `[09:36] Larissa`, `[09:37] Sofia` |
| Revisão | Pelo menos 2 dias úteis de revisão de segurança antes do deploy, focada em HMAC e geração de secret | `[09:46] Sofia`, `[09:49] Sofia` |

Riscos conhecidos, registrados sem solução inventada:

1. **Sem vínculo usuário↔customer.** `User` não tem `customerId` em `prisma/schema.prisma`; "usuários que representam o cliente" (`[09:32] Marcos`) não existem no schema. Qualquer usuário autenticado pode criar, ver, editar, remover e rotacionar webhooks de qualquer customer, e ler o histórico de entregas. Aceito "por enquanto" (`[09:37] Sofia`).
2. **Secret em repouso.** O HMAC exige a secret original, então ela não pode ser guardada como hash. Neste documento fica em texto puro em `webhooks.secret`/`previousSecret`. A proteção em repouso não foi discutida e fica para a revisão da Sofia (`[09:46] Sofia`).
3. **Secret em logs.** Mitigação proposta: redact (9.2, proposta) e nunca logar o objeto do webhook.
4. **`X-Timestamp` fora da assinatura.** Com a assinatura só sobre o corpo (`[09:22] Sofia`), o timestamp pode ser alterado por quem captura o request; a proteção contra replay depende da deduplicação por `X-Event-Id`.

---

## 11. Integração com o sistema existente

### 11.1 Arquivos existentes e como cada um se integra

| Arquivo (real) | Integração |
| --- | --- |
| `src/modules/orders/order.service.ts` | `changeStatus` ganha uma chamada a `publishWebhookEvent(tx, order, from, to)` dentro do `$transaction`, logo após `tx.orderStatusHistory.create` e antes do `findUnique` final (trecho abaixo). O construtor `OrderService(orders, prisma)` **não muda**: a função é importada, não injetada (`[09:41] Diego`). `create()` não muda (evento de criação não decidido). |
| `src/modules/orders/order.status.ts` | Referência dos status válidos para `events`: a união de `allowedTransitions(status)` (função exportada; o mapa `transitions` é interno) dá `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`, que os schemas do módulo `webhooks` declaram como lista literal. Sem alteração. |
| `src/modules/orders/order.schemas.ts` | Modelo para os schemas do módulo `webhooks`: `z.nativeEnum(OrderStatus)` / `z.enum`, `z.string().uuid()` nos params. Sem alteração. |
| `src/modules/orders/order.controller.ts` e `src/modules/customers/customer.controller.ts` | Modelo do `WebhookController`: handlers `RequestHandler` com `try/catch` e `next(err)`, status 200/201/204. Sem alteração. |
| `src/modules/orders/order.repository.ts` | Modelo do `WebhookRepository` (recebe `PrismaClient`; listagem com `$transaction([findMany, count])`). Sem alteração. |
| `src/shared/errors/app-error.ts` | Base das novas classes `Webhook*Error` (`message`, `statusCode`, `errorCode`, `details`). Sem alteração. |
| `src/shared/errors/http-errors.ts` | Recebe as 3 classes novas da seção 7.1. `NotFoundError` não serve para `WEBHOOK_NOT_FOUND` porque fixa o código `NOT_FOUND`; `BadRequestError` é estendida com código próprio, como `InvalidStatusTransitionError` faz com `ConflictError`. `NotFoundError('Customer')` é reutilizado. |
| `src/shared/errors/index.ts` | Exporta as classes novas no barrel. |
| `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas novas; `requireRole('ADMIN')` no replay (`[09:36] Larissa`); `req.user.id` alimenta o log de auditoria. Sem alteração. |
| `src/middlewares/error.middleware.ts` | Serializa os `AppError` novos no formato `{ error: { code, message, details } }` **sem alteração** (`[09:29] Bruno`). Não atende o worker, que trata e loga os próprios erros. |
| `src/middlewares/validate.middleware.ts` | `validate({ body, params, query })` com os schemas do módulo `webhooks`. Sem alteração (ver 7.1 sobre `WEBHOOK_INVALID_URL`). |
| `src/middlewares/request-logger.middleware.ts` | Fornece `req.id` (`X-Request-Id`) para os logs de replay e rotação. Sem alteração. |
| `src/shared/http/response.ts` | `paginated()` na listagem de webhooks. Sem alteração. |
| `src/shared/logger/index.ts` | Logger do módulo e do worker. **Alteração** **[Proposta do autor — pendente de revisão]**: incluir `secret`, `*.secret`, `previousSecret`, `*.previousSecret` em `redactPaths` (motivação: `[09:22] Diego`; ver 9.2). |
| `src/config/database.ts` | O worker chama `createPrismaClient()` para ter instância própria (`[09:30] Bruno`). Sem alteração. Observação: importar o módulo também instancia o singleton `prisma`; como o Prisma conecta sob demanda, o singleton não usado no worker não abre conexões. |
| `src/config/env.ts` | Reutilizado pelo worker sem alteração. O schema exige `JWT_SECRET` mesmo no worker, que não o usa; o worker roda com o mesmo `.env` da API. |
| `src/server.ts` | Modelo do novo entry-point do worker (`[09:11] Larissa`); do código vêm `bootstrap()`, `SIGINT`/`SIGTERM`, `prisma.$disconnect()` e `bootstrap_failed`. Sem alteração. |
| `src/routes/index.ts` | `Controllers` ganha `webhooks: WebhookController`; `buildApiRouter` monta `router.use('/customers/:customerId/webhooks', ...)` (router com `mergeParams: true`), `router.use('/webhooks', ...)` e `router.use('/admin/webhooks', ...)` (conforme proposta de §6.0). A rota aninhada não conflita com `buildCustomerRouter`, cujas rotas (`/`, `/:id`) não casam com `/:id/webhooks`. |
| `src/app.ts` | `buildControllers` instancia `WebhookRepository(prisma)` → `WebhookService(repository, prisma)` → `WebhookController(service)`, como os demais módulos. `buildApp` não muda. |
| `src/modules/users/user.routes.ts` | Exemplo do encadeamento `authenticate, requireRole('ADMIN'), validate(...)` usado no router admin. Sem alteração. |
| `prisma/schema.prisma` | Enum `WebhookOutboxStatus`, models `Webhook`, `WebhookOutbox`, `WebhookDelivery`, `WebhookDeadLetter` e relação inversa `webhooks Webhook[]` em `Customer` (seção 4). Nenhuma relação nova com `Order` ou `User`. |
| `prisma/migrations/` | Nova migration aditiva gerada por `npm run db:migrate`. |
| `package.json` | Novo script `worker` (`npm run worker`, `[09:11] Larissa`), espelhando `start`: o mesmo `node --env-file=.env`, apontando para a saída compilada do novo entry-point do worker em vez da de `src/server.ts`. O `build` existente (`tsconfig.build.json`, `include: src/**/*.ts`) já compila o novo entry-point, que fica em `src/` como `src/server.ts`. |
| `tests/setup.ts` | O `beforeEach` passa a limpar `webhookDeadLetter`, `webhookDelivery`, `webhookOutbox` e `webhook` antes de `customer.deleteMany()`. |
| `tests/helpers/factories.ts` | Novo helper `createTestWebhook(customerId, overrides)`; `bootstrapAuthenticatedUser('ADMIN' \| 'OPERATOR')` já cobre os testes de role do replay. |
| `tests/orders.test.ts` | Continua passando sem mudança: sem webhooks cadastrados, `publishWebhookEvent` só faz um `SELECT` e retorna. |

Trecho de `changeStatus` após a alteração (ilustrativo; só a linha marcada é nova):

```ts
// src/modules/orders/order.service.ts
// + import de publishWebhookEvent do módulo webhooks (novo): função importada, não injetada

  async changeStatus(id: string, input: UpdateOrderStatusInput, userId: string): Promise<OrderWithRelations> {
    return this.prisma.$transaction(async (tx) => {
      const order = await tx.order.findUnique({ where: { id }, include: { items: true } });
      if (!order) throw new NotFoundError('Order');
      const from = order.status;
      const to = input.toStatus;
      // ...validações e débito/reposição de estoque, como hoje

      await tx.order.update({ where: { id }, data: { status: to } });
      await tx.orderStatusHistory.create({
        data: { orderId: id, fromStatus: from, toStatus: to, changedById: userId, reason: input.reason ?? null },
      });

      await publishWebhookEvent(tx, order, from, to); // NOVO: mesma transação ([09:40] Bruno, [09:41] Bruno)

      const refreshed = await tx.order.findUnique({ /* include como hoje */ });
      return refreshed!;
    });
  }
```

### 11.2 Arquivos novos

Os componentes novos formam um novo módulo `webhooks` dentro de `src/modules/`, com a mesma estrutura de `src/modules/orders/` (controller, service, repository, routes, schemas) (`[09:27] Bruno`), mais o novo entry-point do worker. Os nomes de arquivo seguirão a convenção de `src/modules/orders/`; este documento cita os componentes, não os arquivos, porque eles ainda não existem no repositório.

| Componente | Conteúdo |
| --- | --- |
| Entry-point do worker | Novo entry-point no mesmo molde de `src/server.ts`, executado por `npm run worker` (5.6) (`[09:11] Larissa`) |
| Routes do módulo webhooks | `buildCustomerWebhookRouter`, `buildWebhookRouter`, `buildWebhookAdminRouter` |
| Controller do módulo webhooks | `WebhookController` (create, list, update, delete, rotateSecret, listDeliveries, replayDeadLetter) |
| Service do módulo webhooks | Regras de negócio da API: validação de https, geração e rotação de secret, replay |
| Repository do módulo webhooks | Acesso a `webhooks`, `webhook_deliveries`, `webhook_dead_letter` |
| Schemas do módulo webhooks | Schemas Zod (`httpsUrlSchema`, create, update, params, query) |
| Publicador de eventos do módulo webhooks | `publishWebhookEvent` e `buildWebhookPayload` (5.1) |
| Processador do worker, dentro do novo módulo | `WebhookWorker` (5.2 a 5.6) (`[09:28] Bruno`) |
| Assinatura do módulo webhooks | `generateSecret()`, `signBody(body, secrets)` |
| Constantes do módulo webhooks | Constantes da seção 5.0 |
| Novos arquivos de teste em `tests/`, no padrão de `tests/orders.test.ts` | Testes da API, do worker e da assinatura (seção 13) |

Publicador, assinatura e constantes são componentes além das cinco camadas citadas na reunião. **[Proposta do autor — pendente de revisão]**

---

## 12. Dependências e compatibilidade

**Sem dependências novas** (`[09:29] Bruno`, `[09:30] Larissa`). Conferido em `package.json`:

| Necessidade | Atendida por | Observação |
| --- | --- | --- |
| Cliente HTTP | `fetch` global do Node | `engines.node >= 20`; tipos em `@types/node` 20.17.6 |
| Timeout de 10 s | `AbortSignal.timeout()` | nativo no Node 20 |
| HMAC-SHA256, secret aleatória, comparação segura | `node:crypto` (`createHmac`, `randomBytes`, `timingSafeEqual`) | módulo nativo |
| UUID do evento | pacote `uuid` 11 | já usado em `src/middlewares/request-logger.middleware.ts` |
| ORM, `Json`, `createMany` em MySQL | `@prisma/client` / `prisma` 5.22.0 | suportados em MySQL |
| Validação | `zod` 3.23.8 | |
| Logs | `pino` 9.5.0 | |
| Testes | `vitest` 2.1.4, `supertest` 7.0.0 | |

Compatibilidade:

- **Migração aditiva**: só cria tabelas e um enum; nenhuma coluna existente muda. A relação `Customer.webhooks` é só do lado do Prisma.
- **Nada muda para quem não cadastra webhook**: `changeStatus` faz um `SELECT` a mais e não insere nada; respostas e códigos de erro dos endpoints existentes ficam iguais.
- **`DELETE /api/v1/orders/:id` não é afetado**: a outbox não tem FK para `orders` (4.1).
- **`DELETE /api/v1/customers/:id`**: webhooks, outbox e entregas saem em cascata; itens de DLQ ficam. **[Proposta do autor — pendente de revisão]**: decorre da escolha de `onDelete: Cascade` e da DLQ sem FK em 4.1. O comportamento existente para customers com pedidos não muda: `CustomerService.delete` (`src/modules/customers/customer.service.ts`) chama `prisma.customer.delete` (`src/modules/customers/customer.repository.ts`), e a FK `orders_customerId_fkey` é `ON DELETE RESTRICT` (`prisma/migrations/20260519182739_init/migration.sql`), então customer com pedidos continua sem poder ser removido, e nesse caso nada é apagado em cascata.
- **Transação de `changeStatus`**: ganha um `SELECT` e, quando há interessados, um `INSERT` em lote. O timeout padrão de transações interativas do Prisma (5 s) não é alterado.
- **Ordem de deploy**: migration → API → worker (`npm run build` + `npm run worker`). Com a API nova e o worker parado, os eventos se acumulam como `PENDING` sem perda, porque a outbox é gravada na transação e lida por um worker separado (`[09:06] Diego`). A ordem não foi discutida na reunião: **[Proposta do autor — pendente de revisão]**.
- **Rollback**: parar o worker e reverter a chamada a `publishWebhookEvent` em `changeStatus`, único ponto de integração com pedidos (`[09:41] Bruno`); as tabelas novas podem ficar sem prejuízo. O procedimento não foi discutido na reunião: **[Proposta do autor — pendente de revisão]**.

---

## 13. Estratégia de testes

Segue a convenção de `tests/`: Vitest + Supertest contra MySQL real (`vitest.config.ts` com `singleFork` e `fileParallelism: false`), limpeza em `tests/setup.ts`, factories em `tests/helpers/factories.ts`, asserts em `res.status` e `res.body.error.code` (como `tests/orders.test.ts`). Os testes da feature ficam em novos arquivos de teste em `tests/`, no padrão de `tests/orders.test.ts`. Testes ponta a ponta estão na estimativa do time (`[09:46] Larissa`).

### 13.1 Unitários (sem HTTP)

- Assinatura (novo arquivo de teste em `tests/`, no padrão de `tests/orders.test.ts`): assinatura de um corpo conhecido bate com HMAC-SHA256 de referência; com duas secrets, `X-Signature` traz as duas na ordem nova, anterior; `generateSecret()` gera 64 caracteres hex distintos.
- `buildWebhookPayload`: contém exatamente os campos de 6.8, em snake_case, sem `items`; `event_id` igual ao id passado.
- Agenda de retry: para `n` de 1 a 5, `nextAttemptAt = falha + RETRY_DELAYS_MS[n - 1]`; `n = 6` vai para a DLQ.

### 13.2 Integração da API (novo arquivo de teste em `tests/`)

- POST cria com 201, devolve `secret`; GET lista sem `secret`.
- POST com `url` `http://` → 400 `WEBHOOK_INVALID_URL`; `events` vazio ou com `PENDING` → 400 `VALIDATION_ERROR`; customer inexistente → 404 `NOT_FOUND`; sem token → 401 `UNAUTHORIZED`.
- PATCH, DELETE, rotate-secret e deliveries com id inexistente → 404 `WEBHOOK_NOT_FOUND`.
- DELETE → 204, remoção em cascata da outbox e das entregas do webhook; itens de DLQ preservados.
- rotate-secret → nova `secret`, `previousSecretExpiresAt` ≈ agora + 24 h, `previousSecret` = secret anterior no banco.
- Replay: OPERATOR → 403 `FORBIDDEN`; ADMIN → 200, outbox volta a `PENDING` com `attempts = 0` e log com `userId`; segundo replay com a linha já `PENDING` → 200 sem alteração; id inexistente → 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND`; webhook removido → 404 `WEBHOOK_NOT_FOUND`.
- deliveries devolve no máximo 100 itens, do mais recente ao mais antigo.

### 13.3 Integração com pedidos

- `PATCH /api/v1/orders/:id/status` PENDING → PAID com webhook interessado em `PAID` cria 1 linha `PENDING` em `webhook_outbox` com payload snapshot correto.
- Sem webhook interessado (ou com webhook `active = false`) não cria linha.
- Dois webhooks interessados do mesmo customer criam 2 linhas com `event_id` distintos.
- Transição inválida (409 `INVALID_STATUS_TRANSITION`) não cria linha.
- Atomicidade: forçar erro na inserção da outbox (por exemplo, com `vi.mock` do publicador do módulo `webhooks` fazendo `publishWebhookEvent` lançar erro) deixa o pedido no status anterior e sem linha em `order_status_history`.
- `tests/orders.test.ts` passa sem alteração.

### 13.4 Worker (novo arquivo de teste em `tests/`)

`WebhookWorker.runOnce()` com `send` e `now` injetados, sem rede real (a URL `https` não é chamada):

- 2xx → `DELIVERED` e 1 linha de entrega com `success = true`.
- 500 → `PENDING`, `attempts = 1`, `nextAttemptAt = now + 1 min`, `errorCode = WEBHOOK_DELIVERY_HTTP_ERROR`.
- Abort por timeout → `WEBHOOK_DELIVERY_TIMEOUT`.
- Sexta falha → `FAILED` e 1 linha em `webhook_dead_letter` com payload e `reason`.
- Linha com `nextAttemptAt` futuro não é selecionada.
- Ordem: duas linhas do mesmo pedido saem em ordem de `createdAt`.
- Headers: `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp`, `X-Signature`, `Content-Type` presentes; assinatura confere com a secret; durante o grace period, duas assinaturas; após `previousSecretExpiresAt`, uma.
- Payload acima de 64 KB (fixture gravada direto no banco) → DLQ sem chamar `send` e sem linha em `webhook_deliveries`.
- Lote cheio → nova leitura sem esperar `POLL_INTERVAL_MS`; lote incompleto → espera.
- `recoverStuck()` devolve linhas `PROCESSING` para `PENDING`.

---

## 14. Critérios de aceite técnicos

- [ ] Migration aditiva aplicada com os 4 models e o enum da seção 4; `npm run db:migrate` e `npm test` passam em banco limpo (sujeito à aprovação da proposta em §4.1).
- [ ] `changeStatus` chama `publishWebhookEvent` com o `tx` da transação; um erro na outbox faz rollback do status, do histórico e do estoque (teste 13.3).
- [ ] Linha de outbox criada só para webhooks ativos do customer cujo `events` contém o novo status, uma por webhook interessado (sujeito à aprovação da proposta em §4.1); payload com os campos de 6.8 e sem `items`.
- [ ] `npm run worker` sobe um processo separado com PrismaClient próprio, faz polling a cada 2 s e processa em ordem de `createdAt`; com lote cheio, lê de novo sem esperar (sujeito à aprovação da proposta em §5.2, passo 11).
- [ ] Envio com timeout de 10 s; 2xx marca `DELIVERED` (sujeito à aprovação da proposta em §6.10); falha reagenda em 1m/5m/30m/2h/12h (intervalos medidos a partir da falha, §5.3); a 6ª falha grava na `webhook_dead_letter` com payload, motivo e timestamp.
- [ ] Headers `Content-Type`, `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp`, `X-Signature` em todo envio; `X-Event-Id` igual a `event_id` e estável entre tentativas.
- [ ] `X-Signature` verificável com HMAC-SHA256 do corpo cru e a secret do webhook.
- [ ] Durante 24 h após a rotação, `X-Signature` verificável também com a secret anterior (sujeito à aprovação da proposta em §5.5, assinatura dupla).
- [ ] URL não `https` recusada com 400 `WEBHOOK_INVALID_URL`.
- [ ] Corpo acima de 64 KB não é enviado; vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` (sujeito à aprovação da proposta em §5.2, passo 5).
- [ ] Os 7 endpoints da seção 6 respondem com os status e códigos documentados (sujeito à aprovação da proposta de paths em §6.0); `secret` só aparece nas respostas de criação e rotação (sujeito à aprovação da proposta em §10, "Exibição").
- [ ] Replay exige `ADMIN` (403 para OPERATOR), recoloca o evento como `PENDING` e gera log de auditoria com `userId` (nome `webhook_dead_letter_replayed`: **[Proposta do autor — pendente de revisão]**, §9.2).
- [ ] Histórico devolve no máximo 100 entregas com sucesso/falha, payload, resposta e tempo de resposta.
- [ ] Worker recupera linhas `PROCESSING` no start e encerra com `SIGTERM`/`SIGINT` depois do envio em curso, chamando `$disconnect()` (sujeito à aprovação da proposta em §5.6).
- [ ] `redactPaths` cobre `secret` e `previousSecret`; nenhum log contém secret ou assinatura. **[Proposta do autor — pendente de revisão]** (sujeito à aprovação da proposta em §9.2).
- [ ] `src/middlewares/error.middleware.ts` sem alteração; nenhuma dependência nova em `package.json` além do script `worker`.
- [ ] `tests/orders.test.ts` passa sem alteração.
- [ ] Revisão de segurança da Sofia concluída, com pelo menos 2 dias úteis antes do deploy (`[09:46] Sofia`).

---

## 15. Riscos e mitigação

| Risco | Impacto | Mitigação | Origem |
| --- | --- | --- | --- |
| Cliente lento segura o worker único e sequencial: com lote de 10 e timeout de 10 s, um ciclo pode levar ~100 s e atrasar todos os clientes | Latência acima de 10 s para outros clientes | Timeout de 10 s; métrica de idade do pendente mais antigo (9.1); múltiplos workers ficaram para o futuro | `[09:42] Diego`, `[09:13] Diego`; cálculo do autor |
| Throughput limitado: worker único e sequencial | Backlog cresce em picos | Lote cheio dispara nova leitura sem esperar 2 s (5.2, proposta); métrica de backlog; revisar lote ou escala com o time | `[09:08] Diego`, `[09:13] Diego` |
| Reenvio de evento já recebido (timeout, queda do worker, replay) | Cliente processa duas vezes se não deduplicar | `X-Event-Id` estável (no replay, reuso do mesmo id: **[Proposta do autor — pendente de revisão]**, 5.4); documentação no portal | `[09:24] Diego`, `[09:26] Marcos` |
| Retry reordena eventos do mesmo pedido | Cliente recebe SHIPPED antes de PROCESSING | Limitação documentada; `from_status`/`to_status` no payload permitem detectar | `[09:12] Diego`, [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| Erro em `publishWebhookEvent` bloqueia a mudança de status | Operação de pedidos falha por causa de webhook | Função mínima (1 `SELECT` + 1 `createMany`); testes de atomicidade e de não regressão | `[09:40] Bruno` |
| Vazamento de secret em log | Comprometimento do endpoint | Rotação com 24 h (`[09:21] Sofia`); redact e não logar o objeto do webhook (**[Proposta do autor — pendente de revisão]**) | `[09:22] Diego`, `[09:21] Sofia` |
| Secret em texto puro no banco | Vazamento do banco expõe todas as secrets | Pendente da revisão de segurança | `[09:46] Sofia` |
| Qualquer usuário autenticado gerencia webhooks de qualquer customer | Acesso indevido a configuração e histórico | Aceito por enquanto; endurecimento futuro | `[09:37] Sofia`, `prisma/schema.prisma` |
| Crescimento contínuo de outbox, entregas e DLQ | Consultas mais lentas | Índices; arquivamento fora do escopo | `[09:08] Diego` |
| Remover webhook apaga eventos pendentes e histórico de entregas (cascade) | Perda do histórico do cliente | DLQ preservada sem FK (4.1, evidência de `[09:18] Diego`); alternativa é desativar com `active = false` | **[Proposta do autor — pendente de revisão]** |
| Rajada de eventos para um cliente | Cliente sobrecarregado | Sem rate limiting nesta fase; observar envios por minuto (9.1) | `[09:38] Diego`, `[09:39] Larissa` |

---

## 16. Questões em aberto

As questões de arquitetura estão no [RFC](./RFC.md), seção "Questões em aberto". As que afetam diretamente esta especificação, todas com uma proposta marcada neste documento:

1. `customer_id` no body ou no path (`[09:32] Larissa`) — proposta em 6.0.
2. Qual secret assina durante as 24 h, se `X-Timestamp` entra no HMAC e a codificação da assinatura — propostas em 5.5 e 6.9.
3. Outbox por evento ou por evento × endpoint; o que acontece com eventos já gravados e com a DLQ quando o webhook é editado ou removido — propostas em 4.1 e 5.2.
4. Quais respostas contam como falha e o significado do estado `FAILED` — propostas em 6.10 e 4.1.
5. Replay reaproveita o `X-Event-Id` — proposta em 5.4.
6. Efeito do retry sobre a ordem por pedido — proposta em 5.3.
7. Evento na criação do pedido (`PENDING`) — não implementado.
8. Nome e retenção da tabela de entregas, "últimos 100" como exibição — proposta em 4.1.
9. Uso de `WEBHOOK_SECRET_REQUIRED` — reservado (7.1).
10. Guarda da secret em repouso e redact da secret no logger — revisão de segurança (proposta de redact em 9.2).
11. `FAILED`/DLQ inclui payload acima de 64 KB? O texto de [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) e [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) põe na DLQ só o que esgotou as retentativas — proposta em 5.2, passo 5.
12. Adiados: rate limiting, e-mail, múltiplos workers, arquivamento, endurecimento de roles (seção 3.3).
