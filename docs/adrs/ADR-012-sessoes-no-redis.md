# ADR-012: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), na conversa do canal #arquitetura; implementação de Thiago Fonseca
- **Relações:**
  - depends on [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md)

## Contexto

Em 2019, o login da equipe da clínica usava a sessão padrão do Laravel, em arquivo, no diretório storage/framework/sessions (`docs/ARQUITETURA.md`, l.59).

No mesmo dia em que a segunda instância da aplicação atrás do balanceador fez anexos darem 404 (ADR-011), Thiago Fonseca ligou o caso a "outra reclamação de hoje: gente sendo deslogada do nada" (`contexto/slack/arquitetura.md`, `[2021-08-10 10:46]`). Juliana Prado explicou: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão" (`[2021-08-10 10:47]`). A produção voltou a uma instância até a correção (`[2021-08-10 10:50]` e `[2021-08-10 10:51]`).

## Opções consideradas

1. **Sessão no Redis que já rodava no ElastiCache, usando a conexão existente** (escolhida; `[2021-08-10 11:06]` e `[2021-08-10 11:13]`).

**Needs Input:** quais outros lugares para a sessão foram avaliados, se algum, e por que foram descartados. A conversa registra só a decisão. Quem poderia responder: Rafael Lima ou Thiago Fonseca.

## Decisão

"e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael Lima, `[2021-08-10 11:06]` e `[2021-08-10 11:13]`).

A implementação é `4e96d46` (2021-08-17, Thiago Fonseca), "sessões no redis": `SESSION_DRIVER=redis` no `.env.example` e `redis` como padrão do driver em `config/session.php`. O mesmo commit também troca o cache de `file` para `redis` (`CACHE_DRIVER` no `.env.example` e padrão em `config/cache.php`), o que a conversa não menciona.

No código atual, `config/session.php` continua com `redis` como driver padrão e o `.env.example` com `SESSION_DRIVER=redis`. Em abril de 2022, o postmortem do deploy travado registra o ElastiCache como Redis "para fila e sessões" (`docs/postmortems/2022-04-12-deploy-travado.md`, l.30).

## Consequências

### Positivas

- Em 2021-08-18, com a sessão no Redis e os anexos no S3, a produção voltou a ter duas instâncias no balanceador: "anexos copiados (uns 41 mil arquivos), sessão no redis, duas instâncias de volta no balanceador" (Thiago Fonseca, `[2021-08-18 08:50]`).

### Negativas

**Needs Input:** as fontes não registram custo, problema ou concessão atribuídos à sessão no Redis. Quem poderia responder: Thiago Fonseca.

## Evidências

- `contexto/slack/arquitetura.md` `[2021-08-10 10:46]` a `[2021-08-10 11:13]`: usuários deslogados, explicação e decisão; `[2021-08-18 08:50]`: sessão no Redis e duas instâncias de volta.
- `docs/ARQUITETURA.md`, l.59: sessão em arquivo em 2019.
- `docs/postmortems/2022-04-12-deploy-travado.md`, l.30: ElastiCache para fila e sessões em abril de 2022.
- `4e96d46` (2021-08-17, Thiago Fonseca): "sessões no redis".
- `config/session.php`, `config/cache.php`, `.env.example`: estado atual.
