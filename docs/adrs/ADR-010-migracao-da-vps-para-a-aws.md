# ADR-010: Migração da produção da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Rafael Lima (CTO), que anunciou a migração concluída e fez o commit de preparação para o balanceador; as fontes não registram a discussão nem quem mais participou
- **Relações:**
  - supersedes [ADR-002](ADR-002-hospedagem-em-vps-unica.md)

## Contexto

Desde 2019 a produção rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, e o deploy era o script `scripts/deploy.sh` (ADR-002). A primeira marca da mudança no repositório é `69b2887` (2021-05-11, Rafael Lima), "configuração para rodar atrás do load balancer". A migração aparece nas conversas já concluída: "e pra registrar aqui: a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (Rafael Lima, `contexto/slack/arquitetura.md`, `[2021-06-07 09:35]`). Na mesma manhã, o CTO apresentou ao canal Thiago Fonseca, que "começou hoje e vai cuidar de infra" (`[2021-06-07 09:30]`).

**Needs Input:** por que a produção saiu da VPS e foi para a AWS. Nenhuma fonte registra o motivo nem a discussão anterior ao anúncio; a nota que acompanha o material avisa que muita conversa aconteceu em call, em DM ou em ferramentas canceladas, e que há decisões que aparecem só depois de tomadas (`contexto/LEIA-ME.md`). Quem poderia responder: Rafael Lima, que anunciou a migração e já não está na empresa.

## Opções consideradas

1. **AWS com banco gerenciado (RDS), Redis gerenciado (ElastiCache), aplicação e worker** (escolhida; `[2021-06-07 09:35]`).

**Needs Input:** quais outros destinos foram avaliados, se algum, inclusive continuar na VPS, e por que foram descartados. Nenhuma fonte registra alternativa. Quem poderia responder: Rafael Lima.

## Decisão

A produção passou a rodar na AWS, com RDS, ElastiCache, aplicação e worker, e a VPS seria desligada no dia 30 (`[2021-06-07 09:35]`).

O que mudou no repositório em torno da migração:

- `69b2887` (2021-05-11, Rafael Lima): em `app/Http/Middleware/TrustProxies.php`, a aplicação passa a confiar em qualquer proxy (`$proxies = '*'`); no `.env.example`, o log passa de `daily` para `stderr`.
- `cad4e26` (2021-06-08, Thiago Fonseca), "remove script de deploy da vps": apaga `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`, e tira do `README.md` a seção de deploy, que pedia acesso SSH à VPS.
- `d93c79b` (2021-06-15, Thiago Fonseca), "scheduler em contêiner próprio": acrescenta ao `docker-compose.yml` o serviço `scheduler`, que roda `php artisan schedule:work`.
- `3f8c39d` (2021-06-22, Thiago Fonseca), "rota de health check": cria `GET /health`, que responde `{"status":"ok"}`, com o teste `tests/Feature/HealthTest.php`.

Em abril de 2022, o postmortem do deploy travado descreve a produção assim: PostgreSQL gerenciado na AWS (RDS), uma instância; duas instâncias da aplicação atrás de um balanceador; um contêiner de worker; Redis gerenciado (ElastiCache) para fila e sessões; Sentry; e deploy feito pela pipeline, que atualiza o código nas duas instâncias, roda as migrations das clínicas e reinicia o worker (`docs/postmortems/2022-04-12-deploy-travado.md`, l.25-32).

No código atual, o `.env.example` continua com `LOG_CHANNEL=stderr`, a rota `/health` continua em `routes/web.php` e o serviço `scheduler` continua no `docker-compose.yml`. Em `app/Http/Middleware/TrustProxies.php`, a linha `$proxies = '*'` voltou a `protected $proxies;` no commit de upgrade para o Laravel 10 (`40d1dc9`, 2023-07-11).

## Consequências

### Positivas

**Needs Input:** as fontes não registram o que se esperava ganhar com a migração nem uma avaliação posterior dela. Quem poderia responder: Rafael Lima.

### Negativas

**Needs Input:** as fontes não registram custo, problema ou concessão atribuídos à migração. Em 2022, a ata da reunião de multi-tenancy menciona que "o limite de conexões do RDS já é uma preocupação hoje" (`contexto/atas/2022-05-20-reuniao-tenancy.md`, l.33), sem ligar esse ponto à decisão de migrar. Quem poderia responder: Rafael Lima, ou Thiago Fonseca, que assumiu a infraestrutura no dia do anúncio.

## Evidências

- `contexto/slack/arquitetura.md` `[2021-06-07 09:30]` e `[2021-06-07 09:35]`: chegada de Thiago Fonseca para cuidar de infra e anúncio do fim da migração.
- `docs/postmortems/2022-04-12-deploy-travado.md`, l.25-32: infraestrutura de produção em abril de 2022.
- `contexto/atas/2022-05-20-reuniao-tenancy.md`, l.33: limite de conexões do RDS como preocupação em 2022.
- `contexto/LEIA-ME.md`: o material está incompleto e há decisões que aparecem só depois de tomadas.
- `69b2887` (2021-05-11, Rafael Lima): "configuração para rodar atrás do load balancer".
- `cad4e26` (2021-06-08, Thiago Fonseca): "remove script de deploy da vps".
- `d93c79b` (2021-06-15, Thiago Fonseca): "scheduler em contêiner próprio".
- `3f8c39d` (2021-06-22, Thiago Fonseca): "rota de health check".
- `40d1dc9` (2023-07-11, Rafael Lima): "upgrade para laravel 10 e php 8.2"; reverte a linha de `$proxies` em `app/Http/Middleware/TrustProxies.php`.
- `.env.example`, `routes/web.php`, `docker-compose.yml`: estado atual.
