# Decisões de arquitetura do Horalis

Este diretório reúne as ADRs (Architecture Decision Records) do Horalis, reconstruídas a partir do código, do histórico do git e dos rastros em `contexto/`. Cada ADR traz contexto, opções consideradas, decisão, consequências e as evidências que a sustentam.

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
