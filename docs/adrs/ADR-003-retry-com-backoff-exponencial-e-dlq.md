# ADR-003: Retry com backoff exponencial e DLQ em tabela separada

## Status

Aceito — política de retry fechada em `[09:17] Larissa` ("Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h"); DLQ em tabela separada aceita em `[09:18] Bruno`; replay manual registrado em `[09:19] Larissa`; timeout em `[09:42] Diego`. Confirmado no resumo final `[09:48] Larissa`.

- **Data:** 2026-12-20 (registro). Decisão tomada na reunião técnica de quinta-feira, 09:00–09:53.
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (Produto), Sofia (Segurança).
- **Relacionados:** [ADR-001](./ADR-001-outbox-transacional-no-mysql.md), [ADR-002](./ADR-002-worker-separado-com-polling.md), [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md)

## Contexto

O worker ([ADR-002](./ADR-002-worker-separado-com-polling.md)) precisa saber o que fazer quando o endpoint do cliente está fora do ar (`[09:14] Larissa`).

Forças em jogo:

- **Não deixar eventos pendurados para sempre.** Retry indefinido mantém o evento vivo mesmo se o cliente sumiu (`[09:15] Diego`).
- **Não matar eventos cedo demais.** Já houve cliente com indisponibilidade de duas horas em manutenção planejada; três tentativas em 30 minutos descartariam eventos nesse cenário comum (`[09:16] Diego`).
- **Janela aceitável para o negócio.** Um cliente fora por 15 horas "já tá com problema sério dele" (`[09:17] Marcos`).
- **Cliente lento.** Sem um limite, uma chamada pendurada seguraria o worker; a pergunta sobre timeout veio de `[09:42] Sofia`.
- **Falhas definitivas precisam de evidência e de caminho de volta.** Para debug e reprocessamento (`[09:18] Diego`), com controle sobre quem reprocessa (`[09:36] Sofia`).

## Decisão

- **Backoff exponencial com teto de tentativas, seguido de DLQ** (`[09:15] Diego`).
- **1 envio inicial + até 5 retentativas** (interpretação do autor a partir da soma dos intervalos, **[Proposta do autor — pendente de revisão]**, ver nota abaixo), com intervalos de **1 min, 5 min, 30 min, 2 h e 12 h** (`[09:17] Diego`, `[09:17] Larissa`). Somados, os intervalos dão 14 h 36 min, o "quase 15 horas entre primeira falha e última tentativa" de `[09:17] Diego`.
- **Timeout de 10 segundos** por chamada HTTP; estourar o timeout conta como falha e agenda retry (`[09:42] Diego`).
- Esgotadas as retentativas, o evento vai para uma **tabela separada `webhook_dead_letter`**, com payload, motivo da falha e timestamp (`[09:18] Diego`).
- O reprocessamento é **manual**, por um endpoint administrativo `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente (`[09:18] Diego`, `[09:35] Diego`). O endpoint exige role `ADMIN` e registra quem fez o replay, para auditoria (`[09:36] Sofia`, `[09:36] Larissa`); a implementação de autorização reaproveita o padrão existente ([ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md)).

**Nota sobre a contagem de tentativas.** Na reunião, a decisão foi enunciada como "5 tentativas" (`[09:17] Larissa`) e o resumo final fala em "total 5 tentativas" (`[09:48] Larissa`). Ninguém disse literalmente "1 envio inicial + 5 retentativas", e a reunião não registrou essa leitura: ela é interpretação do autor a partir da soma dos intervalos (1m + 5m + 30m + 2h + 12h = 14 h 36 min, o "quase 15 horas" de `[09:17] Diego`). **[Proposta do autor — pendente de revisão]** Ao propor cinco, Diego disse que "Cinco já dá pra cobrir uma janela de até 12 ou 24 horas" (`[09:15] Diego`), e a progressão que ele detalhou tem cinco intervalos e "quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`). Se o total fosse de 5 envios contando o primeiro, só caberiam quatro intervalos (1m/5m/30m/2h), uma janela de 2 h 36 min, incompatível com as duas falas. Por isso este ADR adota 5 retentativas após o envio inicial (6 envios no máximo), pendente de confirmação pelo time.

A reunião não definiu quais respostas HTTP do cliente contam como falha além do timeout, nem como o estado "falhou" da outbox (`[09:08] Diego`) se relaciona com a movimentação para a DLQ.

## Alternativas Consideradas

1. **Retry indefinido com backoff.** Descartada: o evento fica pendurado para sempre se o cliente sumiu (`[09:15] Diego`).
2. **3 tentativas, mais agressivo.** Proposta por `[09:16] Bruno` e descartada: três tentativas em cerca de 30 minutos matariam eventos numa indisponibilidade comum, como a manutenção de duas horas já vista em cliente (`[09:16] Diego`).
3. **DLQ como flag "failed" na própria outbox.** Levantada por `[09:17] Larissa` e descartada em favor da tabela separada: deixa mais limpa a leitura da outbox principal e mantém a evidência para debug e reprocessamento (`[09:18] Diego`).

## Consequências

### Positivas

- Cobre indisponibilidades de horas, incluindo manutenções planejadas, sem intervenção humana (`[09:16] Diego`).
- Toda falha tem fim definido: depois de ~15 h o evento sai do ciclo de retry e não ocupa o worker.
- A DLQ guarda evidência (payload e motivo) e a outbox principal continua enxuta para o polling (`[09:18] Diego`).
- Replay manual permite recuperar eventos depois que o cliente se normaliza, com rastro de quem executou (`[09:36] Sofia`).
- O timeout impede que um cliente lento segure o worker indefinidamente (`[09:42] Diego`).

### Negativas

- Um evento pode levar até ~15 h para ser dado como falho, e a notificação ao cliente sobre falhas repetidas (por e-mail) ficou para uma próxima fase (`[09:37] Larissa`); até lá, a falha só é percebida por consulta.
- Reprocessar a DLQ é operação manual, feita por um `ADMIN`.
- Um cliente que responde em mais de 10 s é tratado como falho mesmo que tenha processado o evento, o que gera reenvios (ver [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md)).
- A reunião não discutiu como um evento em retry convive com eventos posteriores do mesmo pedido, ou seja, o efeito do retry sobre a ordem por `order_id` de [ADR-002](./ADR-002-worker-separado-com-polling.md).

### Trade-off

Trocamos entrega garantida a qualquer custo por uma janela finita (~15 h) seguida de intervenção manual. Retry indefinido acumularia eventos órfãos; retry curto descartaria eventos em indisponibilidades corriqueiras. Cinco retentativas com intervalos crescentes cobrem o caso comum e jogam o caso raro (cliente fora por mais de 15 h) para a DLQ, onde fica visível e recuperável.

## Referências

- Transcrição: `[09:08] Diego`, `[09:14] Larissa`, `[09:15] Diego`, `[09:15] Bruno`, `[09:16] Bruno`, `[09:16] Diego`, `[09:16] Larissa`, `[09:17] Diego`, `[09:17] Marcos`, `[09:17] Larissa`, `[09:18] Diego`, `[09:18] Bruno`, `[09:19] Larissa`, `[09:35] Larissa`, `[09:35] Diego`, `[09:36] Sofia`, `[09:36] Larissa`, `[09:37] Larissa`, `[09:42] Sofia`, `[09:42] Diego`, `[09:48] Larissa`
- Código: `src/middlewares/auth.middleware.ts` (`requireRole`, usado no replay)
