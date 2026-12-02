# ADR-009: Autenticação da API com Sanctum, um token por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira e Juliana Prado (desenvolvedora), na conversa do canal #arquitetura
- **Relações:**
  - relates to [ADR-008](ADR-008-api-rest-versionada-na-url.md)

## Contexto

Na mesma conversa de 2021-02-17 em que a API do app do paciente ficou REST com a versão na URL (ADR-008), faltava definir como o paciente se autentica. O documento de arquitetura de 2019 descreve login por e-mail e senha só para a equipe da clínica, no painel (`docs/ARQUITETURA.md`, l.57-59). Juliana levantou o caso de derrubar o acesso de um paciente: "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" (`contexto/slack/arquitetura.md`, `[2021-02-17 10:24]`).

## Opções consideradas

1. **JWT com o pacote tymon/jwt-auth.** Proposta por Beatriz, "que eu usava no meu emprego anterior" (`[2021-02-17 10:20]`). Juliana objetou que "jwt stateless é chato de revogar" (`[2021-02-17 10:24]`). Beatriz respondeu com duas formas de revogar, "blacklist no cache, ou token curto com refresh" (`[2021-02-17 10:25]`), e o CTO descartou a opção por isso: "aí a gente reinventa sessão em cima de jwt" (`[2021-02-17 10:27]`).
2. **Laravel Sanctum, com token opaco guardado no banco** (escolhida). Proposta pelo CTO: "o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha" (`[2021-02-17 10:27]`). Beatriz concordou: "verdade, e é oficial do laravel, menos uma dependência de terceiro. topo Sanctum" (`[2021-02-17 10:28]`).

## Decisão

"Fechado: REST, /api/v1, Sanctum com um token por dispositivo" (CTO, `contexto/slack/arquitetura.md`, `[2021-02-17 10:30]`).

A implementação, de Beatriz Nogueira:

- `4381c6b` (2021-03-02): pacote laravel/sanctum no `composer.json`, `config/sanctum.php` e a migration da tabela `personal_access_tokens`.
- `e75f608` (2021-03-04): `POST /api/v1/auth/token` em `app/Http/Controllers/Api/V1/AuthController.php`. O paciente informa e-mail, senha, o slug da clínica e, opcionalmente, o nome do dispositivo; cada login cria um token Sanctum com o nome do dispositivo (ou `app`, se não vier nenhum). O model `app/Models/Paciente.php` passa a ter senha e tokens de API.

No código atual, as rotas da v1 continuam protegidas por `auth:sanctum` (`routes/api.php`), o login continua pedindo a clínica e o token continua sendo criado com o nome do dispositivo (`app/Http/Controllers/Api/V1/AuthController.php`).

## Consequências

### Positivas

- Os motivos que os decisores registraram para a escolha: revogar um token é apagar a linha dele no banco (CTO, `[2021-02-17 10:27]`), e o Sanctum é pacote oficial do Laravel, uma dependência de terceiro a menos (Beatriz, `[2021-02-17 10:28]`).

### Negativas

- O desenho de 2021 para localizar o token dependia do schema por clínica e foi refeito quando esse modelo saiu. Em 2021-02-18 ficou combinado que a tabela `personal_access_tokens` ficaria no schema de cada clínica, e que o app mandaria o slug da clínica no login e no header `X-Clinica` para o middleware ajustar o `search_path` antes do Sanctum (`[2021-02-18 15:12]` e `[2021-02-18 15:20]`; `e75f608` levou essa leitura do header para `app/Http/Middleware/DefinirSchemaTenant.php`). Na mudança para schema único com `tenant_id` (ADR-014), a ata de 2022-05-20 registrou que, na API, a clínica passaria a ser identificada pelo token e deu a Beatriz a ação "Ajustar API `/api/v1` e jobs para carregar o tenant (token e payload)" (`contexto/atas/2022-05-20-reuniao-tenancy.md`, l.52 e l.81). A troca veio em dois passos: `827b1b7` (2022-06-28) removeu o schema por clínica e pôs no lugar um middleware que ainda lia o header `X-Clinica` (`IdentificarTenantPorCabecalho`); `9356b12` (2022-07-12), "tenant identificado pelo dono do token", apagou esse middleware, e a clínica passou a vir do paciente dono do token (`app/Http/Middleware/IdentificarTenant.php`).

## Evidências

- `contexto/slack/arquitetura.md` `[2021-02-17 10:20]` a `[2021-02-17 10:30]`: JWT contra Sanctum e decisão; `[2021-02-18 15:12]` e `[2021-02-18 15:20]`: tabela de tokens no schema da clínica e header `X-Clinica` (desenho de 2021, trocado em 2022).
- `contexto/atas/2022-05-20-reuniao-tenancy.md`, l.52 e l.81: identificação da clínica pelo token na API e ação de ajuste da `/api/v1`.
- `4381c6b` (2021-03-02, Beatriz Nogueira): "instala sanctum".
- `e75f608` (2021-03-04, Beatriz Nogueira): "login do paciente por token".
- `827b1b7` (2022-06-28, Rafael Lima): "remove schema por clínica".
- `9356b12` (2022-07-12, Beatriz Nogueira): "tenant identificado pelo dono do token".
- `config/sanctum.php`, `routes/api.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Http/Middleware/IdentificarTenant.php`: estado atual.
