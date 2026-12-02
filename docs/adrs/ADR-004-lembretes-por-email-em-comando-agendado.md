# ADR-004: Lembretes por e-mail enviados por um comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-03
- **Decisores:** Juliana Prado (desenvolvedora, responsável pelos lembretes no MVP) e Rafael Lima (CTO)
- **Relações:**
  - superseded by [ADR-005](ADR-005-fila-redis-com-worker-para-lembretes.md)
  - amended by [ADR-006](ADR-006-lembretes-por-sms-via-twilio.md)

## Contexto

O escopo do MVP incluía o lembrete do atendimento para o paciente por e-mail (`contexto/atas/2019-04-02-kickoff-tecnico.md`, l.25). Na ata do kickoff, dois pontos de stack tratam disso: "Envio de e-mail: SMTP do provedor da VPS por enquanto" e "Lembretes: comando agendado no cron (detalhes com a Juliana)" (l.49-50). Os lembretes ficaram com a Juliana na divisão de responsabilidades (l.71).

Em 2019-06-03 a Juliana anuncia o lembrete pronto: "comando `lembretes:enviar` no cron a cada 10 min, pega quem tem atendimento nas próximas 24h e manda". O CTO responde: "por enquanto síncrono mesmo, são 3 clínicas" (`contexto/slack/arquitetura.md`, `[2019-06-03 15:40]` e `[2019-06-03 15:42]`). É o único motivo registrado para o envio síncrono.

## Opções consideradas

1. **Comando agendado a cada 10 minutos que envia os e-mails de forma síncrona pelo SMTP configurado** (escolhida; `contexto/slack/arquitetura.md`, 2019-06-03; `docs/ARQUITETURA.md`, l.49-51).

**Needs Input:** quais alternativas foram avaliadas para o envio síncrono dentro do comando e para o canal e o provedor de e-mail, se alguma, e por que foram descartadas. As fontes registram só a escolha e o "por enquanto síncrono mesmo, são 3 clínicas". Quem poderia responder: Juliana Prado ou Rafael Lima, que já não estão na empresa.

## Decisão

O comando `lembretes:enviar` (`app/Console/Commands/EnviarLembretes.php`) é agendado no `app/Console/Kernel.php` para rodar a cada 10 minutos, e o cron do servidor chama o `schedule:run` a cada minuto. O comando passa por todas as clínicas, busca os agendamentos das próximas 24 horas que ainda não tiveram lembrete, envia o e-mail na hora, de forma síncrona, pelo SMTP configurado, e grava `lembrete_enviado_em` (`docs/ARQUITETURA.md`, l.49-51). Paciente sem e-mail cadastrado é pulado.

- `2187466` (2019-06-04): cria o comando, o e-mail `app/Mail/LembreteConsulta.php`, a coluna `lembrete_enviado_em` e o agendamento `everyTenMinutes()` no `app/Console/Kernel.php`.
- `4115d91` (2019-07-05): o comando deixa de mandar lembrete para agendamento cancelado.

## Consequências

### Positivas

- Com 3 clínicas, o comando rodava em cerca de 20 segundos, segundo a Juliana em 2020 (`contexto/slack/arquitetura.md`, `[2020-02-11 09:21]`).

### Negativas

- Com mais clínicas, a execução passou do intervalo do agendamento: na véspera do relato de 2020-02-11, às 18h, o comando levou 14 minutos, a execução seguinte começou antes de a anterior terminar e as duas pegaram os mesmos agendamentos, e pacientes receberam o lembrete duas ou três vezes (`contexto/slack/arquitetura.md`, `[2020-02-11 09:14]` a `[2020-02-11 09:16]`).
- O envio síncrono abre uma conexão SMTP por e-mail, e o SMTP da VPS fica lento à tarde (`contexto/slack/arquitetura.md`, `[2020-02-11 09:22]`).
- O envio saiu do comando e passou para uma fila com worker em fevereiro de 2020 (ADR-005). Em março de 2020, com faltas a 22% numa clínica parceira e o relato de que "paciente não lê e-mail", ficar só no e-mail foi descartado e o SMS passou a ser o canal do lembrete (ADR-006; `contexto/slack/arquitetura.md`, `[2020-03-10 10:02]` a `[2020-03-10 10:15]`). Na mesma conversa, o e-mail virou uma das implementações da interface de canal, ao lado do SMS (ADR-007; `[2020-03-10 10:24]`).

## Evidências

- `contexto/slack/arquitetura.md` `[2019-06-03 15:40]` e `[2019-06-03 15:42]`: anúncio do comando e "por enquanto síncrono mesmo, são 3 clínicas".
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, l.25 e l.49-50: lembrete por e-mail no escopo do MVP, SMTP da VPS e comando no cron.
- `docs/ARQUITETURA.md`, l.18 e l.47-51: funcionamento do lembrete em julho de 2019.
- `2187466` (2019-06-04, Rafael Lima): "lembrete de consulta por email"; cria `app/Console/Commands/EnviarLembretes.php`.
- `4115d91` (2019-07-05, Juliana Prado): "nao mandar lembrete pra agendamento cancelado".
