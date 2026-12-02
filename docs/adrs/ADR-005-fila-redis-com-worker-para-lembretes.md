# ADR-005: Fila no Redis com worker dedicado para enviar os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira e Juliana Prado (desenvolvedora), na conversa do canal #arquitetura
- **Relações:**
  - supersedes [ADR-004](ADR-004-lembretes-por-email-em-comando-agendado.md)

## Contexto

Os lembretes eram enviados de forma síncrona pelo comando `lembretes:enviar`, agendado a cada 10 minutos (ADR-004). Em 2020-02-11 a Clínica Movimento reclamou de novo que pacientes recebiam o lembrete duas ou três vezes. Marcos Teixeira viu no log que o comando tinha levado 14 minutos na véspera, às 18h: como o agendamento chama o comando a cada 10 minutos, a execução seguinte começava antes de a anterior terminar e as duas pegavam os mesmos agendamentos (`contexto/slack/arquitetura.md`, `[2020-02-11 09:14]` a `[2020-02-11 09:16]`).

Juliana Prado explicou a lentidão: com 3 clínicas o comando rodava em 20 segundos; o envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde (`[2020-02-11 09:21]` e `[2020-02-11 09:22]`).

## Opções consideradas

1. **Só `withoutOverlapping` no agendamento, como paliativo** (proposta do CTO, `[2020-02-11 09:30]`). Descartada como solução isolada: "a execução seguinte só pula e os lembretes atrasam. resolve a duplicação, não o tempo" (Juliana, `[2020-02-11 09:31]`). O CTO decidiu tirar o envio de dentro do comando e manter o `withoutOverlapping` junto (`[2020-02-11 09:33]`).
2. **Fila com o driver database.** Marcos listou as opções de fila em 2020-02-12 (database, Redis, SQS) e apontou o database como o mais fácil, "não precisa subir nada novo, só a tabela jobs" (`[2020-02-12 10:10]` e `[2020-02-12 10:12]`). Descartada pelo CTO: o worker faria polling e lock na tabela `jobs` o tempo todo, o que pesaria no Postgres, "que já fica apertado na VPS de tarde", e havia a dúvida de em qual schema a tabela ficaria (`[2020-02-12 10:15]` e `[2020-02-12 10:16]`).
3. **Fila no SQS.** Descartada porque a empresa não estava na AWS: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Juliana e CTO, `[2020-02-12 10:18]` e `[2020-02-12 10:19]`).
4. **Fila no Redis, com um contêiner de Redis na VPS e o worker num contêiner separado** (escolhida). Proposta por Marcos (`[2020-02-12 10:21]`); Juliana concordou porque o Redis "é leve" (`[2020-02-12 10:23]`).

## Decisão

"Fechado: redis + worker dedicado" (CTO, `contexto/slack/arquitetura.md`, `[2020-02-12 10:25]`). O comando passa a se chamar `lembretes:enfileirar`: só seleciona os lembretes que precisam sair e despacha um job por lembrete. O job `EnviarLembreteAgendamento` vai para a fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá" (`[2020-02-12 10:26]`). Para não despachar o mesmo lembrete duas vezes se o worker atrasar, um lock no cache por agendamento (Juliana e Marcos, `[2020-02-12 10:28]` e `[2020-02-12 10:29]`).

A implementação:

- `e4cf1d5` (2020-02-12): serviços `redis` e `worker` no `docker-compose.yml`, com `queue:work redis --queue=notificacoes,default --tries=5`; configuração do supervisor para o worker na VPS (`scripts/supervisor/horalis-worker.conf`); `queue:restart` no `scripts/deploy.sh`.
- `2fb26b9` (2020-02-13): job `app/Jobs/EnviarLembreteAgendamento.php` (5 tentativas, timeout de 120 segundos, fila `notificacoes`) e `QUEUE_CONNECTION=redis` no `.env.example`.
- `d79772d` (2020-02-17): `lembretes:enviar` vira `lembretes:enfileirar` (`app/Console/Commands/EnfileirarLembretes.php`), agendado a cada 10 minutos com `withoutOverlapping()` no `app/Console/Kernel.php`.
- `6252025` (2020-02-19): tabela `failed_jobs`.
- `8142e75` (2020-02-27): o comando só despacha o job se conseguir gravar no cache uma chave por clínica e agendamento, válida por uma hora (`Cache::add`).

A fila em Redis, a fila `notificacoes` e o lock por agendamento continuam no código atual (`app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `config/queue.php`).

## Consequências

### Positivas

- Com a fila no ar (`[2020-02-17 09:40]`), o enfileiramento passou a rodar em 3 segundos (`[2020-02-17 11:20]`), e no dia seguinte não havia nenhuma reclamação de lembrete duplicado (`[2020-02-18 09:05]`).

### Negativas

- A operação ganhou dois componentes: o Redis e o worker, mantido de pé pelo supervisor (`[2020-02-17 09:40]`; `scripts/supervisor/horalis-worker.conf`).
- Os tempos do job e do worker precisaram ser ajustados depois. Em 2024-03-12, com o Twilio estourando timeout, o job tinha timeout de 120 segundos e o worker o padrão de 60: o worker matava o job, ele voltava para a fila e às vezes o SMS já tinha saído, o que gerou jobs presos e lembretes repetidos. O ajuste veio em `83763e2` (`contexto/slack/arquitetura.md`, `[2024-03-12 09:50]` a `[2024-03-12 09:58]`).

## Evidências

- `contexto/slack/arquitetura.md` `[2020-02-11 09:14]` a `[2020-02-12 10:29]`: problema, opções e decisão; `[2020-02-17 09:40]` a `[2020-02-18 09:05]`: entrada em produção e resultado.
- `e4cf1d5` (2020-02-12, Marcos Teixeira): "redis e worker no docker-compose".
- `2fb26b9` (2020-02-13, Marcos Teixeira): "job de envio do lembrete".
- `d79772d` (2020-02-17, Marcos Teixeira): "lembretes:enviar vira lembretes:enfileirar".
- `6252025` (2020-02-19, Marcos Teixeira): "tabela de failed jobs".
- `8142e75` (2020-02-27, Juliana Prado): "evita lembrete duplicado na fila".
- `83763e2` (2024-03-12, Thiago Fonseca): ajuste de timeout, tentativas e backoff do job.
