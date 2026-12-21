# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint

## Status

Aceito — fechado em `[09:22] Sofia` ("Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h."). Confirmado no resumo final `[09:48] Larissa`.

- **Data:** 2026-12-20 (registro). Decisão tomada na reunião técnica de quinta-feira, 09:00–09:53.
- **Decisores:** Sofia (Segurança), Diego (Plataforma), Bruno (Pedidos), Larissa (Tech Lead), Marcos (Produto).
- **Relacionados:** [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md), [ADR-007](./ADR-007-payload-snapshot-com-filtro-na-insercao.md)

## Contexto

Os webhooks são apenas de saída, da plataforma para o cliente (`[09:02] Marcos`, `[09:03] Sofia`), e levam dados de pedidos para um endpoint fora da nossa infraestrutura. O cliente precisa conseguir validar que a requisição veio de nós e que ninguém adulterou o payload no caminho (`[09:19] Sofia`).

Forças em jogo:

- **Interoperabilidade.** HMAC-SHA256 é o padrão de mercado e "todo cliente sério tem biblioteca pra isso" (`[09:20] Sofia`).
- **Raio de dano de um vazamento.** Uma secret global faria um vazamento comprometer todos os clientes: "se vaza uma, vaza tudo" (`[09:21] Sofia`).
- **Vazamentos acontecem.** Já houve cliente que vazou a secret em log da própria aplicação (`[09:22] Diego`), então a troca de secret precisa ser possível sem interromper a integração.
- **Clientes com vários cadastros.** Um cliente pode ter vários endpoints e precisa saber qual cadastro originou cada envio (`[09:44] Sofia`).
- **Revisão de segurança.** Sofia quer pelo menos dois dias úteis antes do deploy para revisar HMAC e geração de secret (`[09:46] Sofia`).

## Decisão

- Cada requisição é **assinada com HMAC-SHA256 sobre o corpo do request**, e a assinatura vai no header **`X-Signature`** (`[09:20] Sofia`, `[09:22] Sofia`, `[09:44] Diego`).
- Cada endpoint de webhook tem **sua própria secret**; não existe secret global da plataforma (`[09:21] Sofia`). A configuração do webhook guarda url, secret, customer_id e estado ativo (`[09:21] Bruno`, `[09:21] Sofia`).
- A secret é **gerada pela plataforma e devolvida ao cliente na criação** do webhook (`[09:31] Marcos`).
- A secret é **rotacionável pela API**: ao rotacionar, a antiga continua válida em paralelo por **24 horas**, e depois deixa de valer (`[09:21] Sofia`).
- O envio inclui também o header `X-Webhook-Id`, para o cliente que tem vários cadastros saber qual deles originou o envio (`[09:44] Sofia`, `[09:45] Diego`). O conjunto completo de headers fica para a especificação.

A exigência de URL `https` é uma validação de schema, não parte desta decisão arquitetural (`[09:23] Sofia`).

Pontos que a reunião não definiu e que ficam para a especificação e para a revisão de segurança: qual secret assina as requisições durante as 24 horas de convivência; se o `X-Timestamp` (`[09:44] Diego`) entra no cálculo da assinatura; o formato de codificação da assinatura; e como a secret é guardada em repouso.

## Alternativas Consideradas

1. **Secret global da plataforma.** Descartada: um único vazamento comprometeria todos os endpoints de todos os clientes (`[09:21] Sofia`).
2. **Não assinar e confiar apenas no TLS.** (alternativa não discutida na reunião, registrada para completude) O TLS obrigatório (`[09:23] Sofia`) protege o transporte, mas não dá ao cliente como provar que a requisição partiu da plataforma, que é a necessidade levantada em `[09:19] Sofia`.

## Consequências

### Positivas

- O cliente verifica origem e integridade com bibliotecas comuns (`[09:20] Sofia`).
- Um vazamento fica restrito a um endpoint, e a rotação com 24 h de convivência permite trocar a secret sem janela de indisponibilidade (`[09:21] Sofia`).
- Como a secret é gerada pela plataforma (`[09:31] Marcos`), a qualidade dela não depende do cliente.

### Negativas

- Para assinar, a plataforma precisa ler a secret original; ela não pode ser guardada apenas como hash, como acontece com senhas. A forma de proteção em repouso não foi discutida.
- A secret é devolvida na resposta de criação do webhook (`[09:31] Marcos`) e pode vazar em log se algum código futuro logar o objeto de configuração: o `redactPaths` de `src/shared/logger/index.ts` não cobre um campo `secret`. O incidente citado em `[09:22] Diego` mostra que vazamento de secret por log acontece na prática.
- Durante a rotação, a plataforma convive com duas secrets válidas por endpoint, o que aumenta o estado a gerenciar.
- A assinatura sobre o corpo não impede, sozinha, o reenvio malicioso de uma requisição capturada; o `X-Timestamp` permite ao cliente detectar isso "se quiser" (`[09:44] Diego`).
- Toda integração depende de o cliente implementar a verificação corretamente.

### Trade-off

Trocamos simplicidade operacional (uma secret só, sem rotação) por isolamento entre endpoints e capacidade de resposta a vazamentos. O custo é guardar secrets recuperáveis por endpoint e gerenciar a convivência de duas secrets por 24 h, o que reforça a necessidade da revisão de segurança antes do deploy (`[09:46] Sofia`).

## Referências

- Transcrição: `[09:02] Marcos`, `[09:03] Sofia`, `[09:19] Sofia`, `[09:20] Sofia`, `[09:20] Bruno`, `[09:21] Sofia`, `[09:21] Bruno`, `[09:22] Diego`, `[09:22] Sofia`, `[09:23] Sofia`, `[09:31] Marcos`, `[09:44] Diego`, `[09:44] Sofia`, `[09:45] Diego`, `[09:46] Sofia`, `[09:48] Larissa`
- Código: `src/shared/logger/index.ts` (`redactPaths`)
