# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) do sistema de webhooks de notificação de pedidos, um arquivo por decisão.

**Convenção.** Arquivos nomeados `ADR-NNN-titulo-em-kebab-case.md`, numerados em sequência (`ADR-001`, `ADR-002`, ...), no formato MADR com as seções Status, Contexto, Decisão, Alternativas Consideradas e Consequências.

## Índice

| ADR | Título | Status |
| --- | --- | --- |
| [ADR-001](./ADR-001-outbox-transacional-no-mysql.md) | Outbox transacional no MySQL | Aceito |
| [ADR-002](./ADR-002-worker-separado-com-polling.md) | Worker em processo separado com polling de 2 segundos | Aceito |
| [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial e DLQ em tabela separada | Aceito |
| [ADR-004](./ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint | Aceito |
| [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com X-Event-Id para deduplicação no cliente | Aceito |
| [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto no módulo de webhooks | Aceito |
| [ADR-007](./ADR-007-payload-snapshot-com-filtro-na-insercao.md) | Payload renderizado na inserção (snapshot) e filtro de eventos na inserção da outbox | Aceito |
