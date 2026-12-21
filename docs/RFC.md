# RFC: Sistema de Webhooks de Notificação de Pedidos

## 1. Metadados

| Campo | Valor |
| --- | --- |
| Título | Sistema de Webhooks de Notificação de Pedidos |
| Autor | Leonardo Fraga |
| Status | Em revisão |
| Data do registro | 2026-12-20 |
| Reunião de origem | Quinta-feira, 09:00, sem data na transcrição; prazos citados (ex.: "fim de novembro") são relativos a ela |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, time de Pedidos), Diego (Engenheiro Sênior, time de Plataforma), Sofia (Engenheira de Segurança) |
| ADRs relacionados | [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md) a [ADR-007](adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md) (seção 8) |
| Especificação | [FDD](FDD.md) |

## 2. Resumo executivo (TL;DR)

Propomos notificar clientes B2B por webhook (somente saída) quando o status de um pedido muda. O evento é gravado numa outbox no MySQL, na mesma transação de `changeStatus`; um worker em processo separado faz polling a cada 2 s e entrega por HTTPS, com assinatura HMAC-SHA256 e secret por endpoint. A entrega é at-least-once (`X-Event-Id` para deduplicação), com retry exponencial por cerca de 15 h e, depois, DLQ com replay manual por `ADMIN`. Sem infraestrutura nova.

## 3. Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram para ser notificados quando o status dos seus pedidos muda. Hoje eles consultam `GET /orders` periodicamente, o que torna a integração "lenta e cara", e a Atlas sinalizou que pode migrar para um concorrente (`[09:00] Marcos`). Para os clientes, "tempo real" é abaixo de 10 segundos (`[09:02] Marcos`); o fluxo é só de saída (`[09:02] Marcos`, `[09:03] Sofia`).

No código não há notificação externa, fila nem eventos. A rota consultada está em `src/modules/orders/order.routes.ts` (sob `/api/v1`, `src/app.ts`). A mudança de status ocorre em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), numa transação Prisma que atualiza o pedido, grava `order_status_history` e ajusta estoque, e que "já é pesada" (`[09:04] Bruno`). Restrições: falha do cliente não desfaz a mudança de status (`[09:04] Bruno`); não pode haver status alterado sem evento (`[09:40] Bruno`, `[09:41] Diego`); time pequeno, sem infraestrutura nova (`[09:07] Diego`).

## 4. Proposta técnica

1. **Outbox transacional.** Dentro da transação de `changeStatus`, `publishWebhookEvent(tx, order, fromStatus, toStatus)` grava o evento; se falhar, tudo faz rollback ([ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md)). Só entram eventos que algum webhook do customer quer, com payload renderizado na transição ([ADR-007](adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md)).
2. **Worker separado em polling.** Processo Node próprio: um novo entry-point do worker, no mesmo molde de `src/server.ts`, executado por um script `npm run worker` (`[09:11] Larissa`), com PrismaClient próprio, lê os pendentes mais antigos a cada 2 s; um único worker ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md)).
3. **Entrega HTTP assinada.** HMAC-SHA256 sobre o corpo, secret por endpoint gerada pela plataforma e rotacionável com 24 h de convivência ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)). At-least-once, com UUID em `X-Event-Id` para o cliente deduplicar ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).
4. **Retry e DLQ.** Falha ou timeout de 10 s agenda retry com backoff (1m/5m/30m/2h/12h); esgotado, o evento vai para uma tabela de dead letter ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).
5. **Gestão de endpoints pelo cliente.** API autenticada para cadastrar, editar, remover e listar webhooks, rotacionar a secret e consultar entregas (`[09:21] Sofia`, `[09:31] Marcos`, `[09:33] Bruno`, `[09:34] Marcos`).
6. **Replay administrativo.** Endpoint restrito a `ADMIN` devolve um item da DLQ à outbox e registra quem executou (`[09:18] Diego`, `[09:36] Sofia`, `[09:36] Larissa`).

Tudo vive em um novo módulo `webhooks` dentro de `src/modules/`, com a mesma estrutura de `src/modules/orders/` (controller, service, repository, routes, schemas) (`[09:27] Bruno`), seguindo os padrões existentes: `AppError` com `WEBHOOK_*`, Pino, error middleware sem alteração, Zod, `requireRole`, UUID ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)).

```mermaid
sequenceDiagram
    participant API as API (PATCH status)
    participant DB as MySQL
    participant W as Worker (processo separado)
    participant C as Endpoint do cliente
    API->>DB: transação changeStatus: pedido + histórico + estoque + outbox
    loop a cada 2 s
        W->>DB: lê eventos pendentes mais antigos
        W->>C: POST HTTPS assinado (X-Signature, X-Event-Id)
        alt sucesso
            W->>DB: marca como entregue
        else falha ou timeout de 10 s
            W->>DB: agenda retry (backoff) ou move para a DLQ
        end
    end
```

Payload, headers, modelo de dados, contratos HTTP e matriz de erros estão no [FDD](FDD.md).

## 5. Alternativas consideradas

| Alternativa | Trade-off que levou ao descarte | Origem | ADR |
| --- | --- | --- | --- |
| HTTP síncrono no service de orders | Pesa a transação; cliente lento trava outros pedidos; queda do cliente não justifica rollback | `[09:04] Bruno`, `[09:06] Diego` | 001 |
| Redis Streams / Redis Cluster | Infraestrutura nova para time pequeno; "overengineering" | `[09:07] Larissa`, `[09:07] Diego` | 001 |
| Trigger / NOTIFY-LISTEN | MySQL não tem listener; trigger só executa SQL | `[09:09] Bruno`, `[09:09] Diego` | 002 |
| Worker no processo da API | Se a API reinicia, perde o worker | `[09:11] Diego` | 002 |
| Retry indefinido / só 3 tentativas | Evento pendurado para sempre / morre numa indisponibilidade de 2 h | `[09:15] Diego`, `[09:16] Bruno`, `[09:16] Diego` | 003 |
| Secret global | "Se vaza uma, vaza tudo" | `[09:21] Sofia` | 004 |
| Exactly-once | Coordenação dos dois lados, muito mais complexo | `[09:25] Diego` | 005 |
| Payload renderizado no envio | O pedido pode mudar até a entrega | `[09:51] Bruno`, `[09:52] Larissa` | 007 |

## 6. Questões em aberto

Responsáveis são sugestão do autor, salvo quando a reunião os nomeou.

**Adiadas explicitamente na reunião:**

| # | Questão | Origem | O que falta |
| --- | --- | --- | --- |
| Q1 | Rate limiting de envio por cliente | `[09:38] Diego`, `[09:39] Larissa` | Observar e decidir |
| Q2 | Alerta por e-mail em falhas repetidas | `[09:37] Marcos`, `[09:37] Larissa`, `[09:48] Larissa` | Próxima fase, após medir impacto |
| Q3 | Múltiplos workers e garantia de ordem | `[09:12] Diego`, `[09:13] Diego`, `[09:13] Larissa` | Partição por `order_id` ou lock, ao escalar |
| Q4 | Retenção e arquivamento da outbox | `[09:08] Diego` | Fora do escopo ("30 dias ou assim"); entregas: não tratado |
| Q5 | Endurecer permissões do CRUD de webhooks | `[09:37] Sofia` | "Mais pra frente" |

**Não decididas:**

| # | Questão | Origem | O que falta |
| --- | --- | --- | --- |
| Q6 | `customer_id` no body ou no path | `[09:32] Larissa` | Escolha do time; FDD propõe uma |
| Q7 | Criação do pedido (`PENDING`) gera evento? | Não discutido; `create()` não passa por `changeStatus` | Decisão de produto (Marcos) |
| Q8 | Qual secret assina nas 24 h; `X-Timestamp` no HMAC; codificação | `[09:21] Sofia`, `[09:22] Sofia`, `[09:44] Diego` | Revisão de segurança (Sofia) |
| Q9 | Quais respostas contam como falha; relação do estado "falhou" com a DLQ; payload acima de 64 KB vai direto à DLQ (o FDD propõe; ADR-003/005 citam DLQ só após as retentativas)? | `[09:08] Diego`, `[09:42] Diego`, `[09:23] Sofia`, `[09:24] Larissa` | Validar com Diego |
| Q10 | Replay mantém o `X-Event-Id` original? | `[09:18] Diego`, `[09:25] Diego` | Diego e Larissa |
| Q11 | Outbox por evento ou por endpoint; pendentes de webhook editado ou removido | `[09:33] Bruno`, `[09:44] Sofia` | Revisar modelagem com Bruno e Diego |
| Q12 | Retry de um evento segura os seguintes do mesmo pedido? | Não discutido; decorre de `[09:12] Diego`, `[09:15] Diego` | Regra do worker |

## 7. Impacto e riscos

**Impacto no sistema existente**

- A transação de `changeStatus` ganha uma leitura da configuração de webhooks e uma escrita na outbox; erro nessa escrita impede a mudança de status (intencional, `[09:40] Bruno`).
- Novo processo para operar (`npm run worker`), consultando o banco a cada 2 s mesmo sem eventos.
- Novas tabelas no mesmo MySQL (configuração, outbox, dead letter, entregas) e novas rotas sob `/api/v1`.

**Riscos de arquitetura** (probabilidade e impacto: avaliação do autor). Riscos operacionais (duplicidade, vazamento de secret, ordem, rajadas, worker lento, crescimento das tabelas) estão no [FDD, seção 15](FDD.md#15-riscos-e-mitigação).

| Risco | Prob. | Impacto | Mitigação |
| --- | --- | --- | --- |
| Guarda da secret em repouso não discutida (HMAC exige secret recuperável) | Média | Alto | Revisão de segurança antes do deploy (`[09:46] Sofia`) |
| `redactPaths` de `src/shared/logger/index.ts` não cobre `secret` | Média | Alto | [Proposta do autor — pendente de revisão] incluir o campo no redact; motivação: secret já vazou em log de cliente (`[09:22] Diego`) |
| `prisma/schema.prisma` não liga `User` a `Customer`: qualquer autenticado gerencia webhooks de qualquer customer | Alta | Médio | Aceito "por enquanto" (`[09:37] Sofia`); ver Q5 |
| Cliente fora por mais de ~15 h perde a janela de retry | Baixa | Médio | DLQ com replay `ADMIN` (`[09:18] Diego`); aceito (`[09:17] Marcos`) |
| Prazo comercial: Atlas pode migrar para o concorrente | Média | Alto | Três sprints com revisão de segurança incluída (`[09:00] Marcos`, `[09:47] Larissa`) |

## 8. Decisões relacionadas

- [ADR-001 — Outbox transacional no MySQL](adrs/ADR-001-outbox-transacional-no-mysql.md): evento gravado na transação de `changeStatus`.
- [ADR-002 — Worker separado com polling](adrs/ADR-002-worker-separado-com-polling.md): processo próprio, polling de 2 s, single-worker.
- [ADR-003 — Retry com backoff exponencial e DLQ](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md): 1 envio + 5 retentativas, timeout de 10 s, DLQ e replay `ADMIN`.
- [ADR-004 — Assinatura HMAC-SHA256 com secret por endpoint](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md): secret por endpoint, rotação com 24 h de convivência.
- [ADR-005 — Entrega at-least-once com X-Event-Id](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md): deduplicação no cliente pelo UUID do evento.
- [ADR-006 — Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md): módulo no padrão existente, `WEBHOOK_*`, `publishWebhookEvent`.
- [ADR-007 — Payload snapshot com filtro na inserção](adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md): snapshot enxuto; filtro de status na inserção.

## 9. Próximos passos

- Sessão de revisão deste design com Bruno e Diego antes de codar (`[09:50] Larissa`).
- Prazo pedido pela Atlas: fim de novembro, relativo à reunião (`[09:45] Marcos`); estimativa de três sprints com a revisão de segurança no fim (`[09:46] Larissa`, `[09:47] Larissa`).
- Pelo menos dois dias úteis para Sofia revisar HMAC e geração de secret antes do deploy (`[09:46] Sofia`, `[09:49] Sofia`).
- Documentação da integração e da semântica at-least-once no portal de desenvolvedor, com Marcos (`[09:26] Marcos`, `[09:40] Marcos`).
