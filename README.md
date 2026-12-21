# Design docs do Sistema de Webhooks de Notificação de Pedidos

Pacote de design docs (PRD, RFC, FDD, ADRs e tracker de rastreabilidade) produzido com IA a partir da transcrição de uma reunião técnica e do código de um OMS existente.

## Sobre o desafio

O ponto de partida é um Order Management System em Node.js, TypeScript, Express e Prisma/MySQL que já funciona, mas não avisa ninguém quando um pedido muda de status, e a transcrição de uma reunião de cerca de 55 minutos em que tech lead, PM, engenheiros e segurança decidiram construir webhooks de notificação de pedidos. Nada foi registrado além da transcrição. A tarefa foi transformar essas duas fontes em PRD, RFC, FDD, ADRs e um tracker de rastreabilidade, num nível em que o time consiga começar a implementar, sem alterar o código da aplicação.

A exigência central é a rastreabilidade total: todo requisito, decisão, número e restrição tem de apontar para uma fala da reunião (`[hh:mm] Nome`) ou para um arquivo do código, e nada pode ser inventado. Isso inclui saber o que não entra: a reunião descarta e adia várias ideias, e elas não podem reaparecer como requisito. Enunciado original: https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia

## Ferramentas de IA utilizadas

- **Claude Code (app desktop, modelo Claude Opus 5.5)**: orquestrador. O chat principal só montou os prompts, leu os resultados, fez a triagem dos achados e conversou comigo; não leu nem escreveu os documentos diretamente.
- **Subagentes do Claude Code com personas**: todo trabalho de leitura, escrita e revisão rodou em subagentes novos, com contexto isolado e uma persona por tarefa: analista/arquiteto (análise inicial), arquiteto (ADRs, RFC), arquiteto + dev sênior (FDD), product manager (PRD), analista (tracker), tech writer (este README) e revisor independente (todas as revisões).
- **Skill de orquestração própria (`dev-pipeline`)**: o fluxo que encadeia análise, gates de aprovação, escrita, revisão independente e correção. É inspirado nas personas do método BMad (analista, arquiteto, PM, tech writer).
- **Scripts de verificação gerados pela IA**: um confere o tracker (cada par `[hh:mm] Nome` existe na transcrição, cada caminho de Fonte `CODIGO` existe no repositório, cobertura por documento calculada contra o inventário de itens extraído dos próprios documentos); outro varre os documentos e confirma que todo caminho de código citado existe.

## Workflow adotado

Atuei como maestro e PO: aprovei a análise, decidi cada ambiguidade e aprovei cada rodada de correção. A ordem real foi:

1. **Análise** (somente leitura): enunciado, transcrição inteira e código. Saiu um inventário com timestamps (decisões, requisitos, requisitos não funcionais, restrições, 15 itens descartados, 5 adiados, questões em aberto, ganchos no código), um mapa do código com caminhos reais, uma lista de itens com risco de alucinação (exigências do enunciado sem origem direta: meta quantitativa do PRD, probabilidade e impacto de riscos, 4 endpoints no FDD quando a reunião só disse 2 paths, observabilidade não discutida) e 15 pontos ambíguos para eu decidir.
2. **Minhas decisões sobre as ambiguidades.** A regra geral foi: **o que a reunião não decidiu, a documentação não decide**. Na prática, isso vira uma **questão em aberto** no RFC ou um item marcado **"Proposta do autor — pendente de revisão"** no FDD (e, quando aparece, também no PRD e no RFC). Exemplos: a reunião fala em "5 tentativas", mas lista 5 intervalos (1m/5m/30m/2h/12h) que somam "quase 15 horas"; registrei como 1 envio + 5 retentativas, com nota da divergência. O `customer_id` "no body ou no path" (`[09:32] Larissa`) ficou no path como proposta no FDD e como questão em aberto no RFC. Os ADRs seguem o padrão `ADR-NNN` do enunciado; o README herdado em `docs/adrs/`, que prescrevia `0001-`, foi atualizado para essa convenção e ganhou um índice.
3. **ADRs** (7), primeiro, porque são o esqueleto das decisões.
4. **RFC e FDD em paralelo**, em subagentes separados, ambos em cima dos ADRs já revisados.
5. **PRD**, por último entre os grandes documentos, como consolidação.
6. **Tracker**, gerado varrendo os documentos prontos e conferido por script.
7. **README** (este documento) e revisão final do pacote.

Cada documento passou pelo mesmo ciclo: escrever, **revisão independente** por um subagente novo, que não recebe o raciocínio de quem escreveu (só os documentos, a transcrição, o código, os critérios de aceite e as minhas decisões), corrigir, segunda revisão independente. Se a segunda revisão ainda achasse algo, o fluxo parava e eu decidia. Isso aconteceu duas vezes: no RFC/FDD e no PRD.

```mermaid
flowchart TD
    A["Análise: enunciado, transcrição e código"] --> G{"Autor aprova a análise e decide as 15 ambiguidades"}
    G --> ADR["7 ADRs"]
    ADR --> RFC["RFC"]
    ADR --> FDD["FDD"]
    RFC --> PRD["PRD"]
    FDD --> PRD
    PRD --> TR["Tracker + scripts de verificação"]
    TR --> RD["README"]
    RD --> FIM["Revisão final do pacote"]
```

Ciclo aplicado a ADRs, RFC + FDD e PRD:

```mermaid
flowchart LR
    W["Escrita (subagente com persona)"] --> R1["Revisão independente 1 (subagente novo)"]
    R1 --> C1["Correção"]
    C1 --> R2["Revisão independente 2"]
    R2 -->|sem achados relevantes| OK["Aprovado"]
    R2 -->|ainda há achados| PO["Autor decide"] --> C2["Correção final"] --> OK
```

## Prompts customizados

Os artefatos de planejamento (análise, decisões sobre ambiguidades, prompts, relatórios de revisão e scripts) ficaram numa pasta local fora do repositório público. Nos trechos abaixo, os caminhos dessa pasta foram trocados por `<pasta de planejamento>/...` e o caminho absoluto do repositório por `<raiz do repositório>`; `analise.md` é o inventário da etapa de análise e `decisoes-po.md` registra as minhas decisões sobre as ambiguidades. O resto é texto real dos prompts, com `[...]` onde houve corte.

### 1. Revisão independente (reutilizado em todos os estágios)

O prompt mais importante do processo. Foi escrito para um revisor cético que não viu a escrita: ele confere cada timestamp na transcrição e cada caminho no código, e as minhas decisões entram só como algo a verificar, não a reabrir.

```markdown
# Prompt — Revisão independente de documentos (reutilizado em cada estágio)

Você é um revisor técnico cético. Não participou da escrita e não recebe o raciocínio de quem escreveu. Seu trabalho é achar erro, não elogiar.

Repositório: `<raiz do repositório>`

Fontes da verdade: `TRANSCRICAO.md` (reunião, formato `[hh:mm] Nome: fala`) e o código em `src/`, `prisma/`, `tests/`, `package.json`. Critérios de aceite: seção "Critérios de Aceite" e o requisito correspondente no `README.md` (enunciado do desafio). Decisões sobre ambiguidades já tomadas pelo dono do trabalho: `<pasta de planejamento>/decisoes-po.md` (não reabra esses pontos; só verifique se foram respeitados).

Documentos a revisar neste estágio: **{{ALVO}}**

## Verifique, item a item
1. **Critérios de aceite** do enunciado para estes documentos: marque cada um como OK / FALHA com evidência (seção ou linha).
2. **Rastreabilidade**: toda afirmação de requisito, decisão, número (tempo, tentativas, limites), restrição ou nome técnico tem origem na transcrição ou no código. Para cada timestamp citado, confira na transcrição que a fala existe naquele `[hh:mm]` com aquele falante e diz aquilo. Liste cada citação errada ou inexistente.
3. **Código**: todo caminho de arquivo, classe, função, modelo Prisma ou linha citado existe e faz o que o documento diz. Liste os que não existem ou estão descritos errado.
4. **Descartados/adiados**: nada que a reunião descartou ou adiou aparece como requisito ou decisão.
5. **Invenção**: algo que soa plausível mas não tem origem e não está marcado como proposta/avaliação do autor.
6. **Altura do documento**: duplicação indevida de detalhe entre documentos [...]
7. **Consistência** entre os documentos do pacote já existentes em `docs/` [...]

## Saída
Não edite nenhum arquivo. Responda com uma lista de achados, cada um com: severidade (BLOQUEANTE = viola critério de aceite ou contradiz a fonte / IMPORTANTE = inventado, inconsistente, ou altura errada / MENOR), arquivo + seção, o problema, a evidência (timestamp ou caminho) e a correção sugerida. [...]
```

### 2. Regras anti-alucinação do FDD

O FDD é o documento em que a IA mais precisa completar lacunas (paths, campos, códigos de erro). Por isso o prompt manda conferir cada timestamp, marcar toda definição própria com uma etiqueta fixa e lista nominalmente o que foi descartado ou adiado, para que não volte como requisito.

```markdown
## Leia antes de escrever
[...]
4. `TRANSCRICAO.md` inteira — confira cada `[hh:mm] Nome` citado.
[...]
4. **Modelo de dados** — [...] Onde a reunião não definiu (outbox por evento vs por evento×endpoint, nome da tabela de entregas, "últimos 100"), escolha a opção mais simples e marque **"Proposta do autor — pendente de revisão"**.
[...]
## Regras
- Nada inventado. Cada número, header, código de erro e campo tem origem na transcrição ou no código, ou é marcado "Proposta do autor — pendente de revisão". Use uma marcação consistente.
- Itens descartados (ex.: `items` no payload, secret global, exactly-once, filtro na hora do envio, ID auto-incremental) e adiados (rate limiting, e-mail, dashboard, múltiplos workers) nunca aparecem como requisito.
- Os exemplos JSON devem ser coerentes com o schema real (nomes de campos do modelo `Order`, enums de status de `prisma/schema.prisma`).
- Coerência com os ADRs: mesmas tabelas, headers, números. Linke os ADRs onde a decisão é tomada.
- Sem emojis; sem rótulos internos (nada de "analise.md", "decisões do PO", "PO"). Documento público.
```

### 3. Regras dos ADRs para o que a reunião não discutiu

Trecho do prompt dos ADRs. O MADR pede alternativas para cada decisão, mas a reunião não discutiu alternativa para tudo; o prompt obriga a marcar a alternativa plausível como não discutida, em vez de atribuí-la ao time.

```markdown
- **Alternativas Consideradas** — cada alternativa REAL discutida na reunião, com o motivo do descarte e o timestamp. Se a reunião não discutiu alternativa para algo, use uma alternativa plausível e marque explicitamente "(alternativa não discutida na reunião, registrada para completude)".
[...]
## Regras
[...]
- Nada inventado. Se não está na transcrição nem no código, não entra; ambiguidades registradas em `decisoes-po.md` aparecem como ambiguidade ("a reunião não definiu X"), não como decisão.
- ADR-003: registre 1 envio inicial + 5 retentativas com nota sobre a divergência com "total 5 tentativas".
[...]
- Itens descartados ou adiados nunca aparecem como decisão.
```

### 4. Tracker: como tratar itens "Proposta do autor"

As propostas não vêm literalmente da reunião, mas também não podem ficar sem origem no tracker. O prompt manda apontar a lacuna ou o padrão de código que motivou cada proposta e, se não houver nenhum, separá-la para decisão em vez de inventar uma fonte.

```markdown
### Itens "Proposta do autor"
Eles não vêm literalmente da reunião, mas toda proposta nasce de algo: uma lacuna levantada na reunião ou um padrão do código. Registre-os com Tipo = `Proposta (pendente)`, Fonte = a origem da lacuna ou do padrão (ex.: `[09:32] Larissa` para customer_id no path; `src/routes/index.ts` para o prefixo `/api/v1`; `src/modules/orders/order.routes.ts` para o padrão REST), e diga no Conteúdo que é proposta. Se uma proposta não tiver origem identificável alguma, NÃO a invente no tracker: liste-a em uma seção final "Itens sem origem identificável" com o documento e a seção — o orquestrador vai decidir se ela sai do documento.

## Metas obrigatórias (verificar por script antes de entregar)
[...]
- Toda Localização CODIGO: o arquivo existe (arquivos "a criar" NÃO entram como Fonte CODIGO).
- Coerência: a Localização do tracker para um item deve bater com o timestamp que o próprio documento cita para aquele item.
```

## Iterações e ajustes

Cada bloco de documentos (ADRs, RFC + FDD, PRD) passou por geração inicial e dois ciclos de revisão independente e correção, o que dá de 3 a 4 gerações por documento contando a inicial. Foram cerca de 7 rodadas de revisão independente no total: duas por bloco e a revisão final do pacote. Depois, a varredura do tracker ainda levou a correções em documentos já aprovados. Os principais erros da IA, por documento:

### ADRs

Revisão 1: 0 bloqueantes, 3 importantes, 8 menores. Revisão 2: 0 importantes, 3 menores, corrigidos com ajustes de redação.

- **Afirmação falsa sobre o código.** O ADR-004 dizia que a secret "passa por logs". O `src/middlewares/request-logger.middleware.ts` não loga o corpo da requisição; o risco real é que o `redactPaths` de `src/shared/logger/index.ts` não cobre um campo `secret`. O texto foi reescrito com o risco real.
- **Contradição entre ADRs.** O ADR-005 dizia que "todo evento é entregue pelo menos uma vez", o que contradiz o ADR-003: depois das retentativas, o evento vai para a DLQ. Corrigido para refletir a DLQ.
- **ADR na altura errada e generalização falsa.** O ADR-006 desceu a detalhe de FDD (hierarquia de classes de erro, códigos Prisma P2002/P2025, tipo de coluna) e afirmou que "todas as tabelas usam UUID". É falso: `OrderNumberSequence` usa `Int` em `prisma/schema.prisma`. O detalhe foi para o FDD e a afirmação saiu.
- **Estado inexistente na máquina de estados.** O ADR-007 listava PENDING como destino de transição, mas nenhuma transição leva a PENDING em `src/modules/orders/order.status.ts`.
- **Inferências atribuídas a falantes.** "Reduz o escopo da revisão de segurança (`[09:46] Sofia`)": a Sofia não disse isso. "Documentação é tarefa do Produto": o Marcos só se ofereceu para documentar (`[09:26] Marcos`). As duas foram reescritas conforme as falas.

### RFC e FDD

Revisão 1: 0 bloqueantes, 4 importantes, 14 menores. Revisão 2: 2 importantes, 10 menores; como a segunda revisão ainda achou itens importantes, eu decidi a correção.

- **Critério cumprido só numa leitura branda.** Só 1 dos 7 endpoints do FDD tinha bloco de request completo, e o PATCH não tinha response JSON. Todos passaram a ter request de exemplo, e os que devolvem corpo, response JSON com status.
- **Códigos de erro atribuídos à reunião sem origem.** O FDD citava como da reunião `WEBHOOK_DELIVERY_TIMEOUT`, `WEBHOOK_RETRIES_EXHAUSTED` e `WEBHOOK_PAYLOAD_TOO_LARGE`, mas a reunião só nomeou `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` (`[09:28] Bruno`). Os demais ficaram marcados como proposta.
- **Proposta tratada como decisão.** O FDD dava como decidido o redact da secret no logger, que no RFC era proposta. Alinhado como proposta nos dois.
- **Exemplos contraditórios.** O mesmo `eventId` aparecia entregue com sucesso e também na DLQ, e havia um retry antes do intervalo mínimo de 1 minuto. Os exemplos foram refeitos.
- **Gold-plating cortado.** Colunas `replayedAt`/`replayedById` com erro 409, um script de worker para desenvolvimento e um risco de SSRF que a reunião não discutiu saíram do FDD.
- **Proposta contra a reunião.** Remover um webhook apagava a DLQ em cascata, contra a DLQ como "evidence pra debug" (`[09:18] Diego`). A DLQ passou a ser preservada.
- **Questões abertas apresentadas como fato** (segunda revisão). Trechos do FDD davam como certo que o replay mantém o `X-Event-Id` (questão Q10 do RFC) e a ordem de entrega durante o retry (Q12), citando falas do Diego que não decidem isso. Voltaram a ser questões em aberto.
- **Tamanho.** O RFC foi enxugado de cerca de 1.900 para cerca de 1.650 palavras, para caber com folga nas 4 páginas.

### PRD

Revisão 1: 0 bloqueantes, 3 importantes, 7 menores. Revisão 2: 1 importante, 3 menores; de novo, eu decidi a correção.

- **Critério de aceitação decidindo questão aberta.** Um critério definia implicitamente qual secret assina durante o grace period da rotação, que é questão em aberto no RFC. Reescrito sem decidir.
- **Classificação errada de fora de escopo.** "Ordem global" estava como Adiado, mas na reunião ela foi tratada como não requerida (`[09:13] Larissa`, `[09:14] Marcos`); o adiado é a escala para múltiplos workers.
- **Meta sem marca de proposta.** "3 de 3 clientes integrados" aparecia como meta do time, mas a reunião só nomeia os três clientes (`[09:00] Marcos`). Passou a ser marcada como proposta do autor.
- **Promessa sem ressalva** (segunda revisão). O PRD prometia ordem por pedido sem a ressalva de que, durante retry, a ordem é questão em aberto (RFC Q12).

### Tracker e ajustes finais

- **Falhas de origem achadas pela varredura do tracker em documentos já aprovados.** O ADR-003 chamava a leitura "1 envio + 5 retentativas" de "interpretação registrada pelo time", mas ninguém registrou isso: é interpretação minha. No FDD, a seção 12 (ordem de deploy, rollback, cascata ao apagar customer) e o limite de 2048 caracteres da URL estavam sem marca de proposta, e um item de "não discutido" estava sem citação. Tudo foi corrigido. É o caso que o enunciado descreve: se não dá para preencher a Localização, a informação provavelmente foi inventada.
- **Caminhos de arquivos que ainda não existem.** Os documentos citavam, marcados como "a criar", caminhos do entry-point do worker, do módulo de webhooks e dos testes, embora os nomes tenham vindo da própria reunião (`[09:11] Larissa`, `[09:27] Bruno`, `[09:28] Bruno`). Decidi seguir ao pé da letra o critério "nenhum arquivo de código mencionado nos documentos é inexistente no repositório": essas menções foram reescritas como componentes ("novo entry-point no molde de `src/server.ts`", "novo módulo webhooks em `src/modules/`"), e um script passou a verificar todo caminho de código citado nos documentos.

O código da aplicação (`src/`, `prisma/`, `tests/`, configurações) não foi alterado em nenhum momento; a entrega é só documental.

## Como navegar a entrega

```
.
├── README.md                 este documento (processo de produção)
├── TRANSCRICAO.md            transcrição da reunião (fonte, não alterada)
└── docs/
    ├── PRD.md
    ├── RFC.md
    ├── FDD.md
    ├── TRACKER.md
    └── adrs/
        ├── README.md         (herdado do repositório base)
        ├── ADR-001-outbox-transacional-no-mysql.md
        ├── ADR-002-worker-separado-com-polling.md
        ├── ADR-003-retry-com-backoff-exponencial-e-dlq.md
        ├── ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md
        ├── ADR-005-entrega-at-least-once-com-x-event-id.md
        ├── ADR-006-reuso-dos-padroes-do-projeto.md
        └── ADR-007-payload-snapshot-com-filtro-na-insercao.md
```

### Ordem sugerida de leitura

A ordem vai do mais alto nível para o mais detalhado, e cada documento remete ao seguinte em vez de repeti-lo:

1. [`docs/PRD.md`](docs/PRD.md): por que e o quê. Problema, público, escopo e fora de escopo, requisitos e métricas de sucesso.
2. [`docs/RFC.md`](docs/RFC.md): como pretendemos resolver. Proposta em nível de arquitetura, alternativas descartadas na reunião e as questões em aberto (Q1 a Q12).
3. [`docs/adrs/`](docs/adrs/): por que decidimos exatamente assim. Uma decisão por arquivo, de ADR-001 (outbox no MySQL) a ADR-007 (payload snapshot e filtro na inserção).
4. [`docs/FDD.md`](docs/FDD.md): como construir. Modelo de dados, fluxos, contratos HTTP, matriz de erros `WEBHOOK_*`, resiliência, observabilidade e a integração com o código existente.
5. [`docs/TRACKER.md`](docs/TRACKER.md): de onde veio cada coisa. Para consultar ao lado dos outros documentos, não para ler de ponta a ponta.

Quem só precisa implementar pode ir direto para RFC, ADRs e FDD; quem quer auditar uma afirmação vai do documento para o tracker e dele para a transcrição ou o código.

### Convenção "Proposta do autor — pendente de revisão"

O que a reunião não definiu, mas o documento precisava definir para ser acionável (paths de endpoints, nomes de campos e tabelas, códigos de erro além dos três citados, métricas), aparece marcado como **[Proposta do autor — pendente de revisão]**, sobretudo no FDD. Essas marcas não são decisões do time: são a opção mais simples, à espera da revisão dos participantes. O que foi levantado e não decidido está nas questões em aberto do RFC.

### Como usar o TRACKER

O topo do [`docs/TRACKER.md`](docs/TRACKER.md) traz o resumo de cobertura gerado por script: 549 linhas no total, 437 (79,6%) com Fonte `TRANSCRICAO` e 112 com Fonte `CODIGO`, e 100% dos itens identificáveis de cada documento com linha. Das 549 linhas, 87 no total (somando as duas Fontes) são do tipo `Proposta (pendente)`; sem elas, a parcela `TRANSCRICAO` é de 78,8% (364 de 462). Há uma tabela por documento, todas com o cabeçalho `ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização`. Para checar um item, procure o ID derivado do que o documento já usa, com o prefixo do documento (`Q6` do RFC vira `RFC-Q06`; `OT-01` do FDD vira `FDD-OT-01`; `PRD-FR-01` fica igual), ou o ID no padrão `<DOC>-<CATEGORIA>-<nº>` e siga a Localização: `[hh:mm] Nome` no `TRANSCRICAO.md` ou o caminho do arquivo no código. Nas linhas `Proposta (pendente)`, a Localização aponta para a lacuna da reunião ou o padrão do código que motivou a proposta.
