# ADR-006: Reuso dos padrões existentes do projeto no módulo de webhooks

## Status

Aceito — fechado em `[09:30] Larissa` ("Decisão: reuso máximo do que já existe."); complementado por `[09:29] Larissa` (prefixo `WEBHOOK_`), `[09:36] Larissa` (`requireRole` no replay), `[09:41] Diego` (função recebendo o `tx`) e `[09:51] Larissa` (UUID). Confirmado no resumo final `[09:48] Larissa`.

- **Data:** 2026-12-20 (registro). Decisão tomada na reunião técnica de quinta-feira, 09:00–09:53.
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança).
- **Relacionados:** [ADR-001](./ADR-001-outbox-transacional-no-mysql.md), [ADR-002](./ADR-002-worker-separado-com-polling.md), [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-004](./ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)

## Contexto

A aplicação já tem convenções claras, e a reunião discutiu como o módulo de webhooks se encaixa nelas (`[09:27] Larissa`, `[09:27] Bruno`). Padrões existentes que a reunião decidiu reaproveitar, com o caminho de cada um:

- **Módulos por domínio** — `src/modules/*` (por exemplo `src/modules/orders`), em geral com controller, service, repository, routes e schemas (`[09:27] Bruno`).
- **Erros de domínio** — `AppError` em `src/shared/errors/app-error.ts` e subclasses em `src/shared/errors/http-errors.ts`, como `InvalidStatusTransitionError` e `InsufficientStockError`, com códigos no formato `INVALID_STATUS_TRANSITION` e `INSUFFICIENT_STOCK` (`[09:28] Bruno`).
- **Tratamento centralizado de erros** — `src/middlewares/error.middleware.ts`, que já trata `AppError`, Zod e Prisma (`[09:29] Bruno`).
- **Logger Pino** — `src/shared/logger/index.ts`, usado no projeto inteiro (`[09:29] Bruno`).
- **Validação com Zod** — schemas por módulo (`*.schemas.ts`) aplicados por `src/middlewares/validate.middleware.ts` (`[09:23] Sofia`, `[09:30] Larissa`).
- **Autorização por papel** — `requireRole` em `src/middlewares/auth.middleware.ts` (`[09:36] Larissa`).
- **Acesso a dados** — `src/config/database.ts`, que expõe a função `createPrismaClient()` usada para criar o PrismaClient.
- **Identificadores** — as entidades de domínio usam `id` UUID em `prisma/schema.prisma`; "Tudo é uuid" (`[09:51] Larissa`).
- **Ponto de integração com pedidos** — `changeStatus` em `src/modules/orders/order.service.ts`, que roda dentro de `this.prisma.$transaction(async (tx) => ...)`. A outbox tem de ser escrita com esse `tx` (`[09:40] Bruno`), o que exige levar algo do módulo de webhooks para dentro do `OrderService` (`[09:41] Bruno`).

O detalhamento de classes, códigos de erro e contratos fica para a especificação.

## Decisão

Reuso máximo do que já existe; o módulo de webhooks segue os mesmos padrões dos demais (`[09:30] Larissa`):

- **Um novo módulo `webhooks`** dentro de `src/modules/`, com a mesma estrutura de `src/modules/orders/` (controller, service, repository, routes, schemas) (`[09:27] Bruno`), e o processador do worker dentro do novo módulo (`[09:28] Bruno`), executado por um novo entry-point do worker, no mesmo molde de `src/server.ts`, com script `npm run worker` ([ADR-002](./ADR-002-worker-separado-com-polling.md), `[09:11] Larissa`).
- **Erros como subclasses no padrão `AppError`**, com códigos de prefixo **`WEBHOOK_`** (por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`) (`[09:28] Bruno`, `[09:29] Larissa`).
- **Middleware de erro sem alteração**, **Pino** como logger, **Zod** para validação (`[09:29] Bruno`, `[09:30] Larissa`).
- **Autorização:** o replay da DLQ reaproveita `requireRole` com role `ADMIN` e registra em log quem o executou (`[09:36] Sofia`, `[09:36] Larissa`); os demais endpoints de configuração aceitam qualquer role autenticada, por enquanto (`[09:36] Marcos`, `[09:37] Sofia`). O `customer_id` do webhook não vem do JWT, que é do usuário operador (`[09:32] Bruno`, `[09:32] Larissa`); a reunião deixou em aberto se ele vai no body ou no path.
- **Integração com `changeStatus` por função**: `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o client da transação corrente, em vez de injetar um repository de webhooks no `OrderService` (`[09:41] Bruno`, `[09:41] Diego`).
- **Worker com PrismaClient próprio**, mesma `DATABASE_URL`, por ser outro processo Node (`[09:30] Bruno`); a criação pode usar a função `createPrismaClient()` que já existe em `src/config/database.ts`.
- **IDs UUID** nas tabelas novas (`[09:51] Diego`, `[09:51] Larissa`).

## Alternativas Consideradas

1. **Injetar um repository de webhooks inteiro no `OrderService`.** Considerada em `[09:41] Bruno` e descartada em favor de uma função pura que recebe o `tx`: "Não precisa injetar repository inteiro" (`[09:41] Diego`). Mantém o construtor de `OrderService` como está.
2. **ID auto-incremental na outbox.** Perguntado em `[09:51] Diego` e descartado: o padrão do projeto é UUID (`[09:51] Larissa`).
3. **Infraestrutura própria do módulo (logger, tratamento de erros ou bibliotecas novas).** (alternativa não discutida na reunião, registrada para completude) Não chegou a ser proposta; foi afastada de antemão por "Não vamos botar nada novo" (`[09:29] Bruno`) e pela decisão de reuso (`[09:30] Larissa`).

## Consequências

### Positivas

- Quem conhece os outros módulos navega no de webhooks sem curva de aprendizado; revisão e manutenção ficam mais baratas.
- Erros da API de webhooks saem no mesmo formato de resposta dos demais endpoints, sem tocar em `src/middlewares/error.middleware.ts`.
- Nenhuma dependência nova entra no projeto: logger (Pino) e middleware de erro já existentes cobrem o módulo (`[09:29] Bruno`), e a decisão foi reuso máximo do que já existe (`[09:30] Larissa`).
- A função `publishWebhookEvent` mantém o acoplamento com pedidos num ponto único e explícito dentro de `changeStatus`.

### Negativas

- O worker não passa pelo pipeline HTTP: erros dele não chegam ao middleware de erro e precisam ser tratados e logados no próprio worker.
- O logger reaproveitado não mascara a secret do webhook ([ADR-004](./ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)).
- O modelo de usuários em `prisma/schema.prisma` não tem vínculo com `Customer`. Com o CRUD aberto a qualquer role autenticada, qualquer usuário autenticado consegue gerenciar webhooks de qualquer customer. A reunião aceitou isso "por enquanto" (`[09:37] Sofia`), mas a afirmação de que existem "usuários que representam o cliente" (`[09:32] Marcos`) não tem suporte no schema atual.

### Trade-off

Trocamos a liberdade de desenhar o módulo do zero por consistência com o restante da codebase. O custo são adaptações pontuais (erros com prefixo próprio, tratamento de erro no worker, máscara da secret em log) e herdar limitações do modelo de autorização atual; o ganho é um módulo previsível, revisável e sem infraestrutura nova, adequado a um time pequeno com prazo de três sprints (`[09:47] Larissa`).

## Referências

- Transcrição: `[09:23] Sofia`, `[09:27] Larissa`, `[09:27] Bruno`, `[09:28] Bruno`, `[09:29] Larissa`, `[09:29] Bruno`, `[09:30] Bruno`, `[09:30] Larissa`, `[09:32] Bruno`, `[09:32] Marcos`, `[09:32] Larissa`, `[09:36] Sofia`, `[09:36] Larissa`, `[09:36] Marcos`, `[09:37] Sofia`, `[09:40] Bruno`, `[09:41] Bruno`, `[09:41] Diego`, `[09:46] Sofia`, `[09:47] Larissa`, `[09:48] Larissa`, `[09:51] Diego`, `[09:51] Larissa`
- Código: `src/modules/*`, `src/modules/orders/order.service.ts` (`changeStatus`, `tx`), `src/shared/errors/app-error.ts` (`AppError`), `src/shared/errors/http-errors.ts` (`InvalidStatusTransitionError`, `InsufficientStockError`), `src/middlewares/error.middleware.ts`, `src/shared/logger/index.ts`, `src/middlewares/validate.middleware.ts`, `src/middlewares/auth.middleware.ts` (`requireRole`), `src/config/database.ts` (`createPrismaClient`), `prisma/schema.prisma`
