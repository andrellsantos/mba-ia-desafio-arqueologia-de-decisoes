# ADR-007: Interface `CanalLembrete` para os canais de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), a partir do pedido da Helena Duarte (CEO) de deixar o sistema preparado para o WhatsApp
- **Relações:**
  - relates to [ADR-006](ADR-006-lembretes-por-sms-via-twilio.md)
  - amended by [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto

Na conversa de 2020-03-10 que levou ao SMS pelo Twilio (ADR-006), muitas clínicas também pediam WhatsApp, e a CEO pediu: "um dia vai ter WhatsApp, deixa preparado" (`contexto/slack/arquitetura.md`, `[2020-03-10 10:06]` e `[2020-03-10 10:22]`). Até então o job `EnviarLembreteAgendamento` montava e enviava o e-mail diretamente, com a classe `app/Mail/LembreteConsulta.php` (ADR-005).

## Opções consideradas

1. **O job chamar o Twilio diretamente.** É a alternativa que o CTO afasta ao responder à CEO: "então o job não chama o Twilio direto" (`[2020-03-10 10:24]`). O motivo registrado é o pedido de deixar o sistema preparado para um próximo canal (`[2020-03-10 10:22]`).
2. **Uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, com o e-mail e o SMS como implementações** (escolhida): "o e-mail vira só uma implementação dela. o SMS é outra implementação. quando vier whatsapp é só mais uma" (CTO, `[2020-03-10 10:24]`).

Para a escolha do canal, Juliana perguntou se cada clínica escolheria o seu nas configurações (`[2020-03-10 10:25]`). A resposta foi "por enquanto simples: um canal pra todo mundo, configurado no .env" (CTO, `[2020-03-10 10:27]`); a escolha por clínica ficou de fora.

## Decisão

O job de lembrete depende só da interface `CanalLembrete`; cada canal é uma implementação, e um único canal, definido por variável de ambiente, vale para todas as clínicas (`contexto/slack/arquitetura.md`, `[2020-03-10 10:24]` a `[2020-03-10 10:27]`).

A implementação:

- `850b301` (2020-03-10): cria `app/Lembretes/CanalLembrete.php` (métodos `nome()` e `enviar(Paciente $paciente, $mensagem)`) e `app/Lembretes/Canais/EmailCanal.php`; o job `app/Jobs/EnviarLembreteAgendamento.php` recebe o canal por injeção e monta uma mensagem de texto; saem `app/Mail/LembreteConsulta.php` e a view do e-mail; o `app/Providers/AppServiceProvider.php` liga a interface ao canal de e-mail.
- `8aad430` (2020-03-12): o `app/Providers/AppServiceProvider.php` passa a escolher entre SMS e e-mail pelo valor de `LEMBRETES_CANAL` lido em `config/lembretes.php`.
- `ecca671` (2020-03-16): `LEMBRETES_CANAL=sms` no `.env.example`.

O canal único por variável de ambiente não está mais no código: em 2023-09-12, `16d93d2` trocou `LEMBRETES_CANAL` pela lista de canais `['whatsapp', 'sms']` de `config/lembretes.php`, percorrida em ordem por `app/Lembretes/CanalComFallback.php` ([ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)). A interface continua, e o job continua recebendo só um `CanalLembrete` (`app/Jobs/EnviarLembreteAgendamento.php`).

## Consequências

### Positivas

- Canais novos entraram como implementações da interface. Em 2020, um canal de log para desenvolvimento, sem mudança no job (`8e6ba6a`). Em 2023, o WhatsApp "entrou como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job" (Marcos Teixeira), e Juliana comentou que "a interface de 2020 se pagou" (`contexto/slack/geral.md`, `[2023-09-12 10:05]` e `[2023-09-12 10:06]`).

### Negativas

- O canal ficou o mesmo para todas as clínicas: a escolha por clínica, perguntada pela Juliana, ficou "por enquanto" de fora (`[2020-03-10 10:25]` e `[2020-03-10 10:27]`).

## Evidências

- `contexto/slack/arquitetura.md` `[2020-03-10 10:22]` a `[2020-03-10 10:30]`: pedido da CEO, criação da interface e canal único por variável de ambiente.
- `contexto/slack/geral.md` `[2023-09-12 10:05]` e `[2023-09-12 10:06]`: WhatsApp como mais uma implementação da interface.
- `850b301` (2020-03-10, Rafael Lima): "interface de canal pros lembretes".
- `8aad430` (2020-03-12, Marcos Teixeira): "canal de sms (twilio)".
- `ecca671` (2020-03-16, Marcos Teixeira): "config dos lembretes no env".
- `8e6ba6a` (2020-07-08, Marcos Teixeira): "canal log pros lembretes em dev".
- `16d93d2` (2023-09-12): "whatsapp como canal principal com fallback para sms"; troca o canal único pela cadeia de canais.
