# Decisões de arquitetura do Horalis

Este diretório reúne as ADRs (Architecture Decision Records) do Horalis, reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). Cada ADR traz contexto, opções consideradas, decisão, consequências e as evidências que a sustentam.

## ADRs

| Nº | Título | Status | Data | Link |
| --- | --- | --- | --- | --- |
| ADR-001 | Monólito Laravel com telas em Blade | Accepted | 2019-04-01 | [ADR-001](ADR-001-monolito-laravel-com-blade.md) |
| ADR-002 | Hospedagem de produção em uma VPS única | Superseded | 2019-04-02 | [ADR-002](ADR-002-hospedagem-em-vps-unica.md) |
| ADR-003 | Isolamento dos dados com um schema por clínica | Superseded | 2019-04-02 | [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) |
| ADR-004 | Lembretes por e-mail enviados por um comando agendado no cron | Superseded | 2019-06-03 | [ADR-004](ADR-004-lembretes-por-email-em-comando-agendado.md) |
| ADR-005 | Fila no Redis com worker dedicado para enviar os lembretes | Accepted | 2020-02-12 | [ADR-005](ADR-005-fila-redis-com-worker-para-lembretes.md) |
| ADR-006 | Lembretes por SMS, com o Twilio como provedor | Accepted | 2020-03-10 | [ADR-006](ADR-006-lembretes-por-sms-via-twilio.md) |
| ADR-007 | Interface `CanalLembrete` para os canais de lembrete | Accepted | 2020-03-10 | [ADR-007](ADR-007-interface-canal-lembrete.md) |
| ADR-008 | API REST com a versão na URL (`/api/v1`) | Accepted | 2021-02-17 | [ADR-008](ADR-008-api-rest-versionada-na-url.md) |
| ADR-009 | Autenticação da API com Sanctum, um token por dispositivo | Accepted | 2021-02-17 | [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md) |
| ADR-010 | Migração da produção da VPS para a AWS | Accepted | 2021-06-07 | [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md) |
| ADR-011 | Anexos no S3 com download por URL pré-assinada | Accepted | 2021-08-10 | [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) |
| ADR-012 | Sessões do painel no Redis | Accepted | 2021-08-10 | [ADR-012](ADR-012-sessoes-no-redis.md) |
| ADR-013 | Criptografia de CPF e notas clínicas campo a campo, com hash do CPF para a busca | Accepted | 2022-05-03 | [ADR-013](ADR-013-criptografia-de-campo-e-cpf-hash.md) |
| ADR-014 | Schema único com coluna tenant_id e escopo global na aplicação | Accepted | 2022-05-20 | [ADR-014](ADR-014-schema-unico-com-tenant-id.md) |
| ADR-015 | WhatsApp como canal principal dos lembretes, com fallback para SMS | Accepted | 2023-09-12 | [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md) |
| ADR-016 | Remoção do canal de e-mail dos lembretes | Accepted | 2023-12-05 | [ADR-016](ADR-016-remocao-do-canal-de-email.md) |

## Linha do tempo

### 2019

- 2019-04-01 — [ADR-001](ADR-001-monolito-laravel-com-blade.md): monólito Laravel com telas em Blade.
- 2019-04-02 — [ADR-002](ADR-002-hospedagem-em-vps-unica.md): produção em uma VPS única (superseded by ADR-010).
- 2019-04-02 — [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md): um schema por clínica (superseded by ADR-014).
- 2019-06-03 — [ADR-004](ADR-004-lembretes-por-email-em-comando-agendado.md): lembretes por e-mail num comando agendado (superseded by ADR-005; amended by ADR-006).

### 2020

- 2020-02-12 — [ADR-005](ADR-005-fila-redis-com-worker-para-lembretes.md): fila no Redis com worker para os lembretes.
- 2020-03-10 — [ADR-006](ADR-006-lembretes-por-sms-via-twilio.md): lembretes por SMS pelo Twilio (amended by ADR-015).
- 2020-03-10 — [ADR-007](ADR-007-interface-canal-lembrete.md): interface `CanalLembrete` (amended by ADR-015).

### 2021

- 2021-02-17 — [ADR-008](ADR-008-api-rest-versionada-na-url.md): API REST com a versão na URL.
- 2021-02-17 — [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md): autenticação da API com Sanctum.
- 2021-06-07 — [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md): migração da produção para a AWS.
- 2021-08-10 — [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md): anexos no S3 com URL pré-assinada.
- 2021-08-10 — [ADR-012](ADR-012-sessoes-no-redis.md): sessões do painel no Redis.

### 2022

- 2022-05-03 — [ADR-013](ADR-013-criptografia-de-campo-e-cpf-hash.md): criptografia de campo e hash do CPF.
- 2022-05-20 — [ADR-014](ADR-014-schema-unico-com-tenant-id.md): schema único com tenant_id.

### 2023

- 2023-09-12 — [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md): WhatsApp como canal principal, com fallback para SMS.
- 2023-12-05 — [ADR-016](ADR-016-remocao-do-canal-de-email.md): remoção do canal de e-mail.

## Relações entre as ADRs

Cada seta sai da ADR que declara a relação nos seus metadados e aponta para a ADR citada; o rótulo é o termo usado nos metadados. As contrapartes (`superseded by`, `amended by`) não ganham seta própria. ADR-015 tem duas relações com ADR-007 (`amends` e `depends on`), por isso há duas setas entre esse par. Os nós tracejados são as ADRs com status Superseded.

```mermaid
flowchart LR
    A001["ADR-001 Monólito Laravel com Blade"]
    A002["ADR-002 VPS única"]
    A003["ADR-003 Schema por clínica"]
    A004["ADR-004 Lembretes por e-mail no cron"]
    A005["ADR-005 Fila Redis com worker"]
    A006["ADR-006 SMS via Twilio"]
    A007["ADR-007 Interface CanalLembrete"]
    A008["ADR-008 API REST /api/v1"]
    A009["ADR-009 Sanctum na API"]
    A010["ADR-010 Migração para a AWS"]
    A011["ADR-011 Anexos no S3"]
    A012["ADR-012 Sessões no Redis"]
    A013["ADR-013 Criptografia de campo e hash do CPF"]
    A014["ADR-014 Schema único com tenant_id"]
    A015["ADR-015 WhatsApp com fallback SMS"]
    A016["ADR-016 Remoção do canal de e-mail"]

    A005 -->|"supersedes"| A004
    A006 -->|"amends"| A004
    A007 -->|"relates to"| A006
    A008 -->|"relates to"| A001
    A009 -->|"relates to"| A008
    A010 -->|"supersedes"| A002
    A011 -->|"depends on"| A010
    A012 -->|"depends on"| A010
    A014 -->|"supersedes"| A003
    A014 -->|"depends on"| A013
    A015 -->|"amends"| A006
    A015 -->|"amends"| A007
    A015 -->|"depends on"| A007
    A016 -->|"relates to"| A004

    classDef superseded fill:#eeeeee,stroke:#888888,stroke-dasharray:5 5,color:#555555
    class A002,A003,A004 superseded
```

## Candidatos avaliados que não viraram ADR

Uma decisão vira ADR quando passa nos três Es: é **estrutural** (muda a estrutura do sistema, como componentes, dados, integrações ou infraestrutura, e não só um parâmetro, uma ferramenta de trabalho ou um bug), é **evidente** (existe registro, num commit ou num rastro, de que a escolha foi feita; o que as fontes não dizem sobre motivo, alternativas ou decisores fica como Needs Input na ADR) e é **estável** (passou a valer e continuou valendo, em vez de ficar num teste revertido ou num plano que não chegou ao código). Os candidatos abaixo foram avaliados e ficaram de fora; cada item traz a evidência e o E que falha.

- **Busca de pacientes com Laravel Scout e Meilisearch.** `a08461f` (2023-05-16) acrescenta o Scout ao `composer.json`, `0494bd3` sobe o Meilisearch no `docker-compose.yml` e `8629f57` (2023-05-18) indexa os pacientes no Meilisearch; `a9de541`, `307e564` e `c99efbb` (2023-06-06) revertem os três commits da prova de conceito. Falha no E de estável: em `contexto/slack/geral.md` o teste é aberto em 2023-05-09 como "teste. duas semanas e a gente decide" e encerrado em 2023-06-06 com "não compensou" e "pode reverter".
- **Troca do php-cs-fixer pelo Pint.** `d179407` (2023-01-10) troca a dependência de desenvolvimento do `composer.json` e cria o `pint.json`; `97ab0bf` (2023-01-10) reformata 120 arquivos. Falha no E de estrutural: o primeiro diff troca a ferramenta de formatação, que fica entre as dependências de desenvolvimento, e o segundo é descrito em `contexto/slack/geral.md` (2023-01-10) como "um commit grande só de formatação".
- **Ajuste de timeout, tentativas e backoff do job de lembrete.** `83763e2` (2024-03-12) muda o timeout, as tentativas e o backoff em `app/Jobs/EnviarLembreteAgendamento.php` e os parâmetros do worker no `docker-compose.yml`. Falha no E de estrutural: o diff só mexe em parâmetros (timeout, tentativas, backoff) do job e do worker, componentes que já existiam desde a [ADR-005](ADR-005-fila-redis-com-worker-para-lembretes.md), onde o ajuste aparece como consequência (conversa em `contexto/slack/arquitetura.md`, 2024-03-12).
- **Correção do fuso dos lembretes.** `81c9949` (2022-11-08, "fix: lembretes saindo 3h adiantados") altera `app/Console/Commands/EnfileirarLembretes.php` e cria `tests/Feature/Lembretes/EnfileirarLembretesTest.php`. Falha no E de estrutural: em `contexto/slack/geral.md` (2022-11-08) a mudança é descrita como "hotfix" de lembretes que saíam adiantados: o comando passou a calcular o "agora" em PHP no fuso de cada clínica, e o diff fica nesse comando e no seu teste.
- **Scheduler em contêiner próprio.** `d93c79b` (2021-06-15) acrescenta ao `docker-compose.yml` o serviço scheduler, que roda o schedule:work do Laravel; o diff não toca outro arquivo. Falha no E de estrutural: o agendador do Laravel já disparava os comandos desde 2019, pelo crontab da VPS que rodava o schedule:run a cada minuto (criado em `48fa4b5`, apagado em `cad4e26` junto com o deploy da VPS), e a agenda dos comandos continua em `app/Console/Kernel.php`. O commit troca só o processo que aciona o agendador, dentro da ida para a AWS registrada na [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md).
- **Log em stderr.** `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer") troca o canal de log de daily para stderr no `.env.example`. Falha no E de estrutural: a troca muda apenas o destino da saída de log do processo (de arquivo diário para stderr); a aplicação não passa a depender de outro componente nem muda o lugar onde ficam dados que ela mesma lê, diferente da sessão no Redis da [ADR-012](ADR-012-sessoes-no-redis.md). O commit faz parte da ida para a AWS registrada na [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md).
- **Upgrade para Laravel 10 e PHP 8.2, com o composer.lock versionado.** `40d1dc9` (2023-07-11) atualiza o framework, tira o lock do `.gitignore` e adiciona o `composer.lock`. Falha no E de estrutural: em `contexto/slack/arquitetura.md` (2023-07-05) a pergunta "a api não mudou nada pra fora, né?" recebe a resposta "nada, só dependência", e o framework continua o da [ADR-001](ADR-001-monolito-laravel-com-blade.md).
- **Regras de processo do time: nome de branch, não fazer deploy na sexta e congelamento de fim de ano.** `contexto/slack/arquitetura.md` (2021-07-14: "feat/ e fix/"; 2020-02-14: "sexta 15h30? nem pensar") e `contexto/slack/geral.md` (2024-12-13: "congelamento de deploy de 20/12 a 6/1"). Falha no E de estrutural: as três mensagens tratam de como o time trabalha (nome de branch e calendário de deploy), não de componentes, dados ou infraestrutura do sistema.
- **API GraphQL e microsserviço de agenda.** `docs/ARQUITETURA.md`, l.69-70, criado em `fd9a487` (2019-06-14), lista os dois em "Próximos passos". Falha no E de estável: o plano não chegou ao código; a API da main é REST com prefixo v1 em `routes/api.php` ([ADR-008](ADR-008-api-rest-versionada-na-url.md)), nenhum arquivo fora de `docs/` menciona GraphQL e a agenda continua no monólito, em `app/Agenda/Disponibilidade.php`.

PostgreSQL (`c5c258b`) e Sentry (`2bc64ae`) passam nos três Es, mas não têm ADR própria porque o conjunto já tem 16 ADRs, o máximo do intervalo de 8 a 16. O PostgreSQL aparece no contexto das ADRs; o Sentry aparece de passagem na seção Decisão das ADR-010 e ADR-014; os dois aparecem no HLD e nos diagramas C4.
