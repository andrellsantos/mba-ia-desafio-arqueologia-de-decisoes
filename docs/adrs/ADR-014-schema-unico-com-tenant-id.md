# ADR-014: Schema único com coluna tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** participantes da reunião de 2022-05-20: Rafael Lima (CTO), Juliana Prado (desenvolvedora), Marcos Teixeira, Thiago Fonseca (infraestrutura) e Beatriz Nogueira. A opção escolhida foi proposta por Rafael Lima e Marcos Teixeira; a ata foi redigida por Marcos Teixeira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-013](ADR-013-criptografia-de-campo-e-cpf-hash.md)

## Contexto

Desde 2019 cada clínica tinha o seu schema `clinica_<slug>`, e o comando `tenants:migrate` aplicava as migrations schema por schema (ADR-003). Em 2022-04-12, a release 2.14 exigiu uma coluna nova em `agendamentos`: o comando passou pelos 380 schemas em cerca de 5h30, e as clínicas ainda não migradas ficaram com erro 500 no painel e no app durante esse tempo; cerca de 1.900 lembretes saíram com atraso e cerca de 300 não saíram (`docs/postmortems/2022-04-12-deploy-travado.md`, l.11-22). O postmortem aponta como causa raiz a combinação de três fatores: a migration em sequência, cujo tempo "cresce com o número de clínicas", o código novo publicado antes de todos os schemas estarem migrados e a release em horário comercial (l.55-59); e abre a ação "Avaliar o modelo de multi-tenancy", com prazo em 2022-05-20 (l.80).

A reunião de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`) cumpriu essa ação (l.12). Rafael Lima lembrou os dois problemas que qualquer opção precisava resolver: o tempo de migration crescendo com o número de clínicas ("hoje 380, a previsão comercial é passar de 600 até o fim de 2023") e o estado misto durante o deploy (l.14-17). Também foi lido o e-mail da DPO de 2022-05-03 sobre unificar os dados das clínicas (l.19), que está na ADR-013.

## Opções consideradas

1. **(a) Manter um schema por clínica, com as migrations em paralelo.** Juliana Prado mostrou um protótipo que dispararia um job por schema; em cópia do banco, 8 processos em paralelo levariam o tempo de 5h30 para perto de 50 minutos (ata, l.25). Descartada: "Só reduz o tempo; não muda a natureza do problema". O tempo continua crescendo com o número de clínicas, o estado misto continua por menos tempo, o paralelismo é limitado pela carga que o banco aguenta no horário de uso, e Thiago Fonseca lembrou que índices em tabelas grandes em paralelo podem derrubar o desempenho para todos (l.27).
2. **(b) Um banco por clínica**, levantada por Thiago Fonseca "por completude" (l.31). Descartada: seriam 380 bancos para migrar, com conexão separada para cada um, e complicaria o custo e a gestão de conexões, porque "o limite de conexões do RDS já é uma preocupação hoje" (l.33).
3. **(c) Schema único com Row Level Security (RLS) do PostgreSQL**, trazida por Beatriz Nogueira (l.37). Descartada por dois motivos: conflita com o pool de conexões, já que seria preciso setar e limpar uma variável de sessão com a clínica a cada requisição, com o risco de uma requisição herdar a variável da anterior e enxergar dados de outra clínica (os jobs do worker teriam o mesmo cuidado); e ninguém do time domina RLS, erros nas políticas são difíceis de perceber em testes e o time não se sentiu seguro em operar isso em produção (l.39-42). Rafael Lima registrou que a ideia pode ser revisitada se o time ganhar experiência, "mas não como base da mudança agora" (l.44).
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação** (escolhida), proposta por Rafael Lima e Marcos Teixeira: `tenant_id` em todas as tabelas de clínica; uma trait `BelongsToTenant` nos models com escopo global que filtra por `tenant_id` e preenche o campo na criação; um middleware que identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant da requisição; "os jobs carregam o `tenant_id` no payload"; o `tenants:migrate` deixa de existir e volta o `php artisan migrate` normal (l.46-53). Motivo registrado: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto" (l.55).

## Decisão

Adotar a opção (d), com uma condição: a unificação só começa depois que estiver em produção a criptografia de campos pedida pela DPO (`cpf` e `notas_clinicas` com o cast `encrypted`, `cpf_hash` para a busca e dados existentes convertidos em todos os schemas; ata, l.64-70; ADR-013). A ata distribui a trait, o escopo e o middleware (Rafael Lima), as migrations com `tenant_id` (Marcos Teixeira), o ajuste da API e dos jobs "para carregar o tenant (token e payload)" (Beatriz Nogueira), o comando de cópia dos schemas com verificação de contagem por tabela (Rafael Lima), os testes de isolamento entre clínicas (Marcos Teixeira e Beatriz Nogueira), o ensaio em cópia do banco de produção e a janela de migração num sábado (Thiago Fonseca e Rafael Lima) (l.76-85).

A implementação veio nestes commits:

- `396964c` (2022-06-07, Rafael Lima), "escopo global de tenant nos models": cria `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php` e `app/Tenancy/TenantContext.php`, registra o `TenantContext` como singleton e aplica a trait nos models da clínica e no `User`.
- `e75b0d0` (2022-06-08, Rafael Lima), "middleware IdentificarTenant": `app/Http/Middleware/IdentificarTenant.php` põe no contexto a clínica do usuário logado; nas rotas do painel ele passa a rodar junto com o middleware de schema da ADR-003.
- `08fab1a` (2022-06-09, Marcos Teixeira), "tabelas da clínica no schema public com tenant_id": move as migrations de `database/migrations/tenant` para `database/migrations` e cria `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, que acrescenta `tenant_id` com chave estrangeira e índice em sete tabelas.
- `f60eb60` (2022-06-14, Rafael Lima), "comando para copiar os dados dos schemas": `tenancy:unificar-schemas` (`app/Console/Commands/UnificarSchemas.php`) copia, numa transação por clínica, as linhas de cada schema para as tabelas do `public` preenchendo o `tenant_id`, remapeia as chaves estrangeiras, imprime quantas linhas copiou de cada tabela e avisa que os tokens do app não são copiados.
- `f61f605` (2022-06-21, Marcos Teixeira), "isolamento entre clínicas": `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, o apoio `tests/CriaClinica.php` e testes do painel.
- Em 2022-06-27, Thiago Fonseca escreveu no canal #arquitetura: "janela de sábado concluída, contagens batendo em todas as tabelas. Sentry tranquilo até agora" (`contexto/slack/arquitetura.md`, `[2022-06-27 09:10]`).
- `827b1b7` (2022-06-28, Rafael Lima), "remove schema por clínica": apaga `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `app/Http/Middleware/DefinirSchemaTenant.php` e `app/Tenancy/GerenciadorSchemas.php`; a migration `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php` tira a coluna `schema` da tabela `tenants`; o `lembretes:enfileirar` (`app/Console/Commands/EnfileirarLembretes.php`) passa a consultar os agendamentos de todas as clínicas de uma vez; o job `app/Jobs/EnviarLembreteAgendamento.php` deixa de receber o id da clínica e passa a receber só o id do agendamento; a API passa a identificar a clínica pelo cabeçalho `X-Clinica` (`app/Http/Middleware/IdentificarTenantPorCabecalho.php`).
- `9356b12` (2022-07-12, Beatriz Nogueira), "tenant identificado pelo dono do token": apaga o middleware do cabeçalho; as rotas autenticadas da API (`routes/api.php`) passam a usar `auth:sanctum` seguido do middleware `tenant`; acrescenta casos de API em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- `d7a7363` (2022-08-09, Thiago Fonseca), "remove comandos de migração já executados": apaga `app/Console/Commands/UnificarSchemas.php` (e o comando de cópia dos anexos da ADR-011).

## Consequências

### Positivas

- A migration roda uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto (ata, l.55). O `tenants:migrate` foi apagado em `827b1b7`.
- Efeito colateral registrado na reunião por Thiago Fonseca: com um schema só, caem o número de conexões e o volume de metadados, "e provavelmente dá para usar uma instância de RDS menor depois da migração" (ata, l.62). Em 2023-10-17, Thiago Fonseca escreveu que "a conta caiu bastante depois disso" (`contexto/slack/geral.md`, `[2023-10-17 15:04]`). A ata diz que isso não foi motivo da escolha (ver a seção de divergência).

### Negativas

- Riscos discutidos na reunião (ata, l.57-60): uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica, com mitigação por testes de isolamento e revisão obrigatória desses usos; e a separação física deixa de existir, "o que aumenta o peso dos dados sensíveis em texto claro", com mitigação pela condição da criptografia (ADR-013).
- O comando de cópia avisava: "Os tokens do app não são copiados: os pacientes vão precisar entrar de novo." (`f60eb60`, `app/Console/Commands/UnificarSchemas.php`).
- Desde a reescrita do `lembretes:enfileirar` na unificação (`827b1b7`), o comando comparava o horário em UTC e os lembretes saíam 3 horas adiantados; o problema foi notado e corrigido em 2022-11-08. Marcos Teixeira perguntou "isso veio na reescrita do comando na unificação, em junho?" e Juliana Prado respondeu "veio. lembrete de 24h chegando 27h antes ninguém percebe" (`contexto/slack/geral.md`, `[2022-11-08 21:52]` a `[2022-11-08 21:56]`). A correção é `81c9949` (2022-11-08, Juliana Prado), "lembretes saindo 3h adiantados".
- A ata previa que "os jobs carregam o `tenant_id` no payload" (l.52) e deu a Beatriz Nogueira o ajuste dos jobs para carregar o tenant (l.81). No código, desde `827b1b7`, o `app/Jobs/EnviarLembreteAgendamento.php` recebe só `agendamentoId` e busca o agendamento por esse id. O `app/Tenancy/TenantScope.php` só aplica o filtro por `tenant_id` quando há uma clínica definida no `TenantContext`, e as chamadas que definem a clínica estão no middleware `app/Http/Middleware/IdentificarTenant.php` e em `app/Http/Controllers/Api/V1/AuthController.php`, ambos no caminho de requisições HTTP.

## Divergência entre fontes

As fontes divergem sobre o motivo da unificação.

- **Ata da reunião de 2022-05-20** (`contexto/atas/2022-05-20-reuniao-tenancy.md`, l.62): a queda de conexões e uma instância de RDS menor aparecem como "Efeito colateral bem-vindo, citado pelo Thiago", seguido de "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."
- **Canal #geral do Slack, 2023-10-17** (`contexto/slack/geral.md`, l.103-105): Helena Duarte (CEO), montando uma apresentação para o conselho, escreve "o custo de infra caiu bem desde o ano passado, né? a unificação do banco foi pra economizar no RDS" (`[2023-10-17 15:00]`); Thiago Fonseca responde "sim, a conta caiu bastante depois disso" (`[2023-10-17 15:04]`); Helena responde "perfeito, vou colocar no slide" (`[2023-10-17 15:05]`).

**Fonte adotada: a ata.** Esta ADR registra como motivo o deploy (tempo de migration e estado misto) e trata a economia de RDS como efeito, não como motivo. Justificativa:

1. A ata é contemporânea da decisão: é a ata da própria reunião, com redação de Marcos Teixeira, participante (l.5-8), e distribui tarefas com prazos entre maio e junho de 2022 (l.76-88). As mensagens do Slack são de 2023-10-17, cerca de 17 meses depois.
2. A ata é explícita sobre este ponto: registra a economia, diz que ela não foi motivo e registra o pedido de Rafael Lima, que conduziu a avaliação, para não apresentar a mudança como economia.
3. Helena Duarte não estava entre os participantes da reunião (ata, l.7). Ao montar a apresentação para o conselho, ela pergunta se o custo de infra caiu ("né?") e emenda, como afirmação, que a unificação foi para economizar no RDS. Thiago Fonseca participou da reunião; o complemento da resposta dele fala só da conta, que caiu, o que bate com o efeito colateral que ele mesmo citou na reunião, e o "sim" responde à mensagem inteira sem separar o custo do motivo.
4. O motivo da ata é o mesmo do postmortem que pediu a reunião, cuja ação era avaliar o modelo de multi-tenancy depois do deploy travado (`docs/postmortems/2022-04-12-deploy-travado.md`, l.80; ata, l.12-17). Entre as fontes reunidas, a mensagem de 2023-10-17 é a única que liga a unificação à economia como motivo.
5. A nota que acompanha o material avisa: "As pessoas falam de memória. Mensagem de chat é escrita no calor do momento e nem sempre é precisa." (`contexto/LEIA-ME.md`, l.15).

## Evidências

- `contexto/atas/2022-05-20-reuniao-tenancy.md` (reunião de 2022-05-20): participantes e redação (l.5-8), contexto (l.10-19), opções (a) a (d) e motivos (l.21-55), riscos (l.57-60), efeito colateral e "Não foi motivo da escolha" (l.62), condição da criptografia (l.64-72), responsáveis (l.74-85).
- `docs/postmortems/2022-04-12-deploy-travado.md`: incidente de 2022-04-12 (l.11-22), causa raiz (l.55-59), ação de avaliar o modelo de multi-tenancy (l.80).
- `contexto/slack/geral.md` `[2023-10-17 15:00]` a `[2023-10-17 15:05]` (l.103-105): afirmação de que a unificação foi para economizar no RDS.
- `contexto/slack/geral.md` `[2022-11-08 21:52]` a `[2022-11-08 21:56]`: erro de fuso atribuído à reescrita do comando na unificação.
- `contexto/slack/arquitetura.md` `[2022-06-27 09:10]`: janela da migração concluída.
- `contexto/LEIA-ME.md`, l.13-18: o material é incompleto e as pessoas falam de memória.
- `396964c` (2022-06-07, Rafael Lima): "escopo global de tenant nos models".
- `e75b0d0` (2022-06-08, Rafael Lima): "middleware IdentificarTenant".
- `08fab1a` (2022-06-09, Marcos Teixeira): "tabelas da clínica no schema public com tenant_id".
- `f60eb60` (2022-06-14, Rafael Lima): "comando para copiar os dados dos schemas".
- `f61f605` (2022-06-21, Marcos Teixeira): "isolamento entre clínicas".
- `827b1b7` (2022-06-28, Rafael Lima): "remove schema por clínica".
- `9356b12` (2022-07-12, Beatriz Nogueira): "tenant identificado pelo dono do token".
- `d7a7363` (2022-08-09, Thiago Fonseca): "remove comandos de migração já executados".
- `81c9949` (2022-11-08, Juliana Prado): "lembretes saindo 3h adiantados".
- `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `app/Jobs/EnviarLembreteAgendamento.php`: estado atual.
