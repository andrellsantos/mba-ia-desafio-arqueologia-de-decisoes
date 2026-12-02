# HLD da Horalis (estado atual)

Este documento descreve a Horalis como ela está no HEAD da `main`, conferida no código, na configuração e no `docker-compose.yml`. A produção roda na AWS, mas a infraestrutura de produção não está no repositório. O que se sabe dela vem dos rastros (`contexto/` e `docs/postmortems/`), e cada fato desse tipo aparece com a fonte ao lado. Quando uma escolha descrita aqui tem ADR vigente, o texto aponta para ela em `docs/adrs/`.

## Objetivo técnico

A Horalis é um sistema de agendamento de consultas para clínicas. Várias clínicas usam a mesma instalação. Tecnicamente, o sistema precisa:

- dar à equipe da clínica um painel web para a agenda, os agendamentos, os pacientes (com anexos), os profissionais e a lista de espera;
- expor uma API para o app do paciente consultar horários livres, marcar, listar e cancelar consultas;
- enviar um lembrete ao paciente antes da consulta (antecedência de 24 h, `config/lembretes.php`), por WhatsApp, com SMS como alternativa;
- manter os dados de cada clínica separados das outras no mesmo banco;
- guardar CPF e notas clínicas cifrados campo a campo e, ainda assim, permitir a busca de paciente por CPF.

A base é um monólito em PHP 8.2 com Laravel 10 e telas em Blade ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)). Entre as dependências de produção do `composer.json` estão laravel/framework ^10.10, laravel/sanctum ^3.3, league/flysystem-aws-s3-v3 ^3.0, predis/predis ^2.2 e sentry/sentry-laravel ^4.1. A imagem da aplicação parte de `php:8.2.34-fpm-bookworm` (`docker/Dockerfile`).

## Arquitetura geral

O mesmo código roda em três papéis: a aplicação web (PHP-FPM atrás do nginx), o worker da fila e o scheduler. No `docker-compose.yml`, os três usam a mesma imagem, construída a partir de `docker/Dockerfile`, e o mesmo arquivo .env, montado só para leitura. Em volta deles há três serviços de dados: PostgreSQL, Redis e um armazenamento de objetos compatível com S3.

### Pessoas e sistemas externos

- **Equipe da clínica**: usuários da tabela `users`, cada um com um `papel` (`admin`, `recepcao` ou `profissional`, constantes em `app/Models/User.php`). No HEAD, todos usam o mesmo painel: as rotas do painel exigem só login e clínica identificada (`routes/web.php`), e nenhuma rota confere o papel.
- **Paciente**: usa o app e recebe os lembretes no celular.
- **App do paciente**: aplicativo mobile, fora deste repositório, que consome a API `/api/v1` ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md)).
- **WhatsApp Cloud API (Meta)**: canal principal dos lembretes (`app/Lembretes/Canais/WhatsAppCloud.php`).
- **Twilio**: canal de SMS dos lembretes (`app/Lembretes/Canais/SmsTwilio.php`).
- **Sentry**: recebe as exceções da aplicação (`app/Exceptions/Handler.php`, `config/sentry.php`); em produção, "Sentry para erros" (`docs/postmortems/2022-04-12-deploy-travado.md`, l.31).

### Containers: produção e desenvolvimento

A produção passou a rodar na AWS em 2021 ([ADR-010](adrs/ADR-010-migracao-da-vps-para-a-aws.md)). A tabela põe lado a lado o que os rastros dizem da produção e o serviço equivalente do ambiente de desenvolvimento.

| Container | Produção (AWS, segundo os rastros) | Desenvolvimento (`docker-compose.yml`) |
| --- | --- | --- |
| Balanceador | Balanceador na frente das instâncias da aplicação (`docs/postmortems/2022-04-12-deploy-travado.md`, l.28; `contexto/slack/arquitetura.md`, `[2021-08-10 09:12]`). No HEAD, `app/Http/Middleware/TrustProxies.php` lista os cabeçalhos `X-Forwarded-*`, mas não confia em nenhum proxy (`$proxies` nulo): a configuração `$proxies = '*'` de `69b2887` foi revertida em `40d1dc9` (2023-07-11), e os cabeçalhos `X-Forwarded-*` são ignorados ([ADR-010](adrs/ADR-010-migracao-da-vps-para-a-aws.md)) | Não há. O nginx publica a porta 8080 |
| nginx | Os rastros falam em "instâncias da aplicação Laravel" sem descrever o servidor web | Serviço `nginx` (`nginx:1.27.5-alpine`), com `docker/nginx/default.conf`: serve `public/`, aceita corpo de até 20 MB e encaminha os scripts PHP por FastCGI para `app:9000` |
| Aplicação PHP-FPM | Duas instâncias atrás do balanceador no registro mais recente (postmortem de abril de 2022, l.28; `contexto/slack/arquitetura.md`, `[2021-08-18 08:50]`). As fontes não registram o número atual | Serviço `app`: PHP-FPM com o painel e a API. Ao subir, roda as migrations e o seed (`docker/entrypoint.sh`) |
| Worker | "Um contêiner de worker para as filas" (postmortem, l.29) | Serviço `worker`: `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` ([ADR-005](adrs/ADR-005-fila-redis-com-worker-para-lembretes.md)) |
| Scheduler | As fontes não registram onde ele roda em produção | Serviço `scheduler`: `php artisan schedule:work`, que executa a agenda de `app/Console/Kernel.php` |
| PostgreSQL | RDS, uma instância (postmortem, l.27; `contexto/slack/arquitetura.md`, `[2021-06-07 09:35]`) | Serviço `postgres` (`postgres:16.15-alpine`), banco `horalis` |
| Redis | ElastiCache, para fila e sessões (postmortem, l.30) | Serviço `redis` (`redis:7.2.16-alpine`) |
| S3 | Bucket com bloqueio de acesso público e criptografia, e uma role da aplicação com permissão de put e get nele (`contexto/slack/arquitetura.md`, `[2021-08-10 11:08]` e `[2021-08-12 10:15]`) | Serviço `s3` (`adobe/s3mock:4.7.0`), que cria o bucket `horalis-anexos` ao subir |

O estado que precisa ser visto por todas as instâncias fica fora delas: os anexos no S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)) e as sessões do painel no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)).

## Componentes

Componentes do container da aplicação, agrupados por responsabilidade. Os mesmos arquivos rodam no worker e no scheduler.

| Componente | Arquivos | O que faz | ADR |
| --- | --- | --- | --- |
| Painel web | `app/Http/Controllers/AgendaController.php`, `app/Http/Controllers/AgendamentoController.php`, `app/Http/Controllers/AnexoController.php`, `app/Http/Controllers/PacienteController.php`, `app/Http/Controllers/ProfissionalController.php`, `app/Http/Controllers/ListaEsperaController.php`, `app/Http/Controllers/Auth/LoginController.php`; telas em `resources/views/` | Agenda do dia, criação de agendamento, troca de status, upload e download de anexos, cadastro e busca de pacientes (inclusive por CPF), listas de profissionais e da lista de espera | [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md) |
| API v1 | `app/Http/Controllers/Api/V1/AuthController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`; `app/Http/Resources/AgendamentoResource.php` | Emissão de token, horários livres, agendamentos do paciente (listar, marcar, remarcar e cancelar) | [ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md) |
| Autenticação | `config/auth.php`, `config/session.php`, `config/sanctum.php`; `app/Models/Paciente.php` (`HasApiTokens`) | Painel: guard de sessão `web` sobre `users`, com a sessão no Redis. API: token Sanctum do `Paciente`, criado a cada login com o nome do dispositivo informado (ou `app`); os tokens anteriores não são revogados | [ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md) |
| Multi-tenancy | `app/Http/Middleware/IdentificarTenant.php` (alias `tenant` em `app/Http/Kernel.php`), `app/Tenancy/TenantContext.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/BelongsToTenant.php` | O middleware pega a clínica do usuário autenticado e a guarda no `TenantContext` (singleton). O escopo global acrescenta `where tenant_id = ?` às consultas dos models enquanto há clínica no contexto, e o trait preenche o `tenant_id` ao criar registros | [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md) |
| Agenda | `app/Agenda/Disponibilidade.php`, `config/feriados.php` | Calcula os horários livres de um profissional a partir das faixas de disponibilidade, dos agendamentos não cancelados, dos bloqueios e dos feriados, e detecta conflito de horário | — |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php` (disco `s3`) | Grava o arquivo no bucket com a chave `tenants/<clínica>/agendamentos/<agendamento>/<uuid>.<extensão>` e gera a URL temporária de download, válida por 10 minutos | [ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md) |
| Criptografia de campo | Casts `encrypted` em `app/Models/Paciente.php` (`cpf`) e `app/Models/Agendamento.php` (`notas_clinicas`); `app/Criptografia/HashCpf.php`; comando `pacientes:criptografar` (`app/Console/Commands/CriptografarDadosPacientes.php`) | Cifra CPF e notas clínicas com a chave da aplicação; grava `cpf_hash` (HMAC-SHA256 dos dígitos com `CPF_HASH_KEY`) para buscar e checar duplicidade por CPF; o comando cifra registros gravados antes da criptografia | [ADR-013](adrs/ADR-013-criptografia-de-campo-e-cpf-hash.md) |
| Eventos de status | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`, `app/Providers/EventServiceProvider.php` | `Agendamento::alterarStatus` dispara o evento. Os listeners rodam no mesmo processo (não implementam `ShouldQueue`): um registra a mudança no log; o outro, quando o status é `cancelado`, preenche `avisado_em` nas entradas da lista de espera da mesma clínica e da mesma data, do mesmo profissional ou sem profissional, e escreve no log. Nenhum dos dois envia mensagem ao paciente | — |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php` (`lembretes:enfileirar`), `app/Console/Kernel.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` (`CanalLembrete`, `FabricaDeCanais`, `CanalComFallback`, `Telefone`), `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Canais/LogCanal.php`, `config/lembretes.php` | O comando agendado põe na fila os lembretes das próximas 24 h; o job monta a mensagem e chama a cadeia de canais (WhatsApp, depois SMS). Com o driver `log` (padrão no `.env.example`), o canal só escreve a mensagem no log | [ADR-005](adrs/ADR-005-fila-redis-com-worker-para-lembretes.md), [ADR-006](adrs/ADR-006-lembretes-por-sms-via-twilio.md), [ADR-007](adrs/ADR-007-interface-canal-lembrete.md), [ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md), [ADR-016](adrs/ADR-016-remocao-do-canal-de-email.md) |
| Relatório de faltas | `app/Console/Commands/RelatorioFaltas.php` (`relatorios:faltas {clinica} --mes=`) | Taxa de faltas por profissional no mês, para uma clínica, no terminal | — |
| Rastreamento de erros | `app/Exceptions/Handler.php`, `config/sentry.php` | As exceções reportadas pelo handler vão para o Sentry (`Integration::captureUnhandledException`), com o DSN de `SENTRY_LARAVEL_DSN` | — |
| Models | `app/Models/` (`Tenant`, `User`, `Paciente`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Agendamento`, `Anexo`, `ListaEspera`) | Eloquent sobre o PostgreSQL; todos, menos `Tenant`, usam `BelongsToTenant` | [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md) |

## Fluxo de requisição

### Painel web (sessão)

1. O navegador chega ao balanceador (em produção) e ao servidor web da instância (o nginx, na configuração do repositório), que repassa a requisição ao PHP-FPM por FastCGI.
2. O grupo de middleware `web` (`app/Http/Kernel.php`) decifra os cookies, carrega a sessão do Redis e confere o token CSRF.
3. `POST /login` autentica com `Auth::attempt` no guard `web` (tabela `users`) e regenera a sessão (`app/Http/Controllers/Auth/LoginController.php`).
4. Nas demais rotas, `auth` exige usuário logado (sem login, redireciona para `/login`) e `tenant` (`IdentificarTenant`) busca a clínica pelo `tenant_id` do usuário: usuário sem clínica recebe 403. Com a clínica no `TenantContext`, o `TenantScope` filtra as consultas do controller por `tenant_id`.
5. O controller responde com uma tela Blade ou um redirecionamento.

Anexos: `POST /agendamentos/{id}/anexos` aceita PDF, JPG, PNG ou TXT de até 10 MB (`app/Http/Controllers/AnexoController.php`). O `ArmazenamentoAnexos` grava o arquivo no S3 e cria a linha em `anexos`. `GET /anexos/{id}` não devolve o arquivo: redireciona o navegador para uma URL pré-assinada do S3, válida por 10 minutos. Quando `AWS_PUBLIC_ENDPOINT` está definido, a URL é montada com esse endereço (`app/Anexos/ArmazenamentoAnexos.php`).

### API do app do paciente (token)

1. O app chama `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug da clínica) e `dispositivo` (opcional). O `AuthController` põe a clínica do slug no contexto, procura o paciente por e-mail dentro dela, confere a senha e devolve `201` com um token Sanctum do tipo `Bearer`. Credenciais inválidas dão `422`.
2. Nas demais rotas, o app envia `Authorization: Bearer <token>`. O grupo `api` limita a 60 requisições por minuto por usuário ou IP (`app/Providers/RouteServiceProvider.php`). `auth:sanctum` resolve o `Paciente` dono do token, e o middleware `tenant` usa o `tenant_id` desse paciente.
3. `GET /api/v1/horarios` calcula os horários livres com `Disponibilidade`. `POST /api/v1/agendamentos` abre uma transação, trava a linha do profissional (`lockForUpdate`), devolve `409` se o horário acabou de ser ocupado e `422` se o horário está fora da agenda, e cria o agendamento (`201`). Com `reagendar_de`, o agendamento anterior do paciente é cancelado na mesma transação. `DELETE /api/v1/agendamentos/{id}` cancela (`204`).

### Lembretes (scheduler, fila e worker)

1. O scheduler (`schedule:work`) roda `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping` (`app/Console/Kernel.php`).
2. O comando percorre as clínicas e, no fuso de cada uma, seleciona os agendamentos `agendado` ou `confirmado` sem `lembrete_enviado_em` que começam nas próximas 24 h. Para cada um, grava no cache do Redis a chave `lembretes:enfileirado:<id>` por 1 hora (`Cache::add`) e só despacha o job se a chave ainda não existia.
3. O job `EnviarLembreteAgendamento` vai para a fila `notificacoes` no Redis. Ele leva só o `agendamentoId` e tem `tries = 3`, `timeout = 30` s e `backoff` de 30, 120 e 300 s.
4. O worker executa o job. O job carrega o agendamento pelo id; no worker nenhum middleware põe clínica no `TenantContext`, então essa consulta não recebe o filtro do `TenantScope`. Se o agendamento não existe, não está ativo ou já teve lembrete, o job termina sem enviar.
5. O `CanalLembrete` injetado é a cadeia montada pela `FabricaDeCanais` a partir de `config/lembretes.php` (`'canais' => ['whatsapp', 'sms']`): um `CanalComFallback` ([ADR-007](adrs/ADR-007-interface-canal-lembrete.md), [ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)).
6. A cadeia tenta os canais na ordem. Um canal que não aceita o paciente é pulado: o WhatsApp exige `aceita_whatsapp` verdadeiro e telefone; o SMS exige telefone. Um canal que lança erro é registrado no log e a cadeia passa ao próximo. Portanto o SMS pelo Twilio ([ADR-006](adrs/ADR-006-lembretes-por-sms-via-twilio.md)) é usado quando o WhatsApp falha ou quando o paciente não aceita WhatsApp. Cada chamada HTTP aos provedores tem timeout de 10 s.
7. Se algum canal envia, o job grava `lembrete_enviado_em`. Se nenhum envia, a cadeia lança `FalhaNoEnvioDoLembrete`, o job é tentado de novo conforme o `backoff` e, depois da terceira tentativa, vai para a tabela `failed_jobs`.

Os canais configurados são WhatsApp e SMS; o canal de e-mail foi removido ([ADR-016](adrs/ADR-016-remocao-do-canal-de-email.md)).

### Mudança de status

`PATCH /agendamentos/{id}/status` no painel, o cancelamento pela API e a remarcação passam por `Agendamento::alterarStatus`, que salva o novo status e dispara `AgendamentoStatusAlterado`. Os listeners rodam dentro da mesma requisição (ver Componentes).

## Modelo de dados

O banco é PostgreSQL (`DB_CONNECTION=pgsql` no `.env.example`, conexão padrão `pgsql` em `config/database.php`). Todas as clínicas ficam no mesmo schema, e as tabelas de dados da clínica têm a coluna `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). A coluna foi acrescentada às sete tabelas originais pela migration `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, como chave estrangeira para `tenants`, com índice.

| Tabela | Conteúdo principal | `tenant_id` |
| --- | --- | --- |
| `tenants` | A clínica: `nome`, `slug` (único) e `timezone` (padrão America/Sao_Paulo) | é a própria clínica |
| `users` | Equipe da clínica: `name`, `email` (único), `password`, `papel` (padrão `recepcao`) | sim, com índice e sem chave estrangeira |
| `profissionais` | `nome`, `especialidade`, `registro`, `email`, `ativo` | sim |
| `servicos` | `nome`, `duracao_minutos` (padrão 30) | sim |
| `disponibilidades` | Faixas semanais de atendimento: `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | sim |
| `bloqueios` | Dias sem atendimento: `data`, `data_fim`, `motivo`; `profissional_id` nulo vale para a clínica toda | sim |
| `pacientes` | `nome`, `cpf` (cifrado, tipo `text`), `cpf_hash` (64 caracteres, com índice), `telefone`, `email` (único por clínica), `data_nascimento`, `senha` (hash, para o app), `aceita_whatsapp` (padrão falso) | sim |
| `agendamentos` | `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` (cifrado), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` | sim |
| `anexos` | `agendamento_id`, `caminho` (chave do objeto no bucket), `nome_original`, `tipo`, `tamanho` | sim |
| `lista_espera` | `paciente_id`, `profissional_id` e `servico_id` (opcionais), `data_desejada`, `observacao`, `avisado_em` | sim, obrigatório desde a criação da tabela |
| `personal_access_tokens` | Tokens Sanctum, ligados ao dono por `tokenable_type`/`tokenable_id` (o `Paciente`), com `expires_at` | não |
| `failed_jobs` | Jobs que esgotaram as tentativas | não |
| `password_resets` | Tabela padrão do Laravel | não |

Criptografia ([ADR-013](adrs/ADR-013-criptografia-de-campo-e-cpf-hash.md)): `pacientes.cpf` e `agendamentos.notas_clinicas` usam o cast `encrypted` do Laravel, cifrado com a chave da aplicação (`APP_KEY`). Como o valor cifrado não serve para busca, `pacientes.cpf_hash` guarda o HMAC-SHA256 dos dígitos do CPF com a chave `CPF_HASH_KEY` (`config/app.php`). O model recalcula o hash quando o CPF muda, e o painel usa esse campo na busca por CPF e na checagem de paciente duplicado (`app/Http/Controllers/PacienteController.php`).

Dados fora do PostgreSQL:

- **Redis**: filas `notificacoes` e `default` e sessões na conexão `default`; cache na conexão `cache`, que usa outro banco lógico do mesmo servidor (`config/database.php`, `config/cache.php`, `config/session.php`). A chave `lembretes:enfileirado:<id>`, que evita enfileirar o mesmo lembrete duas vezes em 1 hora, fica no cache.
- **S3**: o conteúdo dos anexos, no bucket de `AWS_BUCKET` (`horalis-anexos` no `.env.example`), com a chave `tenants/<clínica>/agendamentos/<agendamento>/<uuid>.<extensão>`. A tabela `anexos` guarda só os metadados e a chave.

## Interfaces públicas

### Painel web (`routes/web.php`)

| Método | Caminho | Acesso | Descrição |
| --- | --- | --- | --- |
| GET | `/health` | público | Health check: responde `{"status":"ok"}` |
| GET, POST | `/login` | visitante | Formulário e envio do login |
| POST | `/logout` | logado | Encerra a sessão |
| GET | `/` | logado + clínica | Redireciona para `/agenda` |
| GET | `/agenda` | logado + clínica | Agenda do dia, com filtro por profissional |
| GET | `/agendamentos/novo` | logado + clínica | Formulário de agendamento |
| POST | `/agendamentos` | logado + clínica | Cria agendamento |
| PATCH | `/agendamentos/{id}/status` | logado + clínica | Troca o status |
| POST | `/agendamentos/{id}/anexos` | logado + clínica | Envia anexo |
| GET | `/anexos/{id}` | logado + clínica | Redireciona para a URL temporária do anexo no S3 |
| GET | `/pacientes` | logado + clínica | Lista e busca por nome |
| GET | `/pacientes/busca` | logado + clínica | Busca por CPF (via `cpf_hash`) |
| GET | `/pacientes/{id}` | logado + clínica | Ficha do paciente com agendamentos e anexos |
| POST | `/pacientes` | logado + clínica | Cadastra paciente |
| GET | `/profissionais` | logado + clínica | Profissionais e disponibilidades |
| GET | `/lista-espera` | logado + clínica | Entradas da lista de espera |

"Logado + clínica" é a combinação dos middlewares `auth` e `tenant`. Nenhuma rota exige um papel específico.

### API REST v1 (`routes/api.php`, prefixo `/api/v1`)

A versão fica na URL ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md)), e a autenticação é por token Sanctum ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)). As respostas são JSON.

| Método | Caminho | Acesso | Entrada | Resposta |
| --- | --- | --- | --- | --- |
| POST | `/api/v1/auth/token` | público | `email`, `senha`, `clinica`, `dispositivo` | `201` com `token`, `tipo` e dados do paciente; `422` se as credenciais forem inválidas |
| GET | `/api/v1/horarios` | token + clínica | `profissional_id`, `servico_id`, `data` (a partir de hoje) | `200` com a lista de horários livres (`H:i`) |
| GET | `/api/v1/agendamentos` | token + clínica | — | `200`, agendamentos do paciente, 20 por página |
| POST | `/api/v1/agendamentos` | token + clínica | `profissional_id`, `servico_id`, `inicio` (`Y-m-d H:i`), `convenio`, `reagendar_de` | `201` com o agendamento; `409` se o horário foi ocupado; `422` se está fora da agenda |
| DELETE | `/api/v1/agendamentos/{id}` | token + clínica | — | `204` |

### Integrações de saída

| Destino | Chamada | Configuração |
| --- | --- | --- |
| WhatsApp Cloud API | `POST https://graph.facebook.com/<versão>/<phone_number_id>/messages`, mensagem de template (nome configurável, padrão `lembrete_consulta`; idioma `pt_BR`), token Bearer | `config/lembretes.php`: `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_TEMPLATE`, `WHATSAPP_API_VERSION` (padrão `v18.0`), `LEMBRETES_WHATSAPP_DRIVER` |
| Twilio | `POST https://api.twilio.com/2010-04-01/Accounts/<sid>/Messages.json`, formulário com autenticação básica | `config/lembretes.php`: `TWILIO_SID`, `TWILIO_TOKEN`, `TWILIO_FROM`, `LEMBRETES_SMS_DRIVER` |
| S3 | API do S3 pelo Flysystem: gravação dos objetos e URL pré-assinada | `config/filesystems.php`: `AWS_BUCKET`, `AWS_ENDPOINT`, `AWS_PUBLIC_ENDPOINT`, `AWS_USE_PATH_STYLE_ENDPOINT` |
| Sentry | SDK sentry/sentry-laravel | `config/sentry.php`: `SENTRY_LARAVEL_DSN`, `SENTRY_TRACES_SAMPLE_RATE` |

## Escalabilidade

O repositório não traz a configuração de escala da produção (número de instâncias, tamanho das máquinas, réplicas). Esta seção junta o que o código permite e o que os rastros registram.

- **Aplicação em várias instâncias.** Os registros mais recentes falam em duas instâncias atrás do balanceador (`contexto/slack/arquitetura.md`, `[2021-08-18 08:50]`; `docs/postmortems/2022-04-12-deploy-travado.md`, l.28). O estado compartilhado entre requisições fica fora da instância: as sessões no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)) e os anexos no S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). Essa mudança foi feita para a segunda instância voltar ao balanceador, e o teste registrado foi o de upload e download alternando instâncias (`contexto/slack/arquitetura.md`, `[2021-08-18 10:02]`).
- **Banco.** Um PostgreSQL para todas as clínicas; no registro de 2022, uma instância RDS (postmortem, l.27). Com o schema único ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)), cada migration roda uma vez por deploy, qualquer que seja o número de clínicas (`contexto/atas/2022-05-20-reuniao-tenancy.md`, l.55). A mesma ata registra o limite de conexões do RDS como "uma preocupação hoje" (l.33). Volume nos rastros: 380 clínicas em abril de 2022 (postmortem), 900 clínicas ativas em fevereiro de 2025 (`contexto/slack/geral.md`, `[2025-02-03 10:00]`) e cerca de 30 mil pacientes na maior clínica em 2023 (`contexto/slack/geral.md`, `[2023-06-06 10:32]`, na mesma mensagem em que a busca no banco é dada como suficiente). A busca de paciente por nome é um `ilike` com o termo entre `%` no PostgreSQL (`app/Http/Controllers/PacienteController.php`, l.18).
- **Marcação concorrente.** Na API, a criação de agendamento roda numa transação que trava a linha do profissional (`lockForUpdate`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, l.51-52), e as marcações simultâneas para o mesmo profissional esperam umas pelas outras. A criação pelo painel não usa essa trava (ver Riscos).
- **Lembretes.** O trabalho fica dividido em dois processos ([ADR-005](adrs/ADR-005-fila-redis-com-worker-para-lembretes.md)): o scheduler, que a cada 10 minutos seleciona os agendamentos e põe os ids na fila, e o worker, que faz as chamadas aos provedores. O comando percorre as clínicas uma a uma. O último tempo de execução registrado é de 2020, logo depois da fila: 3 segundos (`contexto/slack/arquitetura.md`, `[2020-02-17 11:20]`). Em produção havia "um contêiner de worker para as filas" (postmortem, l.29); no `docker-compose.yml` há um serviço `worker`, que atende a fila `notificacoes` antes da `default`. As fontes não registram quantos workers a produção tem hoje.
- **Cadeia de timeouts.** Cada limite fica abaixo do seguinte:

| Limite | Valor | Onde |
| --- | --- | --- |
| Chamada HTTP a um provedor | 10 s | `app/Lembretes/Canais/WhatsAppCloud.php` (l.33), `app/Lembretes/Canais/SmsTwilio.php` (l.30) |
| Pior caso da cadeia (WhatsApp e depois SMS) | 20 s | soma das duas chamadas |
| Execução do job | 30 s | `$timeout` em `app/Jobs/EnviarLembreteAgendamento.php` |
| Processo do worker | 60 s | `--timeout=60` no `docker-compose.yml` |
| Devolução do job à fila (`retry_after`) | 90 s | conexão `redis` em `config/queue.php` |

Essa ordem foi acertada em março de 2024, depois de jobs presos e SMS repetidos quando o timeout do job (120 s) passava o do worker (60 s) (`contexto/slack/arquitetura.md`, `[2024-03-12 09:50]` a `[2024-03-12 09:58]`). Com `tries = 3` e `backoff` de 30, 120 e 300 s, o job roda no máximo três vezes: espera 30 s antes da segunda execução e 120 s antes da terceira. Pela regra do Laravel para `backoff` em lista, o terceiro valor (300 s) só valeria a partir de uma quarta execução, que não acontece com três tentativas.

## Segurança

- **Painel.** Login por e-mail e senha no guard `web` (tabela `users`), com a sessão regenerada no login (`app/Http/Controllers/Auth/LoginController.php`). A sessão fica no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)) e dura 120 minutos (`SESSION_LIFETIME` no `.env.example`). O cookie é `http_only` e `same_site` `lax` (`config/session.php`), e o grupo `web` confere o token CSRF (`app/Http/Kernel.php`). O papel do usuário não restringe nenhuma rota (ver Riscos).
- **API.** Token Sanctum no cabeçalho `Authorization: Bearer` ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)); `auth:sanctum` resolve o `Paciente` dono do token. Cada login cria um token novo, e `config/sanctum.php` tem `expiration` nulo (ver Riscos). O grupo `api` limita a 60 requisições por minuto por usuário ou, sem usuário, por IP (`app/Providers/RouteServiceProvider.php`).
- **Isolamento entre clínicas.** O middleware `tenant` põe a clínica no `TenantContext`, e o `TenantScope` filtra as consultas Eloquent por `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). As regras de validação que consultam o banco direto também filtram pela clínica: `Rule::exists(...)->where('tenant_id', ...)` em `app/Http/Controllers/AgendamentoController.php` e `Rule::unique('pacientes')->where('tenant_id', ...)` em `app/Http/Controllers/PacienteController.php`. Os comandos `lembretes:enfileirar` e `relatorios:faltas` escrevem o filtro por `tenant_id` na própria consulta. `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` tem seis casos: paciente, agenda, busca por CPF, anexo e troca de status no painel, cancelamento pela API e criação de paciente com a clínica do contexto.
- **Dados sensíveis** ([ADR-013](adrs/ADR-013-criptografia-de-campo-e-cpf-hash.md)). `pacientes.cpf` e `agendamentos.notas_clinicas` são cifrados com o cast `encrypted`, que usa a `APP_KEY` e o algoritmo AES-256-CBC (`config/app.php`). `pacientes.cpf_hash` é o HMAC-SHA256 dos dígitos do CPF com a `CPF_HASH_KEY` (`app/Criptografia/HashCpf.php`). A criptografia de campo veio de um pedido da DPO (`contexto/emails/2022-05-03-dpo-criptografia.md`).
- **Anexos** ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). Em produção, o bucket tem bloqueio de acesso público e criptografia, e a role da aplicação só tem put e get nele (`contexto/slack/arquitetura.md`, `[2021-08-10 11:08]` e `[2021-08-12 10:15]`). O upload aceita PDF, JPG, PNG e TXT de até 10 MB. O download carrega o anexo pelo model, com o filtro da clínica, e redireciona para uma URL pré-assinada válida por 10 minutos (`app/Http/Controllers/AnexoController.php`, `app/Anexos/ArmazenamentoAnexos.php`).
- **Proxy.** `app/Http/Middleware/TrustProxies.php` não confia em nenhum proxy (`$proxies` nulo desde `40d1dc9`; [ADR-010](adrs/ADR-010-migracao-da-vps-para-a-aws.md)). O efeito atrás do balanceador está em Riscos.
- **Segredos.** As chaves e credenciais vêm de variáveis de ambiente; no `docker-compose.yml`, o arquivo .env é montado só para leitura nos serviços da aplicação. As fontes não registram onde a produção guarda esses valores.

## Observabilidade

- **Erros.** O `app/Exceptions/Handler.php` manda as exceções reportadas para o Sentry (`Integration::captureUnhandledException`), com o DSN de `SENTRY_LARAVEL_DSN`. Em produção, "Sentry para erros" (postmortem, l.31); no incidente de abril de 2022, o alerta de erro das 10h14 veio do Sentry (l.41). O `.env.example` traz `SENTRY_TRACES_SAMPLE_RATE=0`, valor com o qual o rastreamento de desempenho fica desligado.
- **Logs.** O `.env.example` usa `LOG_CHANNEL=stderr` desde a preparação para a AWS (`69b2887`, [ADR-010](adrs/ADR-010-migracao-da-vps-para-a-aws.md)); o canal `stderr` de `config/logging.php` escreve em `php://stderr`. Sem a variável, o padrão do arquivo é o canal `stack`. A aplicação escreve no log a mudança de status de agendamento (`app/Listeners/RegistrarMudancaDeStatus.php`), a marcação da lista de espera (`app/Listeners/AvisarListaEspera.php`), a falha de um canal de lembrete, em nível `warning` (`app/Lembretes/CanalComFallback.php`), e o lembrete "enviado" pelo driver `log` (`app/Lembretes/Canais/LogCanal.php`). As fontes não registram para onde os logs vão em produção.
- **Health check.** `GET /health` (`routes/web.php`, l.12) responde `{"status":"ok"}` sem consultar PostgreSQL, Redis ou S3; o teste é `tests/Feature/HealthTest.php`. A rota entrou em `3f8c39d` (2021-06-22), durante a ida para a AWS; as fontes não dizem quem a chama em produção. No `docker-compose.yml`, o healthcheck do serviço `app` não usa a rota: confere o arquivo `/tmp/horalis-pronto`, que o `docker/entrypoint.sh` cria depois das migrations e do seed.
- **Fila.** Os jobs que esgotam as tentativas vão para a tabela `failed_jobs` (driver `database-uuids`, `config/queue.php`). No incidente de 2022, os jobs que falharam foram reenviados com `queue:retry` (postmortem, l.50). O `composer.json` não tem pacote de painel de filas, e o repositório não define alerta sobre `failed_jobs`.

## Riscos

Problemas encontrados ao conferir o HEAD contra as ADRs e os rastros. Cada item descreve o que o código faz hoje e a fonte. Nenhum foi corrigido: código e rastros ficam como estão.

1. **O isolamento entre clínicas depende de contexto, e o job de lembrete não leva a clínica.** O `TenantScope` só filtra quando há clínica no `TenantContext` (`app/Tenancy/TenantScope.php`, l.15-17), e só o middleware `tenant` e o `AuthController` da API a definem. O job `EnviarLembreteAgendamento` leva apenas o `agendamentoId` (l.23) e roda no worker sem contexto, então as consultas dele não recebem o filtro. A ata que decidiu o schema único diz que "os jobs carregam o `tenant_id` no payload" (`contexto/atas/2022-05-20-reuniao-tenancy.md`, l.52) e pediu testes garantindo que nenhuma "rota, consulta ou job" de uma clínica enxergue dados da outra (l.83); `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` não tem caso de job. Hoje o job busca o agendamento pela chave primária, e o comando agendado (`lembretes:enfileirar`) e o `relatorios:faltas` escrevem o filtro por `tenant_id` na consulta; uma consulta nova no worker ou num comando que não faça o mesmo roda sem filtro. A divergência entre ata e código está registrada na [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md).
2. **Tokens da API sem expiração e sem revogação.** `config/sanctum.php` tem `expiration` nulo, o `AuthController` cria o token sem data de expiração, cada login cria mais um token sem apagar os anteriores, e nenhum código em `app` ou `routes` revoga token (`git grep` por `tokens()`, `currentAccessToken` e `revok` volta vazio). A possibilidade de revogar foi o motivo da escolha do Sanctum ("paciente perde o celular, clínica bloqueia o paciente, como derruba o token?", `contexto/slack/arquitetura.md`, `[2021-02-17 10:24]`; "revogar é apagar a linha", `[2021-02-17 10:27]`; [ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)).
3. **Proxy não confiável atrás do balanceador.** Com `$proxies` nulo (`app/Http/Middleware/TrustProxies.php`, l.15), a aplicação ignora os cabeçalhos `X-Forwarded-*`, e o IP e o esquema que ela vê são os da conexão de quem repassou a requisição, não os do cliente. O limite de 60 por minuto da API, contado por IP nas requisições sem usuário (como `POST /api/v1/auth/token`), passa a ser dividido entre todos os clientes que chegam pelo mesmo endereço. Se o balanceador termina o HTTPS e repassa em HTTP (as fontes não registram), os redirecionamentos e URLs gerados pela aplicação saem com `http`. A confiança em todos os proxies entrou em `69b2887` ("configuração para rodar atrás do load balancer") e saiu no commit de upgrade para o Laravel 10 (`40d1dc9`); nenhuma fonte comenta a retirada ([ADR-010](adrs/ADR-010-migracao-da-vps-para-a-aws.md)).
4. **Login do painel sem limite de tentativas.** O grupo `web` não tem `throttle` (`app/Http/Kernel.php`), e o `LoginController` não usa `RateLimiter`; o único limitador definido é o `api` (`app/Providers/RouteServiceProvider.php`).
5. **Papéis sem efeito no acesso.** Os papéis `admin`, `recepcao` e `profissional` existem em `app/Models/User.php`, mas nenhuma rota confere o papel. Qualquer usuário da clínica abre a ficha do paciente, que mostra as notas clínicas decifradas de cada agendamento (`resources/views/pacientes/show.blade.php`, l.43).
6. **Marcação pelo painel sem trava.** O `store` de `app/Http/Controllers/AgendamentoController.php` (painel) confere conflito de horário e grava o agendamento sem transação e sem `lockForUpdate`, e as migrations não criam restrição que impeça dois agendamentos sobrepostos do mesmo profissional. Duas marcações simultâneas, pelo painel ou pelo painel e pela API ao mesmo tempo, podem passar as duas pela conferência. A corrida não foi reproduzida.
7. **Link do anexo funciona sem login enquanto não expira.** `GET /anexos/{id}` exige login, mas responde com um redirecionamento para uma URL pré-assinada do S3 válida por 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`); nesse prazo, quem tiver a URL baixa o arquivo sem passar pela aplicação. Em 2019, o download passava pelo Laravel, que conferia o login a cada acesso (`docs/ARQUITETURA.md`, l.55; [ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)).
8. **Um Redis para sessões, fila, cache e travas.** A conexão `default` guarda as sessões e as filas; a `cache`, outro banco lógico do mesmo servidor, guarda o cache, inclusive a chave que impede enfileirar o mesmo lembrete duas vezes (`config/database.php`, `config/cache.php`, `config/session.php`). Em produção, o ElastiCache atende "fila e sessões" (postmortem, l.30). Uma indisponibilidade do Redis atinge ao mesmo tempo o login do painel e os lembretes. O cache foi para o Redis no mesmo commit da sessão (`4e96d46`), sem menção na conversa que levou à mudança ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)).
9. **Chaves preenchidas no `.env.example`.** O arquivo versionado traz valores para `APP_KEY`, que cifra CPF e notas clínicas, e para `CPF_HASH_KEY`, esta com o comentário "chave fixa de desenvolvimento" (`.env.example`, l.3 e l.42-43). As fontes não registram quais chaves a produção usa. O CPF tem 9 dígitos livres (os 2 últimos são verificadores); com a `CPF_HASH_KEY` em mãos, dá para calcular o `cpf_hash` de todos os CPFs possíveis e comparar com a coluna ([ADR-013](adrs/ADR-013-criptografia-de-campo-e-cpf-hash.md)).
10. **Conversão dos dados antigos sem confirmação nas fontes.** A ata de 2022-05-20 registra "Falta confirmar que o comando de conversão rodou em todos os schemas sem pendência" e dá o item a uma pessoa, com prazo em 2022-05-27 (l.72 e l.78). Nenhum rastro registra a confirmação. Um valor que tenha ficado sem cifrar não é lido pelo cast `encrypted`, que tenta decifrá-lo ao acessar o atributo.
11. **Aceite do WhatsApp só no cadastro de paciente novo.** A coluna `aceita_whatsapp` nasceu com padrão falso (`database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`) e, fora dos seeders, só é gravada no cadastro pelo painel (`PacienteController::store`). Não há rota de edição de paciente (`routes/web.php`, l.33-36) nem campo de aceite na API, embora o anúncio de 2023 diga que no app o aceite "entra na próxima versão" (`contexto/slack/geral.md`, `[2023-09-12 10:09]`). Os pacientes cadastrados antes de 2023-09-06 não têm como passar a aceitar WhatsApp pela aplicação e recebem o lembrete por SMS ([ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)).
12. **Lembrete que não sai por nenhum canal.** Depois da remoção do e-mail ([ADR-016](adrs/ADR-016-remocao-do-canal-de-email.md)), a cadeia é só WhatsApp e SMS, e os dois exigem telefone. A coluna `pacientes.telefone` aceita nulo, embora o formulário do painel o exija. Quando nenhum canal envia (paciente sem telefone ou os dois provedores falhando), o `CanalComFallback` lança `FalhaNoEnvioDoLembrete`, o job vai para `failed_jobs` depois da terceira execução, e o `lembrete_enviado_em` continua vazio. Como a chave que evita o reenfileiramento dura 1 hora (`app/Console/Commands/EnfileirarLembretes.php`, l.33), o scheduler põe o mesmo lembrete na fila de novo a cada hora enquanto a consulta estiver nas próximas 24 h.
13. **Driver `log` como padrão dos canais.** Em `config/lembretes.php`, `LEMBRETES_WHATSAPP_DRIVER` e `LEMBRETES_SMS_DRIVER` valem `log` quando não estão definidas. Com esse driver, o canal só escreve no log, a cadeia considera o envio feito, e o job grava `lembrete_enviado_em` sem que o paciente receba nada. A linha de log leva o telefone e o texto da mensagem, que inclui o primeiro nome do paciente, a clínica, o profissional e o link da teleconsulta, quando há (`app/Lembretes/Canais/LogCanal.php`, `app/Jobs/EnviarLembreteAgendamento.php`).
14. **"Avisado" na lista de espera sem aviso ao paciente.** Quando um agendamento é cancelado, `app/Listeners/AvisarListaEspera.php` preenche `avisado_em` nas entradas ainda não avisadas da mesma clínica e da mesma data, do mesmo profissional ou sem profissional, e escreve no log; nenhuma mensagem é enviada. A tela da lista de espera mostra essa data numa coluna "Avisado" (`resources/views/lista-espera/index.blade.php`, l.17 e l.29), e o commit que criou o listener se chama "avisa a lista de espera quando um agendamento é cancelado" (`3f24942`).
15. **Resíduos de e-mail na configuração.** O canal de e-mail dos lembretes foi removido, mas o `.env.example` mantém `MAIL_MAILER=log` (l.30) e o `app/Providers/EventServiceProvider.php` mantém o listener padrão `SendEmailVerificationNotification` para o evento `Registered` (l.21-22). Nenhum código da aplicação dispara `Registered`, e não existe a pasta `app/Mail`. Quem lê a configuração pode concluir que a aplicação envia e-mail.
16. **Documento de arquitetura de 2019 descreve outro sistema.** `docs/ARQUITETURA.md` (última alteração em `dd800dc`, 2019-07-03) descreve como vigentes a VPS, os anexos em disco local, um schema por clínica com o middleware `DefinirSchemaTenant`, o lembrete síncrono `lembretes:enviar` por e-mail via SMTP e a sessão em arquivo, e lista como próximos passos GraphQL e um microsserviço de agenda, que não foram feitos. Quem consultar o documento recebe um retrato que não corresponde ao código.
17. **Produção conhecida só pelos rastros.** A infraestrutura da AWS não está no repositório. Número de instâncias, onde roda o scheduler, servidor web das instâncias, destino dos logs, chaves e configuração do balanceador vêm de mensagens e do postmortem, o mais recente de 2022, ou não estão registrados. As seções acima marcam cada fato de produção com a fonte; o que não tem fonte está declarado como não registrado.
