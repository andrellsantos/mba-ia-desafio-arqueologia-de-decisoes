# ADR-008: API REST com a versão na URL (`/api/v1`)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO) e Beatriz Nogueira, com Marcos Teixeira na discussão do canal #arquitetura
- **Relações:**
  - relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Em 2021-02-17 o CTO e Beatriz Nogueira fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Beatriz avisou que o app precisaria de uma API, porque até então tudo era Blade, e o CTO respondeu que "a api mora no mesmo monolito, em routes/api.php" (`contexto/slack/arquitetura.md`, `[2021-02-17 10:00]` a `[2021-02-17 10:03]`). A API, portanto, é uma parte do monólito Laravel da ADR-001, e não um projeto à parte.

O documento de arquitetura de julho de 2019 listava em "Próximos passos" um "App do paciente em React Native, consumindo uma API GraphQL" (`docs/ARQUITETURA.md`, l.69). Esse plano não aparece na conversa de 2021-02-17, e o único commit da main que menciona GraphQL é o que criou esse documento (`fd9a487`). Ele fica registrado aqui só como contexto: não foi uma opção discutida em 2021.

## Opções consideradas

1. **REST com a versão na URL, `/api/v1/...`** (escolhida). Proposta por Beatriz com este motivo: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada", então "a gente não pode quebrar contrato. se mudar muito, vira /api/v2 e a v1 continua viva até o pessoal atualizar" (`[2021-02-17 10:10]` e `[2021-02-17 10:11]`).
2. **Versão no header da requisição.** Levantada por Marcos: "versão no header não seria mais \"correto\"?" (`[2021-02-17 10:13]`). Descartada pelo motivo que Beatriz deu: "até seria, mas na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url" (`[2021-02-17 10:15]`).

## Decisão

"Vai de URL. simples" (CTO, `[2021-02-17 10:16]`), confirmado no fechamento da conversa: "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (`[2021-02-17 10:30]`). A autenticação da API é a ADR-009.

A implementação, toda de Beatriz Nogueira em março de 2021:

- `4381c6b` (2021-03-02): primeiro commit da API; instala o Sanctum (ADR-009) e troca o guard da rota de exemplo de `routes/api.php` para `auth:sanctum`.
- `e75f608` (2021-03-04): grupo `v1` em `routes/api.php`, com a rota de login `POST /api/v1/auth/token` e os controllers no namespace `app/Http/Controllers/Api/V1`.
- `c1f87bc` (2021-03-09), `5d1b376` (2021-03-11) e `b267361` (2021-03-17): horários livres, agendamentos do paciente (listar e marcar) e cancelamento, as quatro funções do escopo de 2021-02-17.
- `4f09b9c` (2021-03-23): testes dos endpoints da v1 (`tests/Feature/Api/AgendamentosTest.php`).

Beatriz registrou a v1 em produção em 2021-03-24 (`[2021-03-24 10:05]`). O código atual mantém o prefixo `v1` e os mesmos endpoints em `routes/api.php`.

## Consequências

### Positivas

- O app mudou de versão sem exigir uma v2: "só pra registrar: o app 3.0 continua usando /api/v1, não precisou de v2" (Beatriz, `contexto/slack/arquitetura.md`, `[2023-08-01 14:30]`).

### Negativas

- A versão na URL foi escolhida sabendo que a versão no header "até seria" mais correta (`[2021-02-17 10:13]` e `[2021-02-17 10:15]`).
- O compromisso registrado na proposta é não quebrar o contrato da v1: mudança grande vira `/api/v2`, e a v1 continua no ar até os pacientes atualizarem o app (`[2021-02-17 10:11]`).

## Evidências

- `contexto/slack/arquitetura.md` `[2021-02-17 10:00]` a `[2021-02-17 10:16]` e `[2021-02-17 10:30]`: escopo do app, API no monólito, opções e decisão; `[2021-03-24 10:05]`: v1 em produção; `[2023-08-01 14:30]`: app 3.0 ainda na v1.
- `docs/ARQUITETURA.md`, l.69: plano de 2019 de uma API GraphQL (contexto; criado em `fd9a487`).
- `4381c6b` (2021-03-02, Beatriz Nogueira): "instala sanctum".
- `e75f608` (2021-03-04, Beatriz Nogueira): "login do paciente por token", cria o grupo `v1` em `routes/api.php`.
- `c1f87bc` (2021-03-09, Beatriz Nogueira): "horários livres do profissional".
- `5d1b376` (2021-03-11, Beatriz Nogueira): "agendamentos do paciente".
- `b267361` (2021-03-17, Beatriz Nogueira): "cancelamento pelo app".
- `4f09b9c` (2021-03-23, Beatriz Nogueira): "endpoints da v1".
- `routes/api.php`: prefixo `v1` no código atual.
