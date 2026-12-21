# ADR-002: Worker em processo separado com polling de 2 segundos

## Status

Aceito — polling fechado em `[09:10] Larissa` ("Vamos registrar isso como uma decisão. Worker em polling, 2s."); processo separado registrado em `[09:12] Larissa` ("Anotado"); ordering como limitação conhecida em `[09:13] Larissa`. Confirmado no resumo final `[09:48] Larissa`.

- **Data:** 2026-12-20 (registro). Decisão tomada na reunião técnica de quinta-feira, 09:00–09:53.
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (Produto).
- **Relacionados:** [ADR-001](./ADR-001-outbox-transacional-no-mysql.md), [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md)

## Contexto

Com a outbox definida ([ADR-001](./ADR-001-outbox-transacional-no-mysql.md)), faltava decidir como os eventos saem da tabela e chegam ao cliente (`[09:08] Larissa`).

Forças em jogo:

- **Latência aceita pelos clientes:** "qualquer coisa abaixo de 10 segundos já é 'tempo real'" (`[09:02] Marcos`).
- **MySQL não tem mecanismo de notificação para processos externos.** Não existe equivalente ao NOTIFY/LISTEN do Postgres, e trigger só executa SQL (`[09:09] Diego`).
- **Ciclo de vida da API.** Se o worker rodar dentro da API, um restart da API derruba o worker junto (`[09:11] Diego`).
- **Mesma stack.** O worker precisa do mesmo banco e do mesmo Prisma (`[09:11] Bruno`, `[09:11] Diego`). Como o PrismaClient é por processo, o worker abre uma instância própria com a mesma `DATABASE_URL` (`[09:29] Diego`, `[09:30] Bruno`). No código, `src/config/database.ts` exporta `createPrismaClient()` além do singleton `prisma` usado pela API.
- **Já existe um modelo de entry-point.** `src/server.ts` faz o `bootstrap()`, registra shutdown em `SIGINT`/`SIGTERM` e chama `prisma.$disconnect()`; a proposta é criar um novo entry-point do worker nos mesmos moldes, executado por um script `npm run worker` (`[09:11] Larissa`). Hoje o `package.json` não tem esse script.
- **Ordering.** Mudanças rápidas como PAID, PROCESSING, SHIPPED precisam chegar na ordem certa (`[09:12] Larissa`), mas os clientes nunca pediram ordering global, só querem saber se cada pedido mudou (`[09:14] Marcos`).

## Decisão

- O envio é feito por um **worker em processo Node separado da API**, com um novo entry-point do worker, no mesmo molde de `src/server.ts`, executado por um script `npm run worker` (`[09:11] Diego`, `[09:11] Larissa`). A lógica fica no processador do worker, dentro do novo módulo `webhooks` em `src/modules/` (`[09:28] Bruno`); os nomes de arquivo seguirão a convenção de `src/modules/orders/`.
- O worker usa **o mesmo banco e uma instância própria de PrismaClient** (`[09:11] Diego`, `[09:30] Bruno`).
- O worker faz **polling em loop a cada 2 segundos**, buscando os eventos pendentes mais antigos em batch pequeno, processando e marcando o resultado (`[09:08] Diego`, `[09:09] Diego`, `[09:10] Larissa`).
- Roda **um único worker**. Os eventos são processados em ordem de `created_at` da outbox; a garantia de ordem vale **apenas por `order_id` e apenas enquanto houver um único worker**, e isso fica registrado como limitação conhecida (`[09:12] Diego`, `[09:13] Larissa`).

A reunião não definiu o tamanho do batch ("batch pequeno", `[09:08] Diego`).

## Alternativas Consideradas

1. **Trigger de banco / mecanismo tipo NOTIFY/LISTEN, para reação imediata.** Descartada: o MySQL não tem listener nativo, e a trigger não notifica processo externo; avisar o worker exigiria improvisar algo como escrever em arquivo ou chamar um endpoint, "fica esquisito" (`[09:09] Bruno`, `[09:09] Diego`).
2. **Worker dentro do mesmo processo da API.** Descartada: se a API reinicia, perde o worker (`[09:11] Diego`).
3. **Compartilhar a instância de PrismaClient da API.** Descartada: PrismaClient é por processo; o worker é outro processo Node e precisa de instância nova (`[09:29] Diego`, `[09:30] Bruno`).
4. **Múltiplos workers em paralelo, particionando por `order_id` ou usando lock pessimista.** Não adotada nesta fase: perde a garantia de ordem e foi tratada como "problema do futuro, não agora" (`[09:12] Diego`, `[09:13] Diego`). Não há decisão sobre qual das duas estratégias usar se for preciso escalar.

## Consequências

### Positivas

- Reinícios e deploys da API não interrompem as entregas, e vice-versa (`[09:11] Diego`).
- Atende o requisito de latência com folga: polling de 2 s contra limite de 10 s (`[09:09] Diego`, `[09:10] Marcos`).
- Nenhuma infraestrutura nova; mesma stack, mesmo banco, mesmo padrão de bootstrap de `src/server.ts`.
- Ordem preservada por pedido sem mecanismo extra de coordenação, enquanto houver um único worker.

### Negativas

- Latência de até 2 s antes do envio, mesmo com o sistema ocioso; nas palavras da reunião, "a latência mínima vai ser 2 segundos no pior caso" (`[09:10] Larissa`).
- Consultas constantes ao banco a cada 2 s, mesmo sem eventos.
- Mais um processo para implantar, monitorar e manter no ar.
- Sem escala horizontal: o throughput fica limitado a um worker, e escalar exige revisitar a decisão de ordering (`[09:13] Diego`).
- Não há ordering global entre pedidos diferentes (aceito em `[09:14] Marcos`).
- Numa rajada (como os "50 pedidos mudando de status em um minuto" de `[09:38] Diego`), a espera de 2 s entre lotes se acumula. O [FDD, seção 5.2, passo 11](../FDD.md#52-b-processamento-pelo-worker) propõe reler sem esperar os 2 s quando o lote vem cheio; o intervalo continua valendo quando não há backlog. **[Proposta do autor — pendente de revisão]**

### Trade-off

Trocamos reatividade e escala horizontal por simplicidade e previsibilidade: polling num único processo dedicado é fácil de operar e entender, mantém a ordem por pedido e cabe no requisito de latência. O custo (2 s de atraso, carga constante no banco e teto de throughput) foi considerado aceitável enquanto o volume não exigir múltiplos workers.

## Referências

- Transcrição: `[09:02] Marcos`, `[09:08] Diego`, `[09:08] Larissa`, `[09:09] Diego`, `[09:09] Bruno`, `[09:10] Marcos`, `[09:10] Larissa`, `[09:11] Diego`, `[09:11] Larissa`, `[09:11] Bruno`, `[09:12] Larissa`, `[09:12] Diego`, `[09:13] Bruno`, `[09:13] Diego`, `[09:13] Larissa`, `[09:14] Marcos`, `[09:28] Bruno`, `[09:29] Diego`, `[09:30] Bruno`, `[09:48] Larissa`
- Código: `src/server.ts` (`bootstrap`, shutdown com `prisma.$disconnect()`), `src/config/database.ts` (`createPrismaClient`, `prisma`), `package.json` (scripts)
