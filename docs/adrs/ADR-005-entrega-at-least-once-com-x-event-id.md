# ADR-005: Entrega at-least-once com X-Event-Id para deduplicação no cliente

## Status

Aceito — fechado em `[09:26] Larissa` ("At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão."). Confirmado no resumo final `[09:48] Larissa`.

- **Data:** 2026-12-20 (registro). Decisão tomada na reunião técnica de quinta-feira, 09:00–09:53.
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança), Marcos (Produto).
- **Relacionados:** [ADR-001](./ADR-001-outbox-transacional-no-mysql.md), [ADR-002](./ADR-002-worker-separado-com-polling.md), [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-007](./ADR-007-payload-snapshot-com-filtro-na-insercao.md)

## Contexto

Com outbox, worker separado e retry ([ADR-001](./ADR-001-outbox-transacional-no-mysql.md), [ADR-002](./ADR-002-worker-separado-com-polling.md), [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)), o envio deixa de ser parte da transação que muda o status. Um evento pode ser reenviado mesmo que o cliente já o tenha recebido: por exemplo, uma resposta que excede o timeout de 10 s é tratada como falha e entra em retry (`[09:42] Diego`), ainda que o cliente tenha processado a requisição.

Forças em jogo:

- **Duplicidade é possível** e o cliente "tem que estar preparado" (`[09:24] Diego`).
- **O cliente precisa de um jeito de reconhecer o mesmo evento** (`[09:25] Bruno`).
- **Exactly-once exigiria coordenação dos dois lados** e ficaria muito mais complexo (`[09:25] Diego`).
- **Responsabilidade transferida ao cliente.** Sofia apontou que isso joga responsabilidade para o cliente (`[09:25] Sofia`); Diego respondeu que é o padrão de mercado, citando Stripe e GitHub (`[09:25] Diego`).

## Decisão

- A plataforma adota entrega **at-least-once** (`[09:24] Diego`, `[09:26] Larissa`): cada evento registrado é enviado até ter o envio confirmado ou até se esgotarem as retentativas de [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), quando vai para a DLQ (`[09:15] Diego`, `[09:18] Diego`), e pode chegar ao cliente mais de uma vez.
- Cada evento recebe um **UUID gerado no momento em que entra na outbox**, único por evento, enviado no header **`X-Event-Id`** (`[09:25] Diego`, `[09:44] Diego`) e também no campo `event_id` do payload (`[09:43] Diego`).
- A **deduplicação é responsabilidade do cliente**, pelo `event_id` (`[09:25] Diego`).
- Marcos se comprometeu a documentar a semântica at-least-once em destaque no portal de desenvolvedor para os clientes (`[09:26] Marcos`).

A reunião não definiu se o replay manual da DLQ ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)) reaproveita o `X-Event-Id` original ou gera um novo, ponto que afeta a deduplicação no cliente.

## Alternativas Consideradas

1. **Exactly-once.** Descartada: exigiria coordenação entre plataforma e cliente e seria muito mais complexa; at-least-once com `event_id` "resolve 99% dos casos" (`[09:25] Diego`).
2. **At-most-once (enviar uma única vez, sem retry).** (alternativa não discutida na reunião, registrada para completude) Eliminaria duplicatas, mas é incompatível com a política de retry aceita em [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md) e perderia eventos a cada indisponibilidade do cliente.

## Consequências

### Positivas

- Uma falha transitória do cliente dentro da janela de retentativas ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)) não faz o evento se perder; o que esgota as retentativas fica na DLQ, visível e reprocessável. Combina com outbox e retry sem coordenação extra.
- Modelo conhecido pelos integradores, alinhado com provedores de mercado (`[09:25] Diego`).
- (proposta do autor, não discutida na reunião) O `X-Event-Id` pode servir também como chave de correlação entre outbox, histórico de entregas e logs.

### Negativas

- O cliente precisa implementar deduplicação; integrações ingênuas podem processar o mesmo evento duas vezes (`[09:25] Sofia`).
- A correção da integração (deduplicação) passa a depender de documentação clara no portal (`[09:26] Marcos`).
- Reenvios aumentam o volume de chamadas ao cliente em cenários de lentidão.

### Trade-off

Trocamos a conveniência de o cliente receber cada evento exatamente uma vez pela simplicidade e robustez do lado da plataforma. Garantir exactly-once exigiria protocolo coordenado entre as partes; at-least-once com um identificador estável por evento resolve o problema com um custo pequeno e bem conhecido para o cliente.

## Referências

- Transcrição: `[09:15] Diego`, `[09:18] Diego`, `[09:24] Diego`, `[09:25] Bruno`, `[09:25] Diego`, `[09:25] Sofia`, `[09:26] Marcos`, `[09:26] Larissa`, `[09:42] Diego`, `[09:43] Diego`, `[09:44] Diego`, `[09:48] Larissa`
