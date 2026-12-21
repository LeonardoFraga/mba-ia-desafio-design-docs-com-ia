# Tracker de rastreabilidade — Sistema de Webhooks de Notificação de Pedidos

Este tracker liga cada item registrado no [PRD](./PRD.md), no [RFC](./RFC.md), no [FDD](./FDD.md) e nos sete [ADRs](./adrs/) à sua origem: uma fala da reunião técnica ([`TRANSCRICAO.md`](../TRANSCRICAO.md)) ou um arquivo do código existente. Há uma tabela por documento, todas com o mesmo cabeçalho, e uma linha por item; quando o mesmo item aparece em mais de um documento, cada documento tem a sua linha, com ID próprio. O ID é derivado do ID que o documento já dá, com o prefixo do documento e número com dois dígitos (`Q6` do RFC vira `RFC-Q06`; `OT-01` do FDD vira `FDD-OT-01`; no PRD, `PRD-FR-01` já traz o prefixo e fica igual), ou é criado no padrão `<DOC>-<CATEGORIA>-<nº>`, numerado na ordem em que o item aparece no documento. **Localização**: para `TRANSCRICAO`, `[hh:mm] Nome` exatamente como na transcrição (uma fala principal; no máximo duas, separadas por `; `), e a fala diz o que o Conteúdo afirma; para `CODIGO`, o caminho de um arquivo que existe no repositório. Arquivos que a feature ainda vai criar nunca aparecem como Fonte `CODIGO`.

**Legenda de Tipo.** Requisito Funcional e Requisito Não Funcional (o que o sistema faz e com que qualidade); Decisão (escolha fechada); Restrição (limite imposto pela reunião ou pelo código); Trade-off (o que se ganha e o que se paga numa decisão); Alternativa Descartada; Fora de Escopo (Descartado) e Fora de Escopo (Adiado); Questão em Aberto; Risco; Objetivo/Métrica; Contrato (endpoint, header, campo, modelo de dados); Erro (código de erro); Integração (ponto de contato com um arquivo existente); Fluxo (sequência de passos ou cenário de uso); Critério de Aceite; Dependência (de pessoa, processo ou biblioteca); Observabilidade; Proposta (pendente).

**Itens "Proposta do autor — pendente de revisão".** São definições que a reunião não fez e que o documento precisou fazer. Não vêm literalmente da reunião, mas cada uma nasce de algo: uma lacuna levantada numa fala ou um padrão do código. Elas aparecem com Tipo `Proposta (pendente)`, com o Conteúdo dizendo o que é proposta e com a Fonte apontando para a origem da lacuna ou do padrão. Quando só parte de um item é proposta (por exemplo, o path de um endpoint cuja operação foi decidida na reunião, ou a mitigação de um risco que o código evidencia), o Tipo segue o item e o Conteúdo diz qual parte é proposta.

**Como se calcula o % de Fonte TRANSCRICAO.** O resumo abaixo conta todas as linhas cuja Localização é um `[hh:mm] Nome` existente na transcrição, inclusive as linhas `Proposta (pendente)`, que apontam para a fala que originou a lacuna: 437 de 549 linhas (79,6%). Excluindo as 87 propostas do numerador e do denominador (73 delas com Fonte TRANSCRICAO e 14 com CODIGO), são 364 de 462 linhas (78,8%).

**O que conta como item identificável.** PRD: cenários de uso, objetivos, itens fora de escopo, requisitos funcionais e não funcionais, decisões, dependências, riscos, critérios de aceitação, ações de validação e questões em aberto. RFC: restrições e fatos de contexto, passos da proposta, alternativas, questões Q1 a Q12, impactos, riscos, ADRs relacionados e próximos passos. FDD: objetivos técnicos, exclusões, decisões e modelos de dados, constantes, fluxos, endpoints, regras de validação, headers, campos do payload, semântica de resposta, códigos de erro, estratégias de resiliência, métricas, logs, tracing, segurança, integrações com arquivos existentes, arquivos novos, dependências, compatibilidade, testes, critérios de aceite, riscos, questões em aberto e cada proposta do autor que não esteja já numa dessas linhas. ADRs: cada item da Decisão, cada alternativa, o trade-off, os pontos declarados como não definidos e as referências a código do contexto e das consequências. Resumos que só repetem itens detalhados em outra seção (TL;DR, resumo da feature, escopo incluso) não entram na contagem.

## Resumo de cobertura

Números gerados por script a partir das tabelas deste arquivo, dos próprios documentos e da transcrição; não são estimativa. O inventário de itens identificáveis é extraído das tabelas, listas e seções de cada documento, conforme a definição acima.

- **Linhas no tracker:** 549.
- **Por Fonte:** TRANSCRICAO 437 (79,6%); CODIGO 112 (20,4%).
- **Localizações válidas:** 437 de 437 linhas TRANSCRICAO com `[hh:mm] Nome` existente na transcrição (79,6% do total de linhas); 112 de 112 linhas CODIGO com arquivo existente no repositório.
- **Propostas do autor:** 87 linhas com Tipo `Proposta (pendente)`.
- **Por Tipo:** Proposta (pendente) 87; Decisão 80; Integração 47; Questão em Aberto 39; Alternativa Descartada 39; Critério de Aceite 38; Contrato 34; Risco 29; Dependência 27; Restrição 17; Requisito Funcional 16; Trade-off 16; Objetivo/Métrica 15; Fora de Escopo (Adiado) 15; Requisito Não Funcional 15; Fluxo 14; Erro 11; Fora de Escopo (Descartado) 7; Observabilidade 3.
- **Por documento** (linhas no tracker; itens identificáveis com linha / total; cobertura):
  - `docs/PRD.md`: 103 linhas; 103/103 itens; 100,0%.
  - `docs/RFC.md`: 53 linhas; 53/53 itens; 100,0%.
  - `docs/FDD.md`: 300 linhas; 300/300 itens; 100,0%.
  - `docs/adrs/ADR-001-outbox-transacional-no-mysql.md`: 13 linhas; 13/13 itens; 100,0%.
  - `docs/adrs/ADR-002-worker-separado-com-polling.md`: 14 linhas; 14/14 itens; 100,0%.
  - `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md`: 13 linhas; 13/13 itens; 100,0%.
  - `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md`: 11 linhas; 11/11 itens; 100,0%.
  - `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md`: 9 linhas; 9/9 itens; 100,0%.
  - `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md`: 22 linhas; 22/22 itens; 100,0%.
  - `docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md`: 11 linhas; 11/11 itens; 100,0%.
  - **Total**: 549 linhas; 549/549 itens; 100,0%.
- **Metas:** cobertura >= 80% em cada documento: atendida; >= 70% das linhas com TRANSCRICAO válida: atendida; >= 5 linhas CODIGO com arquivo real: atendida.

## PRD (`docs/PRD.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CEN-01 | docs/PRD.md | Fluxo | Cenário: usuário cadastra webhook HTTPS com status de interesse (ex.: só SHIPPED e DELIVERED); a plataforma gera e devolve a secret | TRANSCRICAO | [09:31] Marcos; [09:33] Marcos |
| PRD-CEN-02 | docs/PRD.md | Fluxo | Cenário: pedido passa a SHIPPED e o endpoint recebe em menos de 10 s o pedido, o status anterior e o novo; itens só consultando o pedido | TRANSCRICAO | [09:02] Marcos; [09:43] Diego |
| PRD-CEN-03 | docs/PRD.md | Fluxo | Cenário: endpoint do cliente recalcula o HMAC com a secret e descarta chamadas que não conferem | TRANSCRICAO | [09:20] Sofia; [09:19] Sofia |
| PRD-CEN-04 | docs/PRD.md | Fluxo | Cenário: cliente recebe o mesmo evento duas vezes (at-least-once) e descarta a repetição pelo identificador do evento | TRANSCRICAO | [09:25] Diego; [09:24] Diego |
| PRD-CEN-05 | docs/PRD.md | Fluxo | Cenário: suspeita de vazamento da secret em log do cliente; nova secret pela API, anterior válida por 24 h | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| PRD-CEN-06 | docs/PRD.md | Fluxo | Cenário: cliente consulta as últimas 100 entregas com sucesso/falha, conteúdo, resposta e tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-07 | docs/PRD.md | Fluxo | Cenário: endpoint fora 2 h é coberto pelas retentativas; acima de ~15 h o evento vai à DLQ e um ADMIN reenvia, com registro de quem fez | TRANSCRICAO | [09:16] Diego; [09:18] Diego |
| PRD-OBJ-01 | docs/PRD.md | Objetivo/Métrica | Notificação percebida como tempo real: menos de 10 s entre a mudança de status e a chegada, com endpoint disponível | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Proposta (pendente) | Proposta: meta "3 de 3" clientes solicitantes (Atlas, MaxDistribuição, Nova Cargo) recebendo notificações em produção | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-03 | docs/PRD.md | Objetivo/Métrica | Feature em produção até o fim de novembro, com a revisão de segurança concluída | TRANSCRICAO | [09:45] Marcos; [09:46] Sofia |
| PRD-OBJ-04 | docs/PRD.md | Objetivo/Métrica | Zero mudanças de status confirmadas sem o evento correspondente registrado | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| PRD-OBJ-05 | docs/PRD.md | Objetivo/Métrica | Janela de retentativas de ~14 h 36 min antes da DLQ, cobrindo manutenção de 2 h já vista | TRANSCRICAO | [09:17] Diego; [09:16] Diego |
| PRD-OBJ-06 | docs/PRD.md | Proposta (pendente) | Proposta: medir o polling dos clientes antes e depois da adoção; a reunião não definiu baseline nem alvo | TRANSCRICAO | [09:00] Marcos |
| PRD-FORA-01 | docs/PRD.md | Fora de Escopo (Descartado) | Painel visual para o cliente; só endpoints, painel é projeto separado do time de frontend | TRANSCRICAO | [09:40] Larissa; [09:39] Marcos |
| PRD-FORA-02 | docs/PRD.md | Fora de Escopo (Adiado) | Alerta por e-mail quando o webhook falha repetidamente; talvez na próxima fase, após medir impacto | TRANSCRICAO | [09:37] Larissa; [09:37] Marcos |
| PRD-FORA-03 | docs/PRD.md | Fora de Escopo (Adiado) | Rate limiting de envio por cliente: observar e implementar se virar problema | TRANSCRICAO | [09:39] Diego; [09:39] Larissa |
| PRD-FORA-04 | docs/PRD.md | Fora de Escopo (Adiado) | Múltiplos processos de entrega em paralelo (partição ou lock): problema do futuro | TRANSCRICAO | [09:13] Diego; [09:12] Diego |
| PRD-FORA-05 | docs/PRD.md | Fora de Escopo (Descartado) | Garantia de ordem global entre pedidos: não requerida, limitação conhecida | TRANSCRICAO | [09:14] Marcos; [09:13] Larissa |
| PRD-FORA-06 | docs/PRD.md | Fora de Escopo (Descartado) | Entrega exactly-once: exigiria coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| PRD-FORA-07 | docs/PRD.md | Fora de Escopo (Descartado) | Itens do pedido no conteúdo da notificação, para não inflar | TRANSCRICAO | [09:43] Diego; [09:44] Bruno |
| PRD-FORA-08 | docs/PRD.md | Fora de Escopo (Adiado) | Arquivamento de eventos entregues (~30 dias): fora do escopo da feature | TRANSCRICAO | [09:08] Diego |
| PRD-FORA-09 | docs/PRD.md | Fora de Escopo (Adiado) | Restringir a gestão de webhooks por perfil; qualquer autenticado por enquanto | TRANSCRICAO | [09:37] Sofia; [09:36] Marcos |
| PRD-FORA-10 | docs/PRD.md | Fora de Escopo (Descartado) | Webhooks de entrada: os clientes querem receber, não mandar | TRANSCRICAO | [09:02] Marcos; [09:03] Sofia |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Notificar o cliente, em cada webhook ativo, quando o status de um pedido dele muda | TRANSCRICAO | [09:00] Marcos; [09:21] Bruno |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Cadastrar webhook pela API com destino, status de interesse e cliente informado (não deduzido do usuário logado) | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Editar webhook cadastrado | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Listar os webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Cada webhook escolhe os status de pedido que quer receber e só é notificado deles | TRANSCRICAO | [09:33] Marcos; [09:33] Bruno |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Notificação assinada para o cliente validar origem e integridade | TRANSCRICAO | [09:19] Sofia; [09:20] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Pedir nova secret pela API; a anterior vale por um período de transição | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Identificador único do evento para deduplicação e identificação do webhook de origem | TRANSCRICAO | [09:25] Diego; [09:44] Sofia |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Conteúdo: pedido (id e número), status anterior e novo, cliente, total e momento, no estado da mudança; sem itens | TRANSCRICAO | [09:43] Diego; [09:52] Larissa |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Retentativas automáticas com intervalos crescentes quando o endpoint não confirma | TRANSCRICAO | [09:15] Diego; [09:17] Larissa |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Esgotadas as retentativas, evento guardado na DLQ com conteúdo, motivo e horário | TRANSCRICAO | [09:18] Diego |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | ADMIN reenvia evento da DLQ; reenvio registrado com quem executou | TRANSCRICAO | [09:36] Sofia; [09:18] Diego |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas com sucesso/falha, conteúdo, resposta e tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência abaixo de 10 s com endpoint disponível; busca a cada 2 s é o meio | TRANSCRICAO | [09:02] Marcos; [09:09] Diego |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Atomicidade: sem status alterado sem evento; falha do cliente nunca desfaz a mudança | TRANSCRICAO | [09:40] Bruno; [09:04] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Isolamento: entrega não trava status de outros pedidos e roda em processo separado da API | TRANSCRICAO | [09:04] Bruno; [09:11] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | At-least-once: evento enviado até a confirmação ou até esgotar as retentativas (depois DLQ); pode chegar mais de uma vez; cliente deduplica pelo identificador | TRANSCRICAO | [09:24] Diego; [09:25] Diego |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Até 5 retentativas após o envio inicial, 1 min/5 min/30 min/2 h/12 h (~14 h 36 min); a contagem é proposta do autor (ADR-003) | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 s por envio; estouro conta como falha e entra nas retentativas | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Notificação de no máximo 64 KB; acima disso erro, sem truncar | TRANSCRICAO | [09:24] Larissa; [09:23] Sofia |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Assinatura HMAC-SHA256 sobre o corpo | TRANSCRICAO | [09:22] Sofia; [09:20] Sofia |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Secret própria por endpoint, nunca global | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Secret anterior válida por 24 h após a rotação | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-11 | docs/PRD.md | Requisito Não Funcional | HTTPS obrigatório; endereço não HTTPS recusado com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-12 | docs/PRD.md | Requisito Não Funcional | Reenvio da DLQ exige ADMIN e gera auditoria; demais operações qualquer autenticado nesta fase | TRANSCRICAO | [09:36] Sofia; [09:37] Sofia |
| PRD-NFR-13 | docs/PRD.md | Requisito Não Funcional | Ordem por pedido com um único processo de entrega; sem ordem global | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| PRD-NFR-14 | docs/PRD.md | Requisito Não Funcional | Sem infraestrutura nova: MySQL e stack existentes | TRANSCRICAO | [09:07] Diego; [09:11] Diego |
| PRD-DEC-01 | docs/PRD.md | Trade-off | Outbox na transação: falha ao registrar o evento impede a mudança de status; em troca, nenhuma mudança sem notificação | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| PRD-DEC-02 | docs/PRD.md | Trade-off | Processo separado com busca a cada 2 s: até 2 s de espera, um processo a mais, ordem só por pedido | TRANSCRICAO | [09:10] Larissa; [09:12] Diego |
| PRD-DEC-03 | docs/PRD.md | Trade-off | Retentativas por ~15 h e DLQ com reenvio manual; sem alerta automático nesta fase | TRANSCRICAO | [09:17] Larissa; [09:37] Larissa |
| PRD-DEC-04 | docs/PRD.md | Trade-off | HMAC-SHA256, secret por endpoint e rotação com 24 h; cliente implementa a validação | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-05 | docs/PRD.md | Trade-off | At-least-once com identificador único; deduplicação fica com o cliente | TRANSCRICAO | [09:26] Larissa; [09:25] Diego |
| PRD-DEC-06 | docs/PRD.md | Trade-off | Reuso dos padrões do projeto; herda as limitações atuais, como o modelo de permissões | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-07 | docs/PRD.md | Trade-off | Conteúdo enxuto fixado na mudança e filtro por status no registro; sem efeito retroativo | TRANSCRICAO | [09:52] Larissa; [09:33] Marcos |
| PRD-DEP-01 | docs/PRD.md | Integração | `OrderService.changeStatus` é o ponto onde o evento nasce, dentro da transação existente | CODIGO | src/modules/orders/order.service.ts |
| PRD-DEP-02 | docs/PRD.md | Dependência | Máquina de estados de pedidos define os status que o cliente pode escolher | CODIGO | src/modules/orders/order.status.ts |
| PRD-DEP-03 | docs/PRD.md | Dependência | Banco MySQL existente guarda configuração, eventos, DLQ e histórico | CODIGO | prisma/schema.prisma |
| PRD-DEP-04 | docs/PRD.md | Dependência | Autenticação existente e perfil ADMIN para o reenvio | CODIGO | src/middlewares/auth.middleware.ts |
| PRD-DEP-05 | docs/PRD.md | Dependência | Cadastro de clientes (`Customer`): cada webhook pertence a um cliente | CODIGO | prisma/schema.prisma |
| PRD-DEP-06 | docs/PRD.md | Dependência | Revisão de segurança de pelo menos 2 dias úteis antes do deploy (Sofia) | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| PRD-DEP-07 | docs/PRD.md | Dependência | Sessão de revisão do design com Bruno e Diego antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-08 | docs/PRD.md | Dependência | Documentação de integração no portal de desenvolvedor, destacando at-least-once (Marcos) | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-09 | docs/PRD.md | Dependência | Confirmação do prazo com a Atlas e atualização dos clientes (Marcos) | TRANSCRICAO | [09:47] Marcos; [09:49] Marcos |
| PRD-DEP-10 | docs/PRD.md | Dependência | Endpoints dos clientes: HTTPS, resposta em até 10 s, validação de assinatura e deduplicação | TRANSCRICAO | [09:23] Sofia; [09:42] Diego |
| PRD-RISCO-01 | docs/PRD.md | Risco | Cliente não deduplica e processa o mesmo evento duas vezes; mitigação: id único e portal | TRANSCRICAO | [09:25] Sofia; [09:26] Marcos |
| PRD-RISCO-02 | docs/PRD.md | Risco | Endpoint fora por mais de ~15 h: evento na DLQ e cliente não avisado (e-mail adiado) | TRANSCRICAO | [09:17] Marcos; [09:37] Larissa |
| PRD-RISCO-03 | docs/PRD.md | Risco | Processo de entrega parado ou lento atrasa notificações além de 10 s | TRANSCRICAO | [09:07] Bruno; [09:11] Diego |
| PRD-RISCO-04 | docs/PRD.md | Risco | Prazo: Atlas quer para o fim de novembro e pode migrar se não sair até o fim do trimestre | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos |
| PRD-RISCO-05 | docs/PRD.md | Risco | `User` sem vínculo com `Customer`: qualquer autenticado gerencia webhooks e vê histórico de qualquer cliente | CODIGO | prisma/schema.prisma |
| PRD-RISCO-06 | docs/PRD.md | Risco | Vazamento de secret em log ou em repouso; proteção em repouso não discutida | TRANSCRICAO | [09:22] Diego; [09:21] Sofia |
| PRD-RISCO-07 | docs/PRD.md | Risco | Retentativas reordenam eventos do mesmo pedido | TRANSCRICAO | [09:12] Diego; [09:15] Diego |
| PRD-RISCO-08 | docs/PRD.md | Risco | Rajada de eventos sobrecarrega o endpoint do cliente (ex.: 50 pedidos em um minuto) | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| PRD-CA-01 | docs/PRD.md | Critério de Aceite | Cadastro com HTTPS devolve a secret gerada; endereço não HTTPS recusado | TRANSCRICAO | [09:31] Marcos; [09:23] Sofia |
| PRD-CA-02 | docs/PRD.md | Critério de Aceite | Editar, listar e remover webhook; removido não recebe notificações posteriores | TRANSCRICAO | [09:33] Bruno |
| PRD-CA-03 | docs/PRD.md | Critério de Aceite | Webhook interessado em SHIPPED recebe a notificação em menos de 10 s | TRANSCRICAO | [09:02] Marcos; [09:33] Marcos |
| PRD-CA-04 | docs/PRD.md | Critério de Aceite | Webhook só de SHIPPED e DELIVERED não é notificado quando o pedido vira PAID | TRANSCRICAO | [09:33] Marcos |
| PRD-CA-05 | docs/PRD.md | Critério de Aceite | Assinatura confere com a secret do próprio webhook e não com a de outro | TRANSCRICAO | [09:22] Sofia; [09:21] Sofia |
| PRD-CA-06 | docs/PRD.md | Critério de Aceite | Após rotação, secret anterior aceita por 24 h e depois rejeitada | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-07 | docs/PRD.md | Critério de Aceite | Notificação traz id do evento, webhook, pedido, status, cliente e total, sem itens; id igual nas retentativas | TRANSCRICAO | [09:43] Diego; [09:25] Diego |
| PRD-CA-08 | docs/PRD.md | Critério de Aceite | Falha ao registrar o evento impede a mudança de status; endpoint fora não impede | TRANSCRICAO | [09:40] Bruno; [09:04] Bruno |
| PRD-CA-09 | docs/PRD.md | Critério de Aceite | Sem resposta em 10 s ou falha: retenta em 1 min/5 min/30 min/2 h/12 h e para no primeiro sucesso | TRANSCRICAO | [09:17] Diego; [09:42] Diego |
| PRD-CA-10 | docs/PRD.md | Critério de Aceite | Evento que falhou em todas as tentativas aparece na DLQ com conteúdo, motivo e horário | TRANSCRICAO | [09:18] Diego |
| PRD-CA-11 | docs/PRD.md | Critério de Aceite | ADMIN reenvia da DLQ com registro de quem fez; usuário sem ADMIN é negado | TRANSCRICAO | [09:36] Sofia; [09:36] Larissa |
| PRD-CA-12 | docs/PRD.md | Critério de Aceite | Histórico devolve no máximo as 100 entregas mais recentes, com os campos pedidos | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-13 | docs/PRD.md | Critério de Aceite | Notificação acima de 64 KB não é enviada nem truncada, e a falha fica registrada | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| PRD-CA-14 | docs/PRD.md | Critério de Aceite | Revisão de segurança concluída antes do deploy, com 2 dias úteis reservados | TRANSCRICAO | [09:46] Sofia |
| PRD-VAL-01 | docs/PRD.md | Critério de Aceite | Critérios 1 a 13 viram testes ponta a ponta, já previstos na estimativa do time | TRANSCRICAO | [09:46] Larissa |
| PRD-VAL-02 | docs/PRD.md | Dependência | Revisão de segurança de HMAC e geração de secret como condição para liberar | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| PRD-VAL-03 | docs/PRD.md | Dependência | Revisão do design com Bruno e Diego antes de começar a codar | TRANSCRICAO | [09:50] Larissa |
| PRD-VAL-04 | docs/PRD.md | Proposta (pendente) | Proposta: validar a meta "3 de 3" com cada cliente cadastrando, recebendo, validando assinatura e deduplicando | TRANSCRICAO | [09:00] Marcos; [09:26] Marcos |
| PRD-VAL-05 | docs/PRD.md | Proposta (pendente) | Proposta: conferir a latência pelos dados de entrega já registrados, sem ferramenta nova | TRANSCRICAO | [09:34] Marcos |
| PRD-QA-01 | docs/PRD.md | Questão em Aberto | Evento na criação do pedido não discutido: `create()` não passa por `changeStatus` (RFC Q7) | CODIGO | src/modules/orders/order.service.ts |
| PRD-QA-02 | docs/PRD.md | Questão em Aberto | Cliente indicado no corpo ou no caminho da chamada (RFC Q6) | TRANSCRICAO | [09:32] Larissa |
| PRD-QA-03 | docs/PRD.md | Questão em Aberto | Qual secret assina durante as 24 h de rotação (RFC Q8) | TRANSCRICAO | [09:21] Sofia |
| PRD-QA-04 | docs/PRD.md | Questão em Aberto | Quais respostas contam como falha e destino da notificação acima de 64 KB (RFC Q9) | TRANSCRICAO | [09:42] Diego; [09:24] Larissa |
| PRD-QA-05 | docs/PRD.md | Questão em Aberto | Ordem durante retentativas: retry segura ou não os eventos seguintes do pedido (RFC Q12) | TRANSCRICAO | [09:12] Diego; [09:15] Diego |
| PRD-QA-06 | docs/PRD.md | Questão em Aberto | Reenvio da DLQ mantém o identificador (RFC Q10) e destino de pendentes de webhook removido (RFC Q11) | TRANSCRICAO | [09:18] Diego; [09:25] Diego |
| PRD-QA-07 | docs/PRD.md | Fora de Escopo (Adiado) | Adiados para fases futuras: rate limiting, e-mail, múltiplos workers, arquivamento, permissões | TRANSCRICAO | [09:48] Larissa |

## RFC (`docs/RFC.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| RFC-CTX-01 | docs/RFC.md | Objetivo/Métrica | Para os clientes, "tempo real" é abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-02 | docs/RFC.md | Restrição | Fluxo só de saída: a plataforma notifica, o cliente não envia eventos | TRANSCRICAO | [09:02] Marcos; [09:03] Sofia |
| RFC-CTX-03 | docs/RFC.md | Integração | Rota de pedidos que os clientes consultam hoje (`GET /orders`), montada sob `/api/v1` | CODIGO | src/modules/orders/order.routes.ts |
| RFC-CTX-04 | docs/RFC.md | Integração | `OrderService.changeStatus` roda numa transação Prisma que atualiza o pedido, grava `order_status_history` e ajusta estoque | CODIGO | src/modules/orders/order.service.ts |
| RFC-RESTR-01 | docs/RFC.md | Restrição | Falha do cliente não pode desfazer a mudança de status | TRANSCRICAO | [09:04] Bruno |
| RFC-RESTR-02 | docs/RFC.md | Restrição | Não pode haver status alterado sem evento | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| RFC-RESTR-03 | docs/RFC.md | Restrição | Time pequeno, sem infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| RFC-PROP-01 | docs/RFC.md | Decisão | Outbox transacional: `publishWebhookEvent(tx, ...)` grava o evento dentro de `changeStatus`; falha faz rollback; só entram eventos com interessado, com payload da transição | TRANSCRICAO | [09:41] Bruno; [09:40] Bruno |
| RFC-PROP-02 | docs/RFC.md | Decisão | Worker em processo próprio (novo entry-point no molde de `src/server.ts`, `npm run worker`), PrismaClient próprio, polling de 2 s, um único worker | TRANSCRICAO | [09:11] Larissa; [09:09] Diego |
| RFC-PROP-03 | docs/RFC.md | Decisão | Entrega HTTPS assinada com HMAC-SHA256, secret por endpoint rotacionável com 24 h; at-least-once com `X-Event-Id` | TRANSCRICAO | [09:22] Sofia; [09:26] Larissa |
| RFC-PROP-04 | docs/RFC.md | Decisão | Falha ou timeout de 10 s agenda retry 1m/5m/30m/2h/12h; esgotado, vai para a tabela de dead letter | TRANSCRICAO | [09:17] Larissa; [09:42] Diego |
| RFC-PROP-05 | docs/RFC.md | Requisito Funcional | API autenticada para cadastrar, editar, remover e listar webhooks, rotacionar secret e consultar entregas | TRANSCRICAO | [09:33] Bruno; [09:31] Marcos |
| RFC-PROP-06 | docs/RFC.md | Decisão | Replay restrito a ADMIN devolve item da DLQ à outbox e registra quem executou | TRANSCRICAO | [09:36] Sofia; [09:18] Diego |
| RFC-PROP-07 | docs/RFC.md | Decisão | Tudo em um novo módulo `webhooks` dentro de `src/modules/`, com os padrões existentes: `AppError` com `WEBHOOK_*`, Pino, Zod, `requireRole`, UUID | TRANSCRICAO | [09:30] Larissa; [09:27] Bruno |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | HTTP síncrono no service de orders: pesa a transação, cliente lento trava outros pedidos | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Redis Streams / Redis Cluster: infraestrutura nova para time pequeno, overengineering | TRANSCRICAO | [09:07] Diego; [09:07] Larissa |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Trigger / NOTIFY-LISTEN: MySQL não tem listener, trigger só executa SQL | TRANSCRICAO | [09:09] Diego; [09:09] Bruno |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Worker no processo da API: se a API reinicia, perde o worker | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa Descartada | Retry indefinido (evento pendurado) ou só 3 tentativas (morre em indisponibilidade de 2 h) | TRANSCRICAO | [09:15] Diego; [09:16] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa Descartada | Secret global: se vaza uma, vaza tudo | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-07 | docs/RFC.md | Alternativa Descartada | Exactly-once: coordenação dos dois lados, muito mais complexo | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-08 | docs/RFC.md | Alternativa Descartada | Payload renderizado no envio: o pedido pode mudar até a entrega | TRANSCRICAO | [09:52] Larissa; [09:51] Bruno |
| RFC-Q01 | docs/RFC.md | Questão em Aberto | Adiada: rate limiting de envio por cliente; observar e decidir | TRANSCRICAO | [09:39] Larissa; [09:38] Diego |
| RFC-Q02 | docs/RFC.md | Questão em Aberto | Adiada: alerta por e-mail em falhas repetidas, próxima fase | TRANSCRICAO | [09:37] Larissa; [09:37] Marcos |
| RFC-Q03 | docs/RFC.md | Questão em Aberto | Adiada: múltiplos workers e garantia de ordem (partição por `order_id` ou lock) | TRANSCRICAO | [09:13] Diego; [09:13] Larissa |
| RFC-Q04 | docs/RFC.md | Questão em Aberto | Adiada: retenção e arquivamento da outbox ("30 dias ou assim") | TRANSCRICAO | [09:08] Diego |
| RFC-Q05 | docs/RFC.md | Questão em Aberto | Adiada: endurecer permissões do CRUD de webhooks | TRANSCRICAO | [09:37] Sofia |
| RFC-Q06 | docs/RFC.md | Questão em Aberto | `customer_id` no body ou no path | TRANSCRICAO | [09:32] Larissa |
| RFC-Q07 | docs/RFC.md | Questão em Aberto | Criação do pedido (`PENDING`) gera evento? Não discutido; `create()` não passa por `changeStatus` | CODIGO | src/modules/orders/order.service.ts |
| RFC-Q08 | docs/RFC.md | Questão em Aberto | Qual secret assina nas 24 h; `X-Timestamp` no HMAC; codificação da assinatura | TRANSCRICAO | [09:21] Sofia; [09:44] Diego |
| RFC-Q09 | docs/RFC.md | Questão em Aberto | Quais respostas contam como falha; estado "falhou" e DLQ; payload acima de 64 KB direto à DLQ | TRANSCRICAO | [09:42] Diego; [09:08] Diego |
| RFC-Q10 | docs/RFC.md | Questão em Aberto | Replay mantém o `X-Event-Id` original? | TRANSCRICAO | [09:18] Diego; [09:25] Diego |
| RFC-Q11 | docs/RFC.md | Questão em Aberto | Outbox por evento ou por endpoint; pendentes de webhook editado ou removido | TRANSCRICAO | [09:44] Sofia; [09:33] Bruno |
| RFC-Q12 | docs/RFC.md | Questão em Aberto | Retry de um evento segura os seguintes do mesmo pedido? Não discutido | TRANSCRICAO | [09:12] Diego; [09:15] Diego |
| RFC-IMPACTO-01 | docs/RFC.md | Trade-off | `changeStatus` ganha leitura da configuração e escrita na outbox; erro nessa escrita impede a mudança (intencional) | TRANSCRICAO | [09:40] Bruno |
| RFC-IMPACTO-02 | docs/RFC.md | Trade-off | Novo processo a operar (`npm run worker`), consultando o banco a cada 2 s mesmo sem eventos | TRANSCRICAO | [09:11] Larissa; [09:09] Diego |
| RFC-IMPACTO-03 | docs/RFC.md | Integração | Novas tabelas no mesmo MySQL e novas rotas sob `/api/v1` | CODIGO | src/app.ts |
| RFC-RISCO-01 | docs/RFC.md | Risco | Guarda da secret em repouso não discutida (HMAC exige secret recuperável); mitigação: revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| RFC-RISCO-02 | docs/RFC.md | Risco | `redactPaths` do logger não cobre `secret`; mitigação é proposta do autor (incluir o campo) | CODIGO | src/shared/logger/index.ts |
| RFC-RISCO-03 | docs/RFC.md | Risco | Schema não liga `User` a `Customer`: qualquer autenticado gerencia webhooks de qualquer customer | CODIGO | prisma/schema.prisma |
| RFC-RISCO-04 | docs/RFC.md | Risco | Cliente fora por mais de ~15 h perde a janela de retry; DLQ com replay ADMIN, aceito | TRANSCRICAO | [09:17] Marcos; [09:18] Diego |
| RFC-RISCO-05 | docs/RFC.md | Risco | Prazo comercial: Atlas pode migrar para o concorrente; três sprints com revisão incluída | TRANSCRICAO | [09:00] Marcos; [09:47] Larissa |
| RFC-ADR-01 | docs/RFC.md | Decisão | ADR-001 relacionado: evento gravado na transação de `changeStatus` | TRANSCRICAO | [09:08] Larissa; [09:40] Bruno |
| RFC-ADR-02 | docs/RFC.md | Decisão | ADR-002 relacionado: processo próprio, polling de 2 s, single-worker | TRANSCRICAO | [09:10] Larissa; [09:11] Diego |
| RFC-ADR-03 | docs/RFC.md | Decisão | ADR-003 relacionado: 1 envio + 5 retentativas, timeout de 10 s, DLQ e replay ADMIN | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| RFC-ADR-04 | docs/RFC.md | Decisão | ADR-004 relacionado: secret por endpoint, rotação com 24 h de convivência | TRANSCRICAO | [09:22] Sofia |
| RFC-ADR-05 | docs/RFC.md | Decisão | ADR-005 relacionado: deduplicação no cliente pelo UUID do evento | TRANSCRICAO | [09:26] Larissa; [09:25] Diego |
| RFC-ADR-06 | docs/RFC.md | Decisão | ADR-006 relacionado: módulo no padrão existente, `WEBHOOK_*`, `publishWebhookEvent` | TRANSCRICAO | [09:30] Larissa; [09:41] Bruno |
| RFC-ADR-07 | docs/RFC.md | Decisão | ADR-007 relacionado: snapshot enxuto e filtro de status na inserção | TRANSCRICAO | [09:52] Bruno; [09:34] Bruno |
| RFC-PASSO-01 | docs/RFC.md | Dependência | Sessão de revisão do design com Bruno e Diego antes de codar | TRANSCRICAO | [09:50] Larissa |
| RFC-PASSO-02 | docs/RFC.md | Dependência | Prazo da Atlas: fim de novembro; estimativa de três sprints com revisão de segurança no fim | TRANSCRICAO | [09:45] Marcos; [09:47] Larissa |
| RFC-PASSO-03 | docs/RFC.md | Dependência | Pelo menos dois dias úteis para Sofia revisar HMAC e geração de secret antes do deploy | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| RFC-PASSO-04 | docs/RFC.md | Dependência | Documentação da integração e da semântica at-least-once no portal, com Marcos | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |

## ADR-001 (`docs/adrs/ADR-001-outbox-transacional-no-mysql.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-001-CTX-01 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Integração | `changeStatus` executa `tx.order.update`, `tx.orderStatusHistory.create` e `debitStock`/`replenishStock` dentro de `$transaction` | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-CTX-02 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Restrição | O ambiente do projeto sobe apenas o MySQL | CODIGO | docker-compose.yml |
| ADR-001-DEC-01 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Decisão | Gravar o evento em `webhook_outbox` dentro da mesma transação Prisma de `changeStatus` | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| ADR-001-DEC-02 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Decisão | Falha na inserção da outbox faz rollback da transação inteira | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| ADR-001-DEC-03 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Decisão | A chamada HTTP sai da transação e passa a um worker separado | TRANSCRICAO | [09:06] Diego |
| ADR-001-DEC-04 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Decisão | Tabela com estado do evento (pendente, processando, falhou, entregue) e índices para ler os pendentes | TRANSCRICAO | [09:08] Diego |
| ADR-001-DEC-05 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Decisão | Ponto de inserção: `publishWebhookEvent(tx, order, fromStatus, toStatus)` com o client da transação | TRANSCRICAO | [09:41] Bruno |
| ADR-001-FORA-01 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Fora de Escopo (Adiado) | Arquivamento de linhas entregues ("30 dias ou assim") | TRANSCRICAO | [09:08] Diego |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Alternativa Descartada | Disparo HTTP síncrono no service de orders | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Alternativa Descartada | Redis Streams / Redis Cluster como fila: infraestrutura nova, overengineering | TRANSCRICAO | [09:07] Diego; [09:07] Larissa |
| ADR-001-ALT-03 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Alternativa Descartada | Gravar o evento fora da transação (depois do commit): perde a garantia | TRANSCRICAO | [09:41] Diego; [09:40] Bruno |
| ADR-001-QA-01 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Questão em Aberto | Criação do pedido gera evento? `create()` cria em `PENDING` sem passar por `changeStatus`; não definido | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-TO | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Trade-off | Latência e uma escrita a mais na transação em troca de consistência status-evento sem infraestrutura nova, aceitável para o requisito de abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |

## ADR-002 (`docs/adrs/ADR-002-worker-separado-com-polling.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-002-CTX-01 | docs/adrs/ADR-002-worker-separado-com-polling.md | Integração | `database.ts` exporta `createPrismaClient()` além do singleton `prisma` da API | CODIGO | src/config/database.ts |
| ADR-002-CTX-02 | docs/adrs/ADR-002-worker-separado-com-polling.md | Integração | Modelo de entry-point: `bootstrap()`, shutdown em `SIGINT`/`SIGTERM` e `prisma.$disconnect()` | CODIGO | src/server.ts |
| ADR-002-CTX-03 | docs/adrs/ADR-002-worker-separado-com-polling.md | Restrição | `package.json` ainda não tem o script `worker` | CODIGO | package.json |
| ADR-002-DEC-01 | docs/adrs/ADR-002-worker-separado-com-polling.md | Decisão | Worker em processo Node separado, novo entry-point no molde de `src/server.ts` e `npm run worker`, lógica no módulo de webhooks | TRANSCRICAO | [09:11] Diego; [09:11] Larissa |
| ADR-002-DEC-02 | docs/adrs/ADR-002-worker-separado-com-polling.md | Decisão | Mesmo banco e instância própria de PrismaClient | TRANSCRICAO | [09:30] Bruno; [09:11] Diego |
| ADR-002-DEC-03 | docs/adrs/ADR-002-worker-separado-com-polling.md | Decisão | Polling em loop a cada 2 s, pendentes mais antigos em batch pequeno | TRANSCRICAO | [09:09] Diego; [09:10] Larissa |
| ADR-002-DEC-04 | docs/adrs/ADR-002-worker-separado-com-polling.md | Decisão | Um único worker; ordem garantida só por `order_id` e só com um worker (limitação conhecida) | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| ADR-002-QA-01 | docs/adrs/ADR-002-worker-separado-com-polling.md | Questão em Aberto | Tamanho do batch não definido ("batch pequeno") | TRANSCRICAO | [09:08] Diego |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-separado-com-polling.md | Alternativa Descartada | Trigger de banco / NOTIFY-LISTEN: MySQL não notifica processo externo | TRANSCRICAO | [09:09] Diego; [09:09] Bruno |
| ADR-002-ALT-02 | docs/adrs/ADR-002-worker-separado-com-polling.md | Alternativa Descartada | Worker dentro do processo da API: restart da API derruba o worker | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | docs/adrs/ADR-002-worker-separado-com-polling.md | Alternativa Descartada | Compartilhar o PrismaClient da API: PrismaClient é por processo | TRANSCRICAO | [09:30] Bruno; [09:29] Diego |
| ADR-002-ALT-04 | docs/adrs/ADR-002-worker-separado-com-polling.md | Fora de Escopo (Adiado) | Múltiplos workers com partição por `order_id` ou lock pessimista: problema do futuro | TRANSCRICAO | [09:13] Diego; [09:12] Diego |
| ADR-002-PROP-01 | docs/adrs/ADR-002-worker-separado-com-polling.md | Proposta (pendente) | Proposta (do FDD, seção 5.2 passo 11): lote cheio dispara nova leitura sem esperar 2 s, para uma rajada não acumular espera | TRANSCRICAO | [09:38] Diego; [09:09] Diego |
| ADR-002-TO | docs/adrs/ADR-002-worker-separado-com-polling.md | Trade-off | Reatividade e escala horizontal trocadas por simplicidade; até 2 s de atraso e carga constante no banco | TRANSCRICAO | [09:10] Larissa; [09:13] Diego |

## ADR-003 (`docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-003-DEC-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Backoff exponencial com teto de tentativas, seguido de DLQ | TRANSCRICAO | [09:15] Diego |
| ADR-003-DEC-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | 1 envio inicial + até 5 retentativas em 1 min/5 min/30 min/2 h/12 h (14 h 36 min); a contagem é proposta do autor (ver NOTA-01) | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| ADR-003-DEC-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Timeout de 10 s por chamada; estouro conta como falha e agenda retry | TRANSCRICAO | [09:42] Diego |
| ADR-003-DEC-04 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Tabela separada `webhook_dead_letter` com payload, motivo da falha e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-05 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Replay manual por `POST /admin/webhooks/dead-letter/:id/replay`, role ADMIN, registro de quem executou | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| ADR-003-NOTA-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Proposta (pendente) | Proposta: interpretação do autor de "5 tentativas" como 5 retentativas após o envio inicial, pela soma dos cinco intervalos (~15 h); diverge de "total 5 tentativas" | TRANSCRICAO | [09:17] Diego; [09:15] Diego |
| ADR-003-QA-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Questão em Aberto | Quais respostas HTTP contam como falha e como o estado "falhou" se relaciona com a DLQ | TRANSCRICAO | [09:08] Diego; [09:42] Diego |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Alternativa Descartada | Retry indefinido: evento pendurado para sempre se o cliente sumiu | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Alternativa Descartada | 3 tentativas: mataria eventos numa indisponibilidade de 2 h | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-003-ALT-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Alternativa Descartada | DLQ como flag "failed" na própria outbox: tabela separada deixa a outbox mais limpa | TRANSCRICAO | [09:18] Diego; [09:17] Larissa |
| ADR-003-QA-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Questão em Aberto | Efeito do retry sobre a ordem por `order_id` não discutido | TRANSCRICAO | [09:12] Diego |
| ADR-003-CTX-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Integração | `requireRole` existente usado no replay | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-003-TO | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Trade-off | Janela finita (~15 h) seguida de intervenção manual, em vez de entrega a qualquer custo | TRANSCRICAO | [09:17] Marcos; [09:16] Diego |

## ADR-004 (`docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-004-DEC-01 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo do request, assinatura no header `X-Signature` | TRANSCRICAO | [09:22] Sofia; [09:20] Sofia |
| ADR-004-DEC-02 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Decisão | Secret própria por endpoint; configuração guarda url, secret, customer_id e estado ativo | TRANSCRICAO | [09:21] Sofia; [09:21] Bruno |
| ADR-004-DEC-03 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Decisão | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| ADR-004-DEC-04 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Decisão | Secret rotacionável pela API; a antiga vale em paralelo por 24 h | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-05 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Decisão | Header `X-Webhook-Id` para o cliente saber qual cadastro originou o envio | TRANSCRICAO | [09:44] Sofia; [09:45] Diego |
| ADR-004-RESTR-01 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Restrição | URL `https` é validação de schema, não parte da decisão arquitetural | TRANSCRICAO | [09:23] Sofia |
| ADR-004-QA-01 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Questão em Aberto | Não definidos: secret que assina nas 24 h, `X-Timestamp` na assinatura, codificação, guarda em repouso | TRANSCRICAO | [09:44] Diego; [09:21] Sofia |
| ADR-004-ALT-01 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Alternativa Descartada | Secret global da plataforma: um vazamento comprometeria todos | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-02 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Alternativa Descartada | Só TLS, sem assinatura (não discutida; registrada para completude): não prova a origem | TRANSCRICAO | [09:19] Sofia; [09:23] Sofia |
| ADR-004-RISCO-01 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Risco | `redactPaths` do logger não cobre um campo `secret` | CODIGO | src/shared/logger/index.ts |
| ADR-004-TO | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Isolamento entre endpoints e resposta a vazamento em troca de secrets recuperáveis e 24 h com duas secrets | TRANSCRICAO | [09:21] Sofia; [09:46] Sofia |

## ADR-005 (`docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-005-DEC-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | At-least-once: enviado até confirmação ou até a DLQ; pode chegar mais de uma vez | TRANSCRICAO | [09:26] Larissa; [09:24] Diego |
| ADR-005-DEC-02 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | UUID gerado na entrada na outbox, enviado em `X-Event-Id` e no campo `event_id` | TRANSCRICAO | [09:25] Diego; [09:43] Diego |
| ADR-005-DEC-03 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | Deduplicação é responsabilidade do cliente, pelo `event_id` | TRANSCRICAO | [09:25] Diego |
| ADR-005-DEC-04 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Dependência | Marcos documenta a semântica at-least-once em destaque no portal | TRANSCRICAO | [09:26] Marcos |
| ADR-005-QA-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Questão em Aberto | Replay da DLQ reaproveita o `X-Event-Id` original ou gera novo? Não definido | TRANSCRICAO | [09:18] Diego; [09:25] Diego |
| ADR-005-ALT-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Alternativa Descartada | Exactly-once: coordenação entre plataforma e cliente, muito mais complexo | TRANSCRICAO | [09:25] Diego |
| ADR-005-ALT-02 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Alternativa Descartada | At-most-once (não discutida; registrada para completude): incompatível com a política de retry | TRANSCRICAO | [09:15] Diego |
| ADR-005-PROP-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Proposta (pendente) | Proposta: `X-Event-Id` como chave de correlação entre outbox, histórico de entregas e logs | TRANSCRICAO | [09:25] Diego |
| ADR-005-TO | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Trade-off | Conveniência do exactly-once trocada por simplicidade na plataforma; custo de deduplicação no cliente | TRANSCRICAO | [09:25] Diego; [09:25] Sofia |

## ADR-006 (`docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-006-CTX-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Módulos por domínio em `src/modules/*` com controller, service, repository, routes e schemas | CODIGO | src/modules/orders/order.service.ts |
| ADR-006-CTX-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração | `AppError` como base dos erros de domínio | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-CTX-03 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração | `InvalidStatusTransitionError` e `InsufficientStockError` com códigos `INVALID_STATUS_TRANSITION` e `INSUFFICIENT_STOCK` | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-CTX-04 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração | Error middleware centralizado já trata `AppError`, Zod e Prisma | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-CTX-05 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração | Logger Pino usado no projeto inteiro | CODIGO | src/shared/logger/index.ts |
| ADR-006-CTX-06 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração | Schemas Zod por módulo aplicados por `validate` | CODIGO | src/middlewares/validate.middleware.ts |
| ADR-006-CTX-07 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração | Autorização por papel com `requireRole` | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-006-CTX-08 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração | `createPrismaClient()` para criar o PrismaClient | CODIGO | src/config/database.ts |
| ADR-006-CTX-09 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Entidades de domínio com `id` UUID | CODIGO | prisma/schema.prisma |
| ADR-006-CTX-10 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração | `changeStatus` roda em `this.prisma.$transaction(async (tx) => ...)`; a outbox usa esse `tx` | CODIGO | src/modules/orders/order.service.ts |
| ADR-006-DEC-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Novo módulo `webhooks` em `src/modules/` com as cinco camadas de `src/modules/orders/`; processador do worker no módulo, com entry-point próprio | TRANSCRICAO | [09:27] Bruno; [09:28] Bruno |
| ADR-006-DEC-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Erros como subclasses de `AppError` com prefixo `WEBHOOK_` | TRANSCRICAO | [09:28] Bruno; [09:29] Larissa |
| ADR-006-DEC-03 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Error middleware sem alteração, Pino como logger, Zod para validação | TRANSCRICAO | [09:29] Bruno; [09:30] Larissa |
| ADR-006-DEC-04 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Replay com `requireRole` ADMIN e log; demais endpoints qualquer autenticado; `customer_id` não vem do JWT | TRANSCRICAO | [09:36] Larissa; [09:32] Larissa |
| ADR-006-DEC-05 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Integração por `publishWebhookEvent(tx, ...)` em vez de injetar repository no `OrderService` | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-006-DEC-06 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Worker com PrismaClient próprio e mesma `DATABASE_URL` | TRANSCRICAO | [09:30] Bruno |
| ADR-006-DEC-07 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | IDs UUID nas tabelas novas | TRANSCRICAO | [09:51] Larissa; [09:51] Diego |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa Descartada | Injetar repository de webhooks inteiro no `OrderService` | TRANSCRICAO | [09:41] Diego; [09:41] Bruno |
| ADR-006-ALT-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa Descartada | ID auto-incremental na outbox | TRANSCRICAO | [09:51] Larissa; [09:51] Diego |
| ADR-006-ALT-03 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa Descartada | Infraestrutura própria do módulo (não discutida; afastada por "nada novo" e pelo reuso) | TRANSCRICAO | [09:29] Bruno; [09:30] Larissa |
| ADR-006-RISCO-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Risco | `User` sem vínculo com `Customer`: "usuários que representam o cliente" sem suporte no schema | CODIGO | prisma/schema.prisma |
| ADR-006-TO | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Trade-off | Liberdade de desenho trocada por consistência com a codebase, adequada ao prazo de três sprints | TRANSCRICAO | [09:30] Larissa; [09:47] Larissa |

## ADR-007 (`docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-007-DEC-01 | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Decisão | Filtro na inserção: se nenhum webhook do customer quer o status, o evento nem é inserido | TRANSCRICAO | [09:34] Bruno; [09:33] Marcos |
| ADR-007-DEC-02 | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Decisão | Payload renderizado e gravado na inserção (snapshot do momento da transição) | TRANSCRICAO | [09:52] Larissa; [09:52] Bruno |
| ADR-007-DEC-03 | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Decisão | Payload enxuto com dados do evento e campos básicos, sem itens | TRANSCRICAO | [09:43] Diego; [09:44] Bruno |
| ADR-007-RESTR-01 | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Requisito Não Funcional | Limite de 64 KB com erro, sem truncar, é requisito não funcional fora desta decisão | TRANSCRICAO | [09:24] Larissa; [09:23] Sofia |
| ADR-007-QA-01 | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Questão em Aberto | Uma linha por evento ou por endpoint; eventos já gravados de webhook editado ou removido | TRANSCRICAO | [09:34] Bruno; [09:33] Marcos |
| ADR-007-QA-02 | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Questão em Aberto | `PENDING` não é destino de transição; se a criação do pedido gera evento fica em aberto | CODIGO | src/modules/orders/order.status.ts |
| ADR-007-ALT-01 | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Alternativa Descartada | Guardar só `order_id` e renderizar no envio: evento deixaria de refletir a transição | TRANSCRICAO | [09:52] Larissa; [09:51] Bruno |
| ADR-007-ALT-02 | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Alternativa Descartada | Filtrar na hora do envio: gravaria linhas que ninguém consome | TRANSCRICAO | [09:34] Bruno; [09:34] Diego |
| ADR-007-ALT-03 | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Alternativa Descartada | Incluir os itens do pedido no payload | TRANSCRICAO | [09:43] Diego; [09:44] Bruno |
| ADR-007-CTX-01 | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Integração | Detalhes do pedido continuam disponíveis em `GET /orders/:id` | CODIGO | src/modules/orders/order.routes.ts |
| ADR-007-TO | docs/adrs/ADR-007-payload-snapshot-com-filtro-na-insercao.md | Trade-off | Transação um pouco mais pesada e dados duplicados em troca de eventos estáveis e outbox menor | TRANSCRICAO | [09:52] Larissa; [09:34] Bruno |

## FDD (`docs/FDD.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-OT-01 | docs/FDD.md | Objetivo/Métrica | Latência entre o commit da mudança de status e o primeiro envio abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OT-02 | docs/FDD.md | Objetivo/Métrica | Polling a cada 2 s; latência mínima de até 2 s no pior caso, aceita | TRANSCRICAO | [09:09] Diego; [09:10] Larissa |
| FDD-OT-03 | docs/FDD.md | Objetivo/Métrica | Zero mudanças de status commitadas sem linha de outbox; falha na outbox faz rollback | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| FDD-OT-04 | docs/FDD.md | Objetivo/Métrica | Timeout de 10 s por chamada HTTP; estouro conta como falha e agenda retry | TRANSCRICAO | [09:42] Diego |
| FDD-OT-05 | docs/FDD.md | Objetivo/Métrica | 1 envio + até 5 retentativas em 1 min/5 min/30 min/2 h/12 h (14 h 36 min); a contagem é proposta do autor (ADR-003) | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| FDD-OT-06 | docs/FDD.md | Objetivo/Métrica | Corpo serializado de no máximo 64 KB; acima disso não envia (erro, sem truncar) | TRANSCRICAO | [09:24] Diego; [09:24] Larissa |
| FDD-OT-07 | docs/FDD.md | Objetivo/Métrica | Secret anterior válida por 24 h após a rotação | TRANSCRICAO | [09:21] Sofia |
| FDD-OT-08 | docs/FDD.md | Objetivo/Métrica | Eventos do mesmo `order_id` processados em ordem de `createdAt`, com um único worker | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| FDD-OT-09 | docs/FDD.md | Objetivo/Métrica | Nenhuma infraestrutura nova e nenhuma dependência npm nova | TRANSCRICAO | [09:07] Diego; [09:29] Bruno |
| FDD-OT-10 | docs/FDD.md | Objetivo/Métrica | Consulta devolve as últimas 100 entregas de um webhook | TRANSCRICAO | [09:34] Marcos |
| FDD-DESC-01 | docs/FDD.md | Alternativa Descartada | Envio HTTP síncrono dentro de `changeStatus` | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| FDD-DESC-02 | docs/FDD.md | Alternativa Descartada | Redis Streams / Redis Cluster | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| FDD-DESC-03 | docs/FDD.md | Alternativa Descartada | Trigger de banco / NOTIFY-LISTEN | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| FDD-DESC-04 | docs/FDD.md | Alternativa Descartada | Worker no processo da API ou com o PrismaClient da API | TRANSCRICAO | [09:11] Diego; [09:30] Bruno |
| FDD-DESC-05 | docs/FDD.md | Alternativa Descartada | Retry indefinido; só 3 tentativas | TRANSCRICAO | [09:15] Diego; [09:16] Diego |
| FDD-DESC-06 | docs/FDD.md | Alternativa Descartada | DLQ como flag "failed" na outbox no lugar da tabela separada; o estado `FAILED` da outbox permanece | TRANSCRICAO | [09:18] Diego; [09:17] Larissa |
| FDD-DESC-07 | docs/FDD.md | Alternativa Descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| FDD-DESC-08 | docs/FDD.md | Alternativa Descartada | URL `http://` e truncar payload acima do limite | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| FDD-DESC-09 | docs/FDD.md | Alternativa Descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| FDD-DESC-10 | docs/FDD.md | Alternativa Descartada | `customer_id` vindo do JWT, que é do usuário operador | TRANSCRICAO | [09:32] Larissa; [09:32] Bruno |
| FDD-DESC-11 | docs/FDD.md | Alternativa Descartada | Injetar repository inteiro no `OrderService`; ID auto-incremental | TRANSCRICAO | [09:41] Diego; [09:51] Larissa |
| FDD-DESC-12 | docs/FDD.md | Alternativa Descartada | Filtro de eventos no envio; `items` no payload; renderizar o payload no envio | TRANSCRICAO | [09:34] Bruno; [09:52] Larissa |
| FDD-DESC-13 | docs/FDD.md | Fora de Escopo (Descartado) | Dashboard / painel visual (projeto separado do frontend) | TRANSCRICAO | [09:40] Larissa |
| FDD-DESC-14 | docs/FDD.md | Fora de Escopo (Descartado) | Webhooks de entrada: a feature é só de saída | TRANSCRICAO | [09:02] Marcos; [09:03] Sofia |
| FDD-ADIADO-01 | docs/FDD.md | Fora de Escopo (Adiado) | E-mail ao cliente quando o webhook falha repetidamente | TRANSCRICAO | [09:37] Larissa; [09:48] Larissa |
| FDD-ADIADO-02 | docs/FDD.md | Fora de Escopo (Adiado) | Rate limiting de envio por cliente: observar e decidir depois | TRANSCRICAO | [09:39] Diego; [09:39] Larissa |
| FDD-ADIADO-03 | docs/FDD.md | Fora de Escopo (Adiado) | Múltiplos workers | TRANSCRICAO | [09:13] Diego |
| FDD-ADIADO-04 | docs/FDD.md | Fora de Escopo (Adiado) | Arquivamento de linhas entregues | TRANSCRICAO | [09:08] Diego |
| FDD-ADIADO-05 | docs/FDD.md | Fora de Escopo (Adiado) | Endurecer permissões do CRUD | TRANSCRICAO | [09:37] Sofia |
| FDD-PARALELO-01 | docs/FDD.md | Dependência | Documentação no portal (Marcos): at-least-once, deduplicação e integração via API; incluir a verificação do HMAC é proposta | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| FDD-PARALELO-02 | docs/FDD.md | Dependência | Revisão de segurança de pelo menos 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-NAODISC-01 | docs/FDD.md | Questão em Aberto | Evento na criação do pedido (`PENDING`): `create()` não passa por `changeStatus`; não implementar sem decisão | CODIGO | src/modules/orders/order.service.ts |
| FDD-NAODISC-02 | docs/FDD.md | Questão em Aberto | Listagem da DLQ, endpoint de teste/ping e outros `event_type` não discutidos (a reunião definiu só o replay e `order.status_changed`) | TRANSCRICAO | [09:18] Diego; [09:43] Diego |
| FDD-DADOS-CONV | docs/FDD.md | Restrição | Convenções do schema: PascalCase, campos camelCase, `@@map` snake_case, UUID `Char(36)`, `createdAt`/`updatedAt`, enums maiúsculos | CODIGO | prisma/schema.prisma |
| FDD-DADOS-01 | docs/FDD.md | Decisão | Nome da outbox: `webhook_outbox` | TRANSCRICAO | [09:06] Diego |
| FDD-DADOS-02 | docs/FDD.md | Decisão | Nome da DLQ: `webhook_dead_letter` | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-03 | docs/FDD.md | Decisão | Estados da outbox: PENDING, PROCESSING, FAILED, DELIVERED | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-04 | docs/FDD.md | Decisão | Índices da outbox em `status` e `createdAt` | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-05 | docs/FDD.md | Decisão | IDs UUID | TRANSCRICAO | [09:51] Larissa |
| FDD-DADOS-06 | docs/FDD.md | Proposta (pendente) | Proposta: nome `webhooks` para a tabela de configuração; campos url, secret, customer, ativo e lista de status vêm da reunião | TRANSCRICAO | [09:21] Bruno; [09:33] Marcos |
| FDD-DADOS-07 | docs/FDD.md | Proposta (pendente) | Proposta: tabela `webhook_deliveries` com uma linha por tentativa HTTP; campos vêm da reunião | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-08 | docs/FDD.md | Proposta (pendente) | Proposta: outbox com uma linha por mudança de status e webhook interessado | TRANSCRICAO | [09:44] Sofia |
| FDD-DADOS-09 | docs/FDD.md | Proposta (pendente) | `X-Event-Id` é o id da linha da outbox, repetido em `event_id`; proposta: estável também no replay | TRANSCRICAO | [09:25] Diego |
| FDD-DADOS-10 | docs/FDD.md | Proposta (pendente) | Proposta: FAILED = retentativas esgotadas ou acima de 64 KB; falha com retentativas restantes volta a PENDING | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-11 | docs/FDD.md | Proposta (pendente) | Proposta: lista de status em coluna `Json` (MySQL sem listas escalares no Prisma) | CODIGO | prisma/schema.prisma |
| FDD-DADOS-12 | docs/FDD.md | Proposta (pendente) | Proposta: outbox sem FK para `orders`, porque `delete()` remove pedidos PENDING ou CANCELLED | CODIGO | src/modules/orders/order.service.ts |
| FDD-DADOS-13 | docs/FDD.md | Proposta (pendente) | Proposta: cascade em outbox e entregas ao remover webhook; DLQ preservada sem FK, como evidência | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-14 | docs/FDD.md | Proposta (pendente) | Proposta: "últimos 100" é limite de exibição, não política de retenção | TRANSCRICAO | [09:34] Marcos; [09:08] Diego |
| FDD-MODELO-01 | docs/FDD.md | Contrato | Enum `WebhookOutboxStatus` (PENDING, PROCESSING, FAILED, DELIVERED) | TRANSCRICAO | [09:08] Diego |
| FDD-MODELO-02 | docs/FDD.md | Contrato | Model `Webhook`: customerId, url, secret, previousSecret, previousSecretExpiresAt, events, active | TRANSCRICAO | [09:21] Bruno; [09:21] Sofia |
| FDD-MODELO-03 | docs/FDD.md | Contrato | Model `WebhookOutbox`: payload snapshot, status, attempts, nextAttemptAt, lastError | TRANSCRICAO | [09:06] Diego; [09:08] Diego |
| FDD-MODELO-04 | docs/FDD.md | Contrato | Model `WebhookDelivery`: attempt, success, statusCode, durationMs, errorCode, responseBody | TRANSCRICAO | [09:34] Marcos |
| FDD-MODELO-05 | docs/FDD.md | Contrato | Model `WebhookDeadLetter`: payload, reason, failedAt, url, webhookId, outboxId | TRANSCRICAO | [09:18] Diego |
| FDD-MODELO-06 | docs/FDD.md | Integração | `Customer` ganha só a relação inversa `webhooks`; nenhuma coluna muda em `customers` | CODIGO | prisma/schema.prisma |
| FDD-MODELO-07 | docs/FDD.md | Proposta (pendente) | Proposta: `secret` com 64 caracteres (32 bytes aleatórios em hexadecimal) gerada pela plataforma | TRANSCRICAO | [09:31] Marcos |
| FDD-MODELO-08 | docs/FDD.md | Proposta (pendente) | Proposta: `url` com até 2048 caracteres, seguindo o padrão de colunas `VarChar` com tamanho do schema | CODIGO | prisma/schema.prisma |
| FDD-MODELO-09 | docs/FDD.md | Integração | Migration gerada pelo script existente `db:migrate` (`prisma migrate dev`) | CODIGO | package.json |
| FDD-MODELO-10 | docs/FDD.md | Proposta (pendente) | Proposta: índice composto (`status`, `nextAttemptAt`) para a consulta dos pendentes pelo worker | TRANSCRICAO | [09:08] Diego |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Ciclo de vida da linha: PENDING, PROCESSING, DELIVERED; volta a PENDING em retry; FAILED e DLQ; replay volta a PENDING | TRANSCRICAO | [09:08] Diego; [09:18] Diego |
| FDD-CONST-LOCAL | docs/FDD.md | Proposta (pendente) | Proposta: constantes em um arquivo de constantes do novo módulo `webhooks`, sem variáveis de ambiente novas (`env.ts` não muda) | CODIGO | src/config/env.ts |
| FDD-CONST-01 | docs/FDD.md | Decisão | `POLL_INTERVAL_MS` = 2000 | TRANSCRICAO | [09:09] Diego |
| FDD-CONST-02 | docs/FDD.md | Decisão | `HTTP_TIMEOUT_MS` = 10000 | TRANSCRICAO | [09:42] Diego |
| FDD-CONST-03 | docs/FDD.md | Decisão | `RETRY_DELAYS_MS` = 1 min, 5 min, 30 min, 2 h, 12 h | TRANSCRICAO | [09:17] Diego |
| FDD-CONST-04 | docs/FDD.md | Decisão | `MAX_SENDS` = 1 + 5 = 6, pela contagem registrada no ADR-003 | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| FDD-CONST-05 | docs/FDD.md | Decisão | `MAX_PAYLOAD_BYTES` = 64 KB; proposta: KB = 1024 bytes | TRANSCRICAO | [09:24] Diego; [09:24] Larissa |
| FDD-CONST-06 | docs/FDD.md | Decisão | `SECRET_GRACE_PERIOD_MS` = 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CONST-07 | docs/FDD.md | Decisão | `DELIVERIES_HISTORY_LIMIT` = 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-CONST-08 | docs/FDD.md | Proposta (pendente) | Proposta: `WORKER_BATCH_SIZE` = 10, valor para o "batch pequeno" | TRANSCRICAO | [09:08] Diego |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Criação do evento: `publishWebhookEvent` com o mesmo `tx`, filtra webhooks ativos por status, `createMany`; erro faz rollback | TRANSCRICAO | [09:41] Bruno; [09:40] Bruno |
| FDD-PROP-01 | docs/FDD.md | Proposta (pendente) | Proposta: `timestamp` do payload = instante da mudança de status (reunião disse só "ISO 8601") | TRANSCRICAO | [09:43] Diego |
| FDD-PROP-02 | docs/FDD.md | Proposta (pendente) | Proposta: nada é logado dentro da transação, para não registrar eventos que sofrem rollback | TRANSCRICAO | [09:40] Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Worker: seleciona PENDING vencidos por `createdAt` em lote, reivindica, assina, envia com timeout de 10 s e persiste a entrega | TRANSCRICAO | [09:09] Diego; [09:12] Diego |
| FDD-PROP-03 | docs/FDD.md | Proposta (pendente) | Proposta: linhas do lote processadas em sequência, para não quebrar a ordem | TRANSCRICAO | [09:12] Diego |
| FDD-PROP-04 | docs/FDD.md | Proposta (pendente) | Proposta: corpo acima de 64 KB vai direto à DLQ, sem retry e sem linha de entrega | TRANSCRICAO | [09:24] Larissa; [09:23] Sofia |
| FDD-PROP-05 | docs/FDD.md | Proposta (pendente) | Proposta: `fetch` com `redirect: 'manual'`, só a URL https cadastrada é chamada e 3xx conta como falha | TRANSCRICAO | [09:23] Sofia |
| FDD-PROP-06 | docs/FDD.md | Proposta (pendente) | Proposta: lote cheio dispara nova leitura sem esperar 2 s; espera entre ciclos sem `setInterval` | TRANSCRICAO | [09:38] Diego; [09:09] Diego |
| FDD-PROP-07 | docs/FDD.md | Proposta (pendente) | Proposta: URL e secrets lidos no envio; linhas já gravadas de webhook desativado seguem, pois o filtro vale só na inserção | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | Retry: envio n abaixo de 6 reagenda com o intervalo da tabela; 6ª falha segue para a DLQ | TRANSCRICAO | [09:17] Larissa; [09:17] Diego |
| FDD-PROP-08 | docs/FDD.md | Proposta (pendente) | Proposta: intervalos medidos a partir do momento da falha | TRANSCRICAO | [09:17] Diego |
| FDD-PROP-09 | docs/FDD.md | Proposta (pendente) | Proposta: sem jitter nem distinção entre falhas retentáveis e definitivas (só o timeout foi decidido) | TRANSCRICAO | [09:42] Diego |
| FDD-PROP-10 | docs/FDD.md | Proposta (pendente) | Proposta: retry não bloqueia eventos posteriores do mesmo pedido; ordem vale para envios iniciais | TRANSCRICAO | [09:12] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | DLQ com payload, motivo e timestamp; replay ADMIN recoloca a linha como PENDING e loga quem executou | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-PROP-11 | docs/FDD.md | Proposta (pendente) | Proposta: replay reaproveita a linha original da outbox e mantém o `X-Event-Id` | TRANSCRICAO | [09:18] Diego |
| FDD-PROP-12 | docs/FDD.md | Proposta (pendente) | Proposta: replay zera `attempts`, dando novo ciclo de 1 + 5 envios | TRANSCRICAO | [09:18] Diego |
| FDD-PROP-13 | docs/FDD.md | Proposta (pendente) | Proposta: item da DLQ não é apagado no replay; replay repetido não altera nada | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-06 | docs/FDD.md | Fluxo | Rotação: nova secret gerada pela plataforma, anterior válida por 24 h, log sem a secret | TRANSCRICAO | [09:21] Sofia; [09:31] Marcos |
| FDD-PROP-14 | docs/FDD.md | Proposta (pendente) | Proposta: durante as 24 h, `X-Signature` leva as duas assinaturas (nova e anterior) | TRANSCRICAO | [09:21] Sofia; [09:46] Sofia |
| FDD-PROP-15 | docs/FDD.md | Proposta (pendente) | Proposta: nova rotação dentro do grace period invalida a secret mais antiga (rotação de emergência) | TRANSCRICAO | [09:22] Diego |
| FDD-FLUXO-07 | docs/FDD.md | Fluxo | Start, recuperação e shutdown do worker no modelo de `src/server.ts` | TRANSCRICAO | [09:11] Larissa |
| FDD-PROP-16 | docs/FDD.md | Proposta (pendente) | Proposta: no start, linhas PROCESSING voltam a PENDING sem incrementar `attempts` (reenvio admitido pelo at-least-once) | TRANSCRICAO | [09:24] Diego |
| FDD-PROP-17 | docs/FDD.md | Proposta (pendente) | Proposta: shutdown espera o envio em curso, ao contrário de `server.ts` | CODIGO | src/server.ts |
| FDD-PROP-18 | docs/FDD.md | Proposta (pendente) | Proposta: `logger.child` do Pino existente para o worker | CODIGO | src/shared/logger/index.ts |
| FDD-GERAL-01 | docs/FDD.md | Contrato | Todas as rotas novas sob `/api/v1` | CODIGO | src/app.ts |
| FDD-GERAL-02 | docs/FDD.md | Contrato | Erros no formato `{ error: { code, message, details } }` do error middleware | CODIGO | src/middlewares/error.middleware.ts |
| FDD-GERAL-03 | docs/FDD.md | Contrato | Status de sucesso como os controllers existentes: 201 na criação, 204 na exclusão, 200 nos demais | CODIGO | src/modules/orders/order.controller.ts |
| FDD-PROP-19 | docs/FDD.md | Proposta (pendente) | Proposta: `customerId` no path com aninhamento raso (`/customers/:customerId/webhooks` e `/webhooks/:id`) | TRANSCRICAO | [09:32] Larissa; [09:34] Marcos |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | Cadastrar webhook: `POST /api/v1/customers/:customerId/webhooks`, autenticado (path proposto) | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | Listar webhooks: `GET /api/v1/customers/:customerId/webhooks`, autenticado (path proposto) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | Editar webhook: `PATCH /api/v1/webhooks/:id`, autenticado (path proposto) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | Remover webhook: `DELETE /api/v1/webhooks/:id`, autenticado (path proposto) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | Rotacionar secret: `POST /api/v1/webhooks/:id/rotate-secret`, autenticado (path proposto) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | Histórico de entregas: `GET /api/v1/webhooks/:id/deliveries`, autenticado | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | Replay da DLQ: `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, autenticado + ADMIN | TRANSCRICAO | [09:35] Diego; [09:36] Sofia |
| FDD-VALID-01 | docs/FDD.md | Contrato | `url` válida com protocolo `https:` validada por schema Zod (`httpsUrlSchema`); o limite de 2048 caracteres é proposta (FDD-MODELO-08) | TRANSCRICAO | [09:23] Sofia |
| FDD-VALID-02 | docs/FDD.md | Proposta (pendente) | Proposta: `events` não vazio, sem repetição, entre PAID, PROCESSING, SHIPPED, DELIVERED, CANCELLED (destinos de transição); sem PENDING | CODIGO | src/modules/orders/order.status.ts |
| FDD-VALID-03 | docs/FDD.md | Contrato | Params `:customerId` e `:id` com `z.string().uuid()`, como `orderIdParamSchema` | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Paginação da listagem igual a `listCustomersQuerySchema`, resposta com `paginated()` | CODIGO | src/modules/customers/customer.schemas.ts |
| FDD-PROP-20 | docs/FDD.md | Proposta (pendente) | Proposta: `active` (estado ativo da configuração) editável por PATCH; secret não editável por PATCH | TRANSCRICAO | [09:21] Bruno |
| FDD-PROP-21 | docs/FDD.md | Proposta (pendente) | Proposta: histórico sem paginação, limite fixo de 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-PROP-22 | docs/FDD.md | Proposta (pendente) | Proposta: replay responde 200 (não 202), como os controllers existentes | CODIGO | src/modules/orders/order.controller.ts |
| FDD-HEADER-01 | docs/FDD.md | Contrato | Header `Content-Type: application/json` | TRANSCRICAO | [09:44] Diego |
| FDD-HEADER-02 | docs/FDD.md | Contrato | Header `X-Event-Id`: UUID do evento, igual em todos os retries; reuso no replay é proposta | TRANSCRICAO | [09:25] Diego; [09:44] Diego |
| FDD-HEADER-03 | docs/FDD.md | Contrato | Header `X-Webhook-Id`: id do webhook que originou o envio | TRANSCRICAO | [09:44] Sofia; [09:45] Diego |
| FDD-HEADER-04 | docs/FDD.md | Contrato | Header `X-Timestamp`: instante do envio; formato ISO 8601 UTC é proposta | TRANSCRICAO | [09:44] Diego |
| FDD-HEADER-05 | docs/FDD.md | Contrato | Header `X-Signature`: HMAC-SHA256 do corpo; hexadecimal e formato duplo são proposta | TRANSCRICAO | [09:20] Sofia |
| FDD-PAYLOAD-01 | docs/FDD.md | Contrato | Campo `event_id` (UUID, igual a `X-Event-Id`) | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-02 | docs/FDD.md | Contrato | Campo `event_type` = `order.status_changed`, único tipo nesta fase | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-03 | docs/FDD.md | Contrato | Campo `timestamp` ISO 8601 (semântica de momento da mudança é proposta) | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-04 | docs/FDD.md | Contrato | Campo `order_id` | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-05 | docs/FDD.md | Contrato | Campo `order_number` (formato `ORD-000123`) | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-06 | docs/FDD.md | Contrato | Campo `from_status` | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-07 | docs/FDD.md | Contrato | Campo `to_status` | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-08 | docs/FDD.md | Contrato | Campo `customer_id` | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-09 | docs/FDD.md | Contrato | Campo `total_cents` | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-10 | docs/FDD.md | Contrato | Sem `items`; detalhes via `GET /api/v1/orders/:id` | TRANSCRICAO | [09:43] Diego; [09:44] Bruno |
| FDD-ASSIN-01 | docs/FDD.md | Contrato | Cliente valida HMAC-SHA256 do corpo cru em tempo constante, aceita qualquer assinatura da lista e deduplica por `X-Event-Id` | TRANSCRICAO | [09:22] Sofia; [09:25] Diego |
| FDD-PROP-23 | docs/FDD.md | Proposta (pendente) | Proposta: `X-Timestamp` fora do cálculo do HMAC, que é só sobre o corpo | TRANSCRICAO | [09:22] Sofia |
| FDD-RESP-01 | docs/FDD.md | Proposta (pendente) | Proposta: qualquer 2xx em até 10 s é sucesso (outbox DELIVERED) | TRANSCRICAO | [09:42] Diego |
| FDD-RESP-02 | docs/FDD.md | Decisão | Sem resposta em 10 s é falha e entra em retry | TRANSCRICAO | [09:42] Diego |
| FDD-RESP-03 | docs/FDD.md | Proposta (pendente) | Proposta: 3xx, 4xx e 5xx são falha retentável | TRANSCRICAO | [09:42] Diego |
| FDD-RESP-04 | docs/FDD.md | Proposta (pendente) | Proposta: erro de DNS, conexão ou TLS é falha retentável | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-01 | docs/FDD.md | Erro | `WEBHOOK_NOT_FOUND` (404): webhook inexistente em PATCH, DELETE, rotate-secret, deliveries e replay de webhook removido | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Erro | `WEBHOOK_INVALID_URL` (400): URL inválida ou não https | TRANSCRICAO | [09:28] Bruno; [09:23] Sofia |
| FDD-ERRO-03 | docs/FDD.md | Erro | `WEBHOOK_SECRET_REQUIRED`: citado na reunião, não emitido porque a plataforma gera a secret; reservado (destino proposto) | TRANSCRICAO | [09:28] Bruno; [09:31] Marcos |
| FDD-ERRO-04 | docs/FDD.md | Proposta (pendente) | Proposta: `WEBHOOK_DEAD_LETTER_NOT_FOUND` (404) para item de DLQ inexistente, no padrão de prefixo `WEBHOOK_` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-15 | docs/FDD.md | Integração | `NotFoundError` fixa o código `NOT_FOUND`, por isso `WebhookNotFoundError` estende `AppError`; `BadRequestError` aceita código | CODIGO | src/shared/errors/http-errors.ts |
| FDD-PROP-24 | docs/FDD.md | Proposta (pendente) | Proposta: service lança `WebhookInvalidUrlError`, porque `validate()` converte todo `ZodError` em `VALIDATION_ERROR` | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-ERRO-16 | docs/FDD.md | Integração | Checar existência antes de `update`/`delete`: `P2025` do Prisma vira o genérico `NOT_FOUND` no error middleware | CODIGO | src/middlewares/error.middleware.ts |
| FDD-ERRO-05 | docs/FDD.md | Erro | `VALIDATION_ERROR` (400) reutilizado para body, query ou params fora do schema | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-ERRO-06 | docs/FDD.md | Erro | `UNAUTHORIZED` (401) reutilizado para token ausente, inválido ou expirado | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-ERRO-07 | docs/FDD.md | Erro | `FORBIDDEN` (403) reutilizado no replay por usuário não ADMIN | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-ERRO-08 | docs/FDD.md | Erro | `NOT_FOUND` (404) reutilizado para customer inexistente (`NotFoundError('Customer')`) | CODIGO | src/shared/errors/http-errors.ts |
| FDD-ERRO-09 | docs/FDD.md | Erro | `INTERNAL_SERVER_ERROR` (500) reutilizado para erro não tratado | CODIGO | src/middlewares/error.middleware.ts |
| FDD-ERRO-10 | docs/FDD.md | Erro | `WEBHOOK_DELIVERY_TIMEOUT`: sem resposta em 10 s, falha e retry (nome do código proposto) | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-11 | docs/FDD.md | Proposta (pendente) | Proposta: `WEBHOOK_DELIVERY_HTTP_ERROR` para resposta fora de 2xx, falha e retry | TRANSCRICAO | [09:42] Diego; [09:28] Bruno |
| FDD-ERRO-12 | docs/FDD.md | Proposta (pendente) | Proposta: `WEBHOOK_DELIVERY_NETWORK_ERROR` para DNS, conexão recusada ou TLS, falha e retry | TRANSCRICAO | [09:42] Diego; [09:28] Bruno |
| FDD-ERRO-13 | docs/FDD.md | Erro | `WEBHOOK_PAYLOAD_TOO_LARGE`: corpo acima de 64 KB não é enviado (nome e destino DLQ propostos) | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| FDD-ERRO-14 | docs/FDD.md | Erro | `WEBHOOK_RETRIES_EXHAUSTED`: 6ª falha, outbox FAILED e item na DLQ (nome do código proposto) | TRANSCRICAO | [09:15] Diego; [09:18] Diego |
| FDD-PROP-25 | docs/FDD.md | Proposta (pendente) | Proposta: onde cada código é gravado (entregas, `lastError`, `reason` da DLQ, log); cliente vê os de entrega no histórico | TRANSCRICAO | [09:18] Diego; [09:42] Diego |
| FDD-RESIL-01 | docs/FDD.md | Decisão | Endpoint lento: timeout de 10 s por chamada; estouro é falha e retry | TRANSCRICAO | [09:42] Diego |
| FDD-RESIL-02 | docs/FDD.md | Decisão | Endpoint fora do ar: 1 envio + 5 retentativas, depois DLQ | TRANSCRICAO | [09:15] Diego; [09:17] Larissa |
| FDD-RESIL-03 | docs/FDD.md | Decisão | Falha permanente: DLQ em `webhook_dead_letter` com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-RESIL-04 | docs/FDD.md | Decisão | Fallback é o replay manual por ADMIN; aviso por e-mail fica para a próxima fase | TRANSCRICAO | [09:18] Diego; [09:48] Larissa |
| FDD-RESIL-05 | docs/FDD.md | Decisão | Duplicidade: at-least-once, `X-Event-Id` estável e deduplicação no cliente (reuso no replay proposto) | TRANSCRICAO | [09:24] Diego; [09:25] Diego |
| FDD-RESIL-06 | docs/FDD.md | Decisão | Falha ao gravar na outbox: rollback da mudança de status inteira | TRANSCRICAO | [09:40] Bruno |
| FDD-RESIL-07 | docs/FDD.md | Decisão | Worker caído ou em deploy: eventos acumulam como PENDING sem perda; API não é afetada | TRANSCRICAO | [09:11] Diego |
| FDD-RESIL-08 | docs/FDD.md | Proposta (pendente) | Proposta: worker morto no meio de um envio, linha PROCESSING volta a PENDING no start; pode haver reenvio | TRANSCRICAO | [09:24] Diego |
| FDD-RESIL-09 | docs/FDD.md | Decisão | API reiniciando não afeta o worker (processo separado) | TRANSCRICAO | [09:11] Diego |
| FDD-RESIL-10 | docs/FDD.md | Proposta (pendente) | MySQL indisponível: sem status sem evento (consequência da outbox); proposta: worker loga e tenta no próximo ciclo | TRANSCRICAO | [09:06] Diego |
| FDD-RESIL-11 | docs/FDD.md | Proposta (pendente) | Proposta: falha ao persistir o resultado mantém a linha PROCESSING até o próximo start, quando é reenviada | TRANSCRICAO | [09:24] Diego |
| FDD-RESIL-12 | docs/FDD.md | Decisão | Backlog grande: lotes pequenos e índices em `status` e `createdAt`; arquivamento fora do escopo | TRANSCRICAO | [09:08] Diego |
| FDD-RESIL-13 | docs/FDD.md | Decisão | Ordem por `order_id` com um único worker; restrição aos envios iniciais é proposta | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| FDD-RESIL-14 | docs/FDD.md | Fora de Escopo (Adiado) | Volume alto para um cliente: sem rate limiting nesta fase, observar | TRANSCRICAO | [09:39] Larissa |
| FDD-OBS-01 | docs/FDD.md | Proposta (pendente) | Proposta: métrica de backlog da outbox por `status` | TRANSCRICAO | [09:07] Bruno |
| FDD-OBS-02 | docs/FDD.md | Proposta (pendente) | Proposta: métrica de idade do evento pendente mais antigo (meta de 10 s) | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-03 | docs/FDD.md | Proposta (pendente) | Proposta: métrica de latência até o 1º envio (OT-01) | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-04 | docs/FDD.md | Proposta (pendente) | Proposta: taxa de sucesso por janela e por webhook | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-05 | docs/FDD.md | Proposta (pendente) | Proposta: distribuição do tempo de resposta do cliente (p50/p95) | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-06 | docs/FDD.md | Proposta (pendente) | Proposta: contagem de timeouts (OT-04) | TRANSCRICAO | [09:42] Diego |
| FDD-OBS-07 | docs/FDD.md | Proposta (pendente) | Proposta: tamanho da DLQ por janela e pendentes de replay | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-08 | docs/FDD.md | Proposta (pendente) | Proposta: envios por customer por minuto, insumo para decidir rate limiting | TRANSCRICAO | [09:39] Larissa |
| FDD-OBS-09 | docs/FDD.md | Proposta (pendente) | Proposta: log de lote processado com tamanho, entregues, falhas e duração | TRANSCRICAO | [09:08] Diego |
| FDD-OBS-10 | docs/FDD.md | Restrição | Não há biblioteca de métricas no projeto; métricas derivadas de SQL e logs | CODIGO | package.json |
| FDD-LOG-01 | docs/FDD.md | Proposta (pendente) | Proposta: log `worker_started` com intervalo e tamanho de lote, no padrão `server_started` | CODIGO | src/server.ts |
| FDD-LOG-02 | docs/FDD.md | Proposta (pendente) | Proposta: log `worker_stuck_events_recovered` na recuperação do start | CODIGO | src/server.ts |
| FDD-LOG-03 | docs/FDD.md | Proposta (pendente) | Proposta: log `webhook_batch_processed` por lote | TRANSCRICAO | [09:08] Diego |
| FDD-LOG-04 | docs/FDD.md | Proposta (pendente) | Proposta: log `webhook_delivery_succeeded` com evento, webhook, pedido, tentativa, status e duração | TRANSCRICAO | [09:29] Bruno |
| FDD-LOG-05 | docs/FDD.md | Proposta (pendente) | Proposta: log `webhook_delivery_failed` com `errorCode` e `nextAttemptAt` | TRANSCRICAO | [09:29] Bruno |
| FDD-LOG-06 | docs/FDD.md | Proposta (pendente) | Proposta: log `webhook_moved_to_dead_letter` com id da DLQ e motivo | TRANSCRICAO | [09:18] Diego |
| FDD-LOG-07 | docs/FDD.md | Proposta (pendente) | Proposta: log `worker_poll_failed` com o erro original | TRANSCRICAO | [09:29] Bruno |
| FDD-LOG-08 | docs/FDD.md | Observabilidade | Logs `shutdown_initiated` e `bootstrap_failed` com os mesmos nomes de `server.ts` | CODIGO | src/server.ts |
| FDD-LOG-09 | docs/FDD.md | Proposta (pendente) | Proposta: log `webhook_dead_letter_replayed` com `userId` e `requestId` (auditoria pedida na reunião) | TRANSCRICAO | [09:36] Sofia |
| FDD-LOG-10 | docs/FDD.md | Proposta (pendente) | Proposta: log `webhook_secret_rotated` sem a secret | TRANSCRICAO | [09:21] Sofia |
| FDD-LOG-11 | docs/FDD.md | Proposta (pendente) | Proposta: não logar secret, `X-Signature`, payload nem corpo da resposta | TRANSCRICAO | [09:22] Diego |
| FDD-PROP-26 | docs/FDD.md | Proposta (pendente) | Proposta: incluir `secret` e `previousSecret` nos `redactPaths` do logger existente | CODIGO | src/shared/logger/index.ts |
| FDD-TRACE-01 | docs/FDD.md | Observabilidade | `X-Request-Id` gerado ou propagado pelo `requestLogger` e exposto em `req.id` | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-TRACE-02 | docs/FDD.md | Proposta (pendente) | Proposta: `event_id` / `X-Event-Id` como chave de correlação entre outbox, entregas, DLQ, logs e cliente | TRANSCRICAO | [09:25] Diego |
| FDD-TRACE-03 | docs/FDD.md | Observabilidade | `orderId` liga o evento a `order_status_history`; `requestId` não vai à outbox porque a assinatura acordada não o recebe | TRANSCRICAO | [09:41] Bruno |
| FDD-TRACE-04 | docs/FDD.md | Restrição | Sem tracing distribuído nesta fase (não discutido); correlação por ids existentes, sem ferramenta nova | TRANSCRICAO | [09:29] Bruno |
| FDD-SEG-01 | docs/FDD.md | Decisão | HMAC-SHA256 do corpo em `X-Signature` | TRANSCRICAO | [09:20] Sofia; [09:22] Sofia |
| FDD-SEG-02 | docs/FDD.md | Decisão | Uma secret por webhook, nunca global | TRANSCRICAO | [09:21] Sofia |
| FDD-SEG-03 | docs/FDD.md | Proposta (pendente) | Secret gerada pela plataforma; proposta: `randomBytes(32).toString('hex')` de `node:crypto` | TRANSCRICAO | [09:31] Marcos |
| FDD-SEG-04 | docs/FDD.md | Proposta (pendente) | Proposta: secret exibida só na criação e na rotação, nunca em listagem, edição ou histórico | TRANSCRICAO | [09:31] Marcos |
| FDD-SEG-05 | docs/FDD.md | Decisão | Rotação via API, anterior válida por 24 h; assinatura dupla no período é proposta | TRANSCRICAO | [09:21] Sofia |
| FDD-SEG-06 | docs/FDD.md | Decisão | URL precisa ser https; http recusado com erro de validação | TRANSCRICAO | [09:23] Sofia |
| FDD-SEG-07 | docs/FDD.md | Decisão | CRUD, rotação e histórico para qualquer autenticado por enquanto; replay ADMIN com log | TRANSCRICAO | [09:36] Sofia; [09:37] Sofia |
| FDD-SEG-08 | docs/FDD.md | Dependência | Revisão de segurança de pelo menos 2 dias úteis antes do deploy, focada em HMAC e geração de secret | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| FDD-SEG-09 | docs/FDD.md | Risco | Sem vínculo usuário-customer: qualquer autenticado gerencia webhooks e lê histórico de qualquer customer | CODIGO | prisma/schema.prisma |
| FDD-SEG-10 | docs/FDD.md | Risco | Secret em texto puro no banco (HMAC exige a original); proteção em repouso fica para a revisão | TRANSCRICAO | [09:46] Sofia |
| FDD-SEG-11 | docs/FDD.md | Risco | Secret em logs; mitigação proposta: redact e nunca logar o objeto do webhook | TRANSCRICAO | [09:22] Diego |
| FDD-SEG-12 | docs/FDD.md | Risco | `X-Timestamp` fora da assinatura pode ser alterado; proteção contra replay depende da deduplicação | TRANSCRICAO | [09:22] Sofia |
| FDD-INTEG-01 | docs/FDD.md | Integração | `changeStatus` chama `publishWebhookEvent(tx, order, from, to)` após `tx.orderStatusHistory.create`; construtor e `create()` não mudam | CODIGO | src/modules/orders/order.service.ts |
| FDD-INTEG-02 | docs/FDD.md | Integração | Status válidos para `events` a partir de `allowedTransitions` (o mapa `transitions` é interno); sem alteração | CODIGO | src/modules/orders/order.status.ts |
| FDD-INTEG-03 | docs/FDD.md | Integração | Modelo para os schemas do módulo `webhooks` (enum de status, uuid nos params); sem alteração | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-INTEG-04 | docs/FDD.md | Integração | Modelo do `WebhookController`: handlers com `try/catch` e `next(err)`, status 200/201/204 | CODIGO | src/modules/orders/order.controller.ts |
| FDD-INTEG-05 | docs/FDD.md | Integração | Modelo do `WebhookRepository` (recebe `PrismaClient`; listagem com `findMany` e `count`) | CODIGO | src/modules/orders/order.repository.ts |
| FDD-INTEG-06 | docs/FDD.md | Integração | `AppError` como base das novas classes `Webhook*Error`; sem alteração | CODIGO | src/shared/errors/app-error.ts |
| FDD-INTEG-07 | docs/FDD.md | Integração | Recebe as três classes novas de erro; reutiliza `NotFoundError('Customer')` | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INTEG-08 | docs/FDD.md | Integração | Barrel exporta as classes novas | CODIGO | src/shared/errors/index.ts |
| FDD-INTEG-09 | docs/FDD.md | Integração | `authenticate` em todas as rotas novas, `requireRole('ADMIN')` no replay, `req.user.id` na auditoria | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INTEG-10 | docs/FDD.md | Integração | Error middleware serializa os `AppError` novos sem alteração; não atende o worker | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INTEG-11 | docs/FDD.md | Integração | `validate({ body, params, query })` com os schemas novos; sem alteração | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INTEG-12 | docs/FDD.md | Integração | Fornece `req.id` para os logs de replay e rotação | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INTEG-13 | docs/FDD.md | Integração | `paginated()` na listagem de webhooks | CODIGO | src/shared/http/response.ts |
| FDD-INTEG-14 | docs/FDD.md | Integração | Logger do módulo e do worker; inclusão de `secret` no redact é proposta | CODIGO | src/shared/logger/index.ts |
| FDD-INTEG-15 | docs/FDD.md | Integração | Worker usa `createPrismaClient()` para ter instância própria; sem alteração | CODIGO | src/config/database.ts |
| FDD-INTEG-16 | docs/FDD.md | Integração | `env.ts` reutilizado pelo worker; o schema exige `JWT_SECRET` mesmo sem uso | CODIGO | src/config/env.ts |
| FDD-INTEG-17 | docs/FDD.md | Integração | Modelo do novo entry-point do worker: `bootstrap()`, `SIGINT`/`SIGTERM`, `$disconnect()`, `bootstrap_failed` | CODIGO | src/server.ts |
| FDD-INTEG-18 | docs/FDD.md | Integração | `Controllers` ganha `webhooks`; `buildApiRouter` monta os routers novos (montagem conforme o path proposto) | CODIGO | src/routes/index.ts |
| FDD-INTEG-19 | docs/FDD.md | Integração | `buildControllers` instancia repository, service e controller de webhooks como os demais módulos | CODIGO | src/app.ts |
| FDD-INTEG-20 | docs/FDD.md | Integração | Exemplo do encadeamento `authenticate, requireRole('ADMIN'), validate(...)` para o router admin | CODIGO | src/modules/users/user.routes.ts |
| FDD-INTEG-21 | docs/FDD.md | Integração | Enum e quatro models novos, mais a relação inversa em `Customer`; nenhuma relação com `Order` ou `User` | CODIGO | prisma/schema.prisma |
| FDD-INTEG-22 | docs/FDD.md | Integração | Nova migration aditiva ao lado da migration inicial | CODIGO | prisma/migrations/20260519182739_init/migration.sql |
| FDD-INTEG-23 | docs/FDD.md | Integração | Novo script `worker` espelhando `start`; o `build` existente já compila `src/**/*.ts` | CODIGO | package.json |
| FDD-INTEG-24 | docs/FDD.md | Integração | `beforeEach` passa a limpar as tabelas novas antes de `customer.deleteMany()` | CODIGO | tests/setup.ts |
| FDD-INTEG-25 | docs/FDD.md | Integração | Novo helper `createTestWebhook`; `bootstrapAuthenticatedUser('ADMIN' ou 'OPERATOR')` cobre os testes de role | CODIGO | tests/helpers/factories.ts |
| FDD-INTEG-26 | docs/FDD.md | Integração | Testes de pedidos passam sem mudança: sem webhooks, `publishWebhookEvent` só faz um SELECT | CODIGO | tests/orders.test.ts |
| FDD-NOVO-01 | docs/FDD.md | Decisão | Novo entry-point do worker, no molde de `src/server.ts`, executado por `npm run worker` | TRANSCRICAO | [09:11] Larissa |
| FDD-NOVO-02 | docs/FDD.md | Decisão | Routes do novo módulo `webhooks` (routers de customer, webhook e admin) | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-03 | docs/FDD.md | Decisão | Controller do novo módulo `webhooks` (`WebhookController`) | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-04 | docs/FDD.md | Decisão | Service do novo módulo `webhooks` (https, geração e rotação de secret, replay) | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-05 | docs/FDD.md | Decisão | Repository do novo módulo `webhooks` | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-06 | docs/FDD.md | Decisão | Schemas do novo módulo `webhooks` (Zod) | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-07 | docs/FDD.md | Proposta (pendente) | Proposta: componente publicador no módulo `webhooks` com `publishWebhookEvent` e `buildWebhookPayload`, além das cinco camadas | TRANSCRICAO | [09:41] Bruno |
| FDD-NOVO-08 | docs/FDD.md | Decisão | Processador do worker (`WebhookWorker`), dentro do novo módulo `webhooks` | TRANSCRICAO | [09:28] Bruno |
| FDD-NOVO-09 | docs/FDD.md | Proposta (pendente) | Proposta: componente de assinatura no módulo `webhooks` (`generateSecret`, `signBody`), além das cinco camadas | TRANSCRICAO | [09:20] Sofia |
| FDD-NOVO-10 | docs/FDD.md | Proposta (pendente) | Proposta: componente de constantes no módulo `webhooks`, além das cinco camadas | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-11 | docs/FDD.md | Proposta (pendente) | Proposta: três arquivos de teste novos em `tests/`, no padrão dos testes existentes | CODIGO | tests/orders.test.ts |
| FDD-DEP-01 | docs/FDD.md | Dependência | Cliente HTTP: `fetch` global do Node (`engines.node >= 20`) | CODIGO | package.json |
| FDD-DEP-02 | docs/FDD.md | Dependência | Timeout de 10 s com `AbortSignal.timeout()`, nativo no Node 20 | CODIGO | package.json |
| FDD-DEP-03 | docs/FDD.md | Dependência | HMAC-SHA256, secret aleatória e comparação segura com `node:crypto` | TRANSCRICAO | [09:20] Sofia |
| FDD-DEP-04 | docs/FDD.md | Dependência | UUID do evento com o pacote `uuid` já usado no projeto | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-DEP-05 | docs/FDD.md | Dependência | `@prisma/client` / `prisma` 5.22.0 (`Json`, `createMany` em MySQL) | CODIGO | package.json |
| FDD-DEP-06 | docs/FDD.md | Dependência | `zod` 3.23.8 | CODIGO | package.json |
| FDD-DEP-07 | docs/FDD.md | Dependência | `pino` 9.5.0 | CODIGO | package.json |
| FDD-DEP-08 | docs/FDD.md | Dependência | `vitest` 2.1.4 e `supertest` 7.0.0 | CODIGO | package.json |
| FDD-DEP-09 | docs/FDD.md | Restrição | Sem dependências novas | TRANSCRICAO | [09:29] Bruno; [09:30] Larissa |
| FDD-COMPAT-01 | docs/FDD.md | Restrição | Migração aditiva: só cria tabelas e um enum; nenhuma coluna existente muda | CODIGO | prisma/schema.prisma |
| FDD-COMPAT-02 | docs/FDD.md | Restrição | Para quem não cadastra webhook, `changeStatus` faz um SELECT a mais e respostas ficam iguais | CODIGO | src/modules/orders/order.service.ts |
| FDD-COMPAT-03 | docs/FDD.md | Restrição | `DELETE /api/v1/orders/:id` não é afetado, pois a outbox não tem FK para `orders` | CODIGO | src/modules/orders/order.service.ts |
| FDD-COMPAT-04 | docs/FDD.md | Proposta (pendente) | Proposta: `DELETE /api/v1/customers/:id` leva webhooks, outbox e entregas em cascata e a DLQ fica (decorre da proposta de 4.1); customer com pedidos segue bloqueado pela FK RESTRICT | CODIGO | src/modules/customers/customer.service.ts |
| FDD-COMPAT-05 | docs/FDD.md | Restrição | Transação de `changeStatus` ganha um SELECT e um INSERT em lote; timeout padrão do Prisma não é alterado | CODIGO | src/modules/orders/order.service.ts |
| FDD-COMPAT-06 | docs/FDD.md | Proposta (pendente) | Proposta: ordem de deploy: migration, API, worker; com o worker parado os eventos acumulam como PENDING | TRANSCRICAO | [09:06] Diego |
| FDD-COMPAT-07 | docs/FDD.md | Proposta (pendente) | Proposta: rollback: parar o worker e reverter a chamada única em `changeStatus`; tabelas novas podem ficar | TRANSCRICAO | [09:41] Bruno |
| FDD-TESTE-01 | docs/FDD.md | Critério de Aceite | Convenção de testes: Vitest + Supertest contra MySQL real, `singleFork` e sem paralelismo de arquivos | CODIGO | vitest.config.ts |
| FDD-TESTE-02 | docs/FDD.md | Critério de Aceite | Unitários: assinatura HMAC de referência, payload sem `items`, agenda de retry de 1 a 6 | TRANSCRICAO | [09:17] Diego; [09:20] Sofia |
| FDD-TESTE-03 | docs/FDD.md | Critério de Aceite | Integração da API: CRUD, https, 404, cascade, rotação e replay com roles | TRANSCRICAO | [09:36] Sofia; [09:23] Sofia |
| FDD-TESTE-04 | docs/FDD.md | Critério de Aceite | Integração com pedidos: linha criada só para interessado e atomicidade com rollback | TRANSCRICAO | [09:40] Bruno; [09:34] Bruno |
| FDD-TESTE-05 | docs/FDD.md | Critério de Aceite | Worker: 2xx, 500, timeout, sexta falha, ordem, headers, 64 KB, lote cheio, recuperação | TRANSCRICAO | [09:42] Diego; [09:44] Diego |
| FDD-CA-01 | docs/FDD.md | Critério de Aceite | Migration aditiva com os quatro models e o enum; `db:migrate` e `npm test` passam | CODIGO | prisma/schema.prisma |
| FDD-CA-02 | docs/FDD.md | Critério de Aceite | `changeStatus` chama `publishWebhookEvent` com o `tx`; erro na outbox desfaz status, histórico e estoque | TRANSCRICAO | [09:41] Bruno; [09:40] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de Aceite | Linha só para webhooks ativos interessados, uma por webhook; payload sem `items` | TRANSCRICAO | [09:34] Bruno; [09:43] Diego |
| FDD-CA-04 | docs/FDD.md | Critério de Aceite | `npm run worker` sobe processo separado com PrismaClient próprio, polling de 2 s, ordem de `createdAt` | TRANSCRICAO | [09:11] Larissa; [09:09] Diego |
| FDD-CA-05 | docs/FDD.md | Critério de Aceite | Timeout de 10 s, 2xx DELIVERED, retry 1m/5m/30m/2h/12h, 6ª falha na DLQ com payload, motivo e timestamp | TRANSCRICAO | [09:42] Diego; [09:17] Larissa |
| FDD-CA-06 | docs/FDD.md | Critério de Aceite | Headers `Content-Type`, `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp`, `X-Signature` em todo envio | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| FDD-CA-07 | docs/FDD.md | Critério de Aceite | `X-Signature` verificável com HMAC-SHA256 do corpo cru e a secret do webhook | TRANSCRICAO | [09:22] Sofia |
| FDD-CA-08 | docs/FDD.md | Critério de Aceite | Durante 24 h após a rotação, assinatura verificável também com a secret anterior (assinatura dupla proposta) | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-09 | docs/FDD.md | Critério de Aceite | URL não https recusada com 400 `WEBHOOK_INVALID_URL` | TRANSCRICAO | [09:23] Sofia; [09:28] Bruno |
| FDD-CA-10 | docs/FDD.md | Critério de Aceite | Corpo acima de 64 KB não é enviado e vai à DLQ (destino proposto) | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-11 | docs/FDD.md | Critério de Aceite | Os 7 endpoints respondem com os status e códigos documentados; secret só na criação e rotação | TRANSCRICAO | [09:33] Bruno; [09:35] Diego |
| FDD-CA-12 | docs/FDD.md | Critério de Aceite | Replay exige ADMIN (403 para OPERATOR), recoloca como PENDING e gera log com `userId` | TRANSCRICAO | [09:36] Sofia; [09:36] Larissa |
| FDD-CA-13 | docs/FDD.md | Critério de Aceite | Histórico devolve no máximo 100 entregas com sucesso/falha, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-14 | docs/FDD.md | Critério de Aceite | Worker recupera PROCESSING no start e encerra com SIGTERM/SIGINT após o envio em curso (proposta) | CODIGO | src/server.ts |
| FDD-CA-15 | docs/FDD.md | Critério de Aceite | `redactPaths` cobre `secret` e `previousSecret`; nenhum log com secret ou assinatura (proposta) | CODIGO | src/shared/logger/index.ts |
| FDD-CA-16 | docs/FDD.md | Critério de Aceite | Error middleware sem alteração e nenhuma dependência nova além do script `worker` | TRANSCRICAO | [09:29] Bruno |
| FDD-CA-17 | docs/FDD.md | Critério de Aceite | `tests/orders.test.ts` passa sem alteração | CODIGO | tests/orders.test.ts |
| FDD-CA-18 | docs/FDD.md | Critério de Aceite | Revisão de segurança concluída com pelo menos 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-RISCO-01 | docs/FDD.md | Risco | Cliente lento segura o worker único e sequencial; ciclo de até ~100 s atrasa outros clientes | TRANSCRICAO | [09:42] Diego; [09:13] Diego |
| FDD-RISCO-02 | docs/FDD.md | Risco | Throughput limitado por um worker sequencial; backlog cresce em picos | TRANSCRICAO | [09:08] Diego; [09:13] Diego |
| FDD-RISCO-03 | docs/FDD.md | Risco | Reenvio de evento já recebido (timeout, queda do worker, replay) | TRANSCRICAO | [09:24] Diego; [09:26] Marcos |
| FDD-RISCO-04 | docs/FDD.md | Risco | Retry reordena eventos do mesmo pedido; `from_status`/`to_status` permitem detectar | TRANSCRICAO | [09:12] Diego |
| FDD-RISCO-05 | docs/FDD.md | Risco | Erro em `publishWebhookEvent` bloqueia a mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-RISCO-06 | docs/FDD.md | Risco | Vazamento de secret em log; rotação com 24 h e redact (proposta) | TRANSCRICAO | [09:22] Diego; [09:21] Sofia |
| FDD-RISCO-07 | docs/FDD.md | Risco | Secret em texto puro no banco; pendente da revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| FDD-RISCO-08 | docs/FDD.md | Risco | Qualquer autenticado gerencia webhooks de qualquer customer; aceito por enquanto | CODIGO | prisma/schema.prisma |
| FDD-RISCO-09 | docs/FDD.md | Risco | Crescimento contínuo de outbox, entregas e DLQ; arquivamento fora do escopo | TRANSCRICAO | [09:08] Diego |
| FDD-RISCO-10 | docs/FDD.md | Proposta (pendente) | Proposta: cascade na remoção apaga pendentes e histórico; DLQ preservada; alternativa é desativar | TRANSCRICAO | [09:18] Diego |
| FDD-RISCO-11 | docs/FDD.md | Risco | Rajada de eventos para um cliente; sem rate limiting nesta fase | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| FDD-QA-01 | docs/FDD.md | Questão em Aberto | `customer_id` no body ou no path (proposta em 6.0) | TRANSCRICAO | [09:32] Larissa |
| FDD-QA-02 | docs/FDD.md | Questão em Aberto | Secret que assina nas 24 h, `X-Timestamp` no HMAC e codificação da assinatura | TRANSCRICAO | [09:21] Sofia; [09:44] Diego |
| FDD-QA-03 | docs/FDD.md | Questão em Aberto | Outbox por evento ou por endpoint; eventos e DLQ de webhook editado ou removido | TRANSCRICAO | [09:44] Sofia; [09:33] Bruno |
| FDD-QA-04 | docs/FDD.md | Questão em Aberto | Quais respostas contam como falha e significado do estado FAILED | TRANSCRICAO | [09:42] Diego; [09:08] Diego |
| FDD-QA-05 | docs/FDD.md | Questão em Aberto | Replay reaproveita o `X-Event-Id` | TRANSCRICAO | [09:18] Diego; [09:25] Diego |
| FDD-QA-06 | docs/FDD.md | Questão em Aberto | Efeito do retry sobre a ordem por pedido | TRANSCRICAO | [09:12] Diego |
| FDD-QA-07 | docs/FDD.md | Questão em Aberto | Evento na criação do pedido (`PENDING`), não implementado | CODIGO | src/modules/orders/order.service.ts |
| FDD-QA-08 | docs/FDD.md | Questão em Aberto | Nome e retenção da tabela de entregas; "últimos 100" como exibição | TRANSCRICAO | [09:34] Marcos |
| FDD-QA-09 | docs/FDD.md | Questão em Aberto | Uso de `WEBHOOK_SECRET_REQUIRED` (reservado) | TRANSCRICAO | [09:28] Bruno |
| FDD-QA-10 | docs/FDD.md | Questão em Aberto | Guarda da secret em repouso e redact da secret no logger | TRANSCRICAO | [09:46] Sofia |
| FDD-QA-11 | docs/FDD.md | Questão em Aberto | FAILED/DLQ inclui payload acima de 64 KB? ADR-003 e ADR-005 põem na DLQ só o que esgotou retentativas | TRANSCRICAO | [09:24] Larissa; [09:18] Diego |
| FDD-QA-12 | docs/FDD.md | Fora de Escopo (Adiado) | Adiados: rate limiting, e-mail, múltiplos workers, arquivamento, endurecimento de roles | TRANSCRICAO | [09:48] Larissa |

## Itens sem origem identificável

Nenhum. Todas as propostas do autor encontradas nos documentos têm origem numa fala que deixou a lacuna ou num padrão do código, registrada na linha correspondente acima.
