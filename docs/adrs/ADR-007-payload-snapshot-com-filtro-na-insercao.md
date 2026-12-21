# ADR-007: Payload renderizado na inserção (snapshot) e filtro de eventos na inserção da outbox

## Status

Aceito — filtro na inserção acordado em `[09:34] Bruno` e `[09:34] Diego` ("Concordo"); snapshot fechado em `[09:52] Bruno` ("Beleza, snapshot. Decidido."); formato enxuto aceito em `[09:44] Bruno`.

- **Data:** 2026-12-20 (registro). Decisão tomada na reunião técnica de quinta-feira, 09:00–09:53.
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (Produto).
- **Relacionados:** [ADR-001](./ADR-001-outbox-transacional-no-mysql.md), [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-004](./ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md), [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md)

## Contexto

O evento entra na outbox dentro da transação de `changeStatus` ([ADR-001](./ADR-001-outbox-transacional-no-mysql.md)) e sai pelo worker segundos ou horas depois, considerando os retries ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)). Três perguntas surgiram sobre o que vai para a outbox:

- **Quais eventos cada endpoint quer.** Cada webhook escolhe os eventos que recebe, como uma lista de status, por exemplo só `SHIPPED` e `DELIVERED` (`[09:33] Bruno`, `[09:33] Marcos`). Os status são os do `enum OrderStatus` em `prisma/schema.prisma`, mas como destino de uma transição de `changeStatus` só aparecem `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED` e `CANCELLED` (`src/modules/orders/order.status.ts`). `PENDING` só ocorre na criação do pedido, e a reunião não definiu se a criação gera evento ([ADR-001](./ADR-001-outbox-transacional-no-mysql.md)); isso fica como questão em aberto. Diego perguntou se o filtro seria aplicado na inserção ou no envio (`[09:34] Diego`).
- **O que vai no payload.** A proposta foi um JSON enxuto com a identificação do evento, a transição de status e os campos básicos do pedido, sem os itens (`[09:43] Diego`); a lista exata de campos fica para a especificação. O pedido já é lido dentro da transação de `changeStatus` (`src/modules/orders/order.service.ts`), e os detalhes continuam disponíveis em `GET /orders/:id` (`src/modules/orders/order.routes.ts`).
- **Quando renderizar.** Guardar o payload pronto ou só o `order_id`, renderizando na hora do envio (`[09:51] Bruno`)? O pedido pode mudar entre a transição e a entrega (`[09:52] Larissa`).

## Decisão

- **Filtro na inserção.** Na hora de inserir na outbox, verificamos os webhooks do customer: se nenhum quer aquele status, o evento nem é inserido (`[09:33] Marcos`, `[09:34] Bruno`, `[09:34] Diego`).
- **Payload renderizado na inserção (snapshot).** O payload do evento é montado e gravado na outbox no momento da transição, refletindo o estado do pedido naquele instante (`[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`).
- **Payload enxuto.** Contém os dados do evento e os campos básicos do pedido, sem os itens; quem precisar de detalhe consulta `GET /orders/:id` (`[09:43] Diego`, `[09:44] Bruno`).

O limite de 64 KB por evento, com erro em vez de truncamento, é requisito não funcional e não faz parte desta decisão (`[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`).

A reunião não definiu se a outbox guarda uma linha por evento ou uma linha por endpoint interessado, nem o que acontece com eventos já gravados quando um webhook é editado ou removido.

## Alternativas Consideradas

1. **Guardar só o `order_id` e renderizar o payload na hora do envio.** Levantada em `[09:51] Bruno` e descartada: se o pedido mudar depois, o evento deixaria de refletir o estado do momento da transição, o que gera "caso esquisito" (`[09:52] Larissa`).
2. **Filtrar na hora do envio.** Perguntada em `[09:34] Diego` e descartada: filtrar na inserção evita gravar linhas que nenhum endpoint vai consumir (`[09:34] Bruno`).
3. **Incluir os itens do pedido no payload.** Descartada para não inflar o evento; o cliente busca os itens em `GET /orders/:id` se precisar (`[09:43] Diego`, `[09:44] Bruno`).

## Consequências

### Positivas

- O evento é fiel ao momento da mudança de status, independente do que aconteça com o pedido até a entrega ou durante os retries.
- O worker não precisa consultar a tabela de pedidos para enviar: lê o payload pronto da outbox.
- A outbox só recebe eventos que algum endpoint vai consumir, o que reduz volume na tabela lida pelo polling (`[09:34] Bruno`).
- Como o corpo assinado ([ADR-004](./ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)) vem de um payload fixo, o mesmo `X-Event-Id` ([ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md)) carrega sempre o mesmo conteúdo em reenvios.

### Negativas

- A transação de `changeStatus` passa a consultar a configuração de webhooks do customer e a montar o payload, ficando um pouco mais pesada.
- Mudanças de filtro não têm efeito retroativo: um status adicionado depois não gera eventos para transições passadas, e um evento descartado pelo filtro não pode ser recuperado.
- Os dados do pedido ficam duplicados na outbox.
- O cliente que precisa dos itens faz uma chamada extra a `GET /orders/:id`.

### Trade-off

Trocamos uma transação de mudança de status um pouco mais pesada e alguma duplicação de dados por eventos estáveis e uma outbox menor. Renderizar e filtrar na inserção resolve, no ponto em que o estado é conhecido com certeza, o que mais tarde seria ambíguo; o custo fica concentrado num único lugar, dentro da transação que já é atômica.

## Referências

- Transcrição: `[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`, `[09:33] Bruno`, `[09:33] Marcos`, `[09:34] Diego`, `[09:34] Bruno`, `[09:43] Marcos`, `[09:43] Diego`, `[09:44] Bruno`, `[09:51] Bruno`, `[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`
- Código: `src/modules/orders/order.service.ts` (`changeStatus`), `src/modules/orders/order.routes.ts` (`GET /:id`), `src/modules/orders/order.status.ts` (transições), `prisma/schema.prisma` (`enum OrderStatus`)
