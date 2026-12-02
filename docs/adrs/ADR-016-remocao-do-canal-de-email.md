# ADR-016: Remoção do canal de e-mail dos lembretes

- **Status:** Accepted
- **Data:** 2023-12-05
- **Decisores:** não registrados; o commit que remove o canal é de Juliana Prado (ver Needs Input em Contexto)
- **Relações:**
  - relates to [ADR-004](ADR-004-lembretes-por-email-em-comando-agendado.md)

## Contexto

O lembrete nasceu por e-mail em 2019 (ADR-004; `2187466`). Em 2020, o SMS passou a ser o canal configurado (ADR-006), e o envio do e-mail virou a classe `app/Lembretes/Canais/EmailCanal.php`, uma das implementações da interface `CanalLembrete` (ADR-007; `850b301`). Em 2023-09-12, o commit da cadeia de canais (ADR-015; `16d93d2`) trocou o canal único `LEMBRETES_CANAL` pela lista `['whatsapp', 'sms']` de `config/lembretes.php`, e a nova `app/Lembretes/FabricaDeCanais.php` só reconhece `whatsapp` e `sms`. O mesmo commit acrescentou a `EmailCanal` o método `aceita()` da interface, que aceita o paciente com e-mail. Na árvore desse commit, o nome `EmailCanal` só aparece no próprio arquivo da classe.

Em 2023-12-05, `5b4aca3` apaga `app/Lembretes/Canais/EmailCanal.php`. Nenhuma conversa, ata ou e-mail do material recuperado trata dessa remoção. A nota que acompanha o material avisa que ele está incompleto, que há decisões que aparecem só depois de tomadas, sem a discussão que levou até elas, e que, para algumas coisas, ninguém lembra o motivo (`contexto/LEIA-ME.md`, l.13-14).

**Needs Input:** por que o canal de e-mail foi removido, e quem decidiu. Os rastros têm só os commits. Quem poderia responder: Juliana Prado, autora de `5b4aca3`, que saiu da empresa duas semanas depois (`contexto/slack/geral.md`, `[2023-12-19 17:30]`), ou Rafael Lima, então CTO e autor de `9ca4b39` (saiu em 2024; `[2024-06-28 16:50]`).

## Opções consideradas

1. **Apagar a classe do canal de e-mail** (o que foi feito; `5b4aca3`).

**Needs Input:** quais alternativas foram consideradas, se alguma, e por que foram descartadas. Nenhuma fonte registra alternativa.

## Decisão

O canal de e-mail deixou de existir no código dos lembretes:

- `5b4aca3` (2023-12-05, Juliana Prado), "chore: remove canal de e-mail dos lembretes": apaga `app/Lembretes/Canais/EmailCanal.php` (31 linhas), único arquivo do commit.
- `9ca4b39` (2024-06-11, Rafael Lima), "chore: remove mailhog do compose": tira do `docker-compose.yml` o serviço `mailhog`, que no ambiente de desenvolvimento mostrava os e-mails enviados (`docs/ARQUITETURA.md`, l.65), e no `.env.example` troca `MAIL_MAILER=smtp` (com `MAIL_HOST=mailhog` e `MAIL_PORT=1025`) por `MAIL_MAILER=log`. Nenhuma fonte liga esse commit ao `5b4aca3`.

No código atual, a cadeia de canais de `config/lembretes.php` é `['whatsapp', 'sms']`.

## Consequências

### Positivas

**Needs Input:** nenhuma fonte registra o que se esperava ganhar com a remoção nem uma avaliação posterior dela. Quem poderia responder: Juliana Prado ou Rafael Lima.

### Negativas

**Needs Input:** nenhuma fonte registra efeito negativo da remoção. Quem poderia responder: Juliana Prado ou Rafael Lima.

## Evidências

- `5b4aca3` (2023-12-05, Juliana Prado): "chore: remove canal de e-mail dos lembretes"; apaga `app/Lembretes/Canais/EmailCanal.php`.
- `9ca4b39` (2024-06-11, Rafael Lima): "chore: remove mailhog do compose"; altera `docker-compose.yml` e `.env.example`.
- `850b301` (2020-03-10, Rafael Lima): "interface de canal pros lembretes"; cria `app/Lembretes/Canais/EmailCanal.php`.
- `16d93d2` (2023-09-12, Marcos Teixeira): "feat: whatsapp como canal principal com fallback para sms"; cria `app/Lembretes/FabricaDeCanais.php`, que monta só os canais `whatsapp` e `sms`.
- `2187466` (2019-06-04, Rafael Lima): "lembrete de consulta por email".
- `contexto/LEIA-ME.md`, l.13-14: material incompleto; decisões sem a discussão e sem motivo lembrado.
- `contexto/slack/geral.md` `[2023-12-19 17:30]` e `[2024-06-28 16:50]`: saídas de Juliana Prado e Rafael Lima.
- `docs/ARQUITETURA.md`, l.65: o mailhog no ambiente de desenvolvimento em 2019.
