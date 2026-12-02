# ADR-015: WhatsApp como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (CTO), que anunciou a decisão no canal #geral; a comparação com BSPs foi relatada por Juliana Prado ("olhamos dois BSPs"). Implementação de Marcos Teixeira e Beatriz Nogueira
- **Relações:**
  - amends [ADR-006](ADR-006-lembretes-por-sms-via-twilio.md)
  - amends [ADR-007](ADR-007-interface-canal-lembrete.md)
  - depends on [ADR-007](ADR-007-interface-canal-lembrete.md)

## Contexto

Em 2020 o SMS pelo Twilio passou a ser o canal do lembrete (ADR-006). O WhatsApp já era pedido por muitas clínicas, mas ficou para depois ("whatsapp oficial hoje é bem burocrático"), e a CEO pediu que o sistema ficasse preparado para ele ("um dia vai ter WhatsApp, deixa preparado"), o que levou à interface `CanalLembrete`, com um único canal para todas as clínicas definido por variável de ambiente (ADR-007; `contexto/slack/arquitetura.md`, `[2020-03-10 10:06]` a `[2020-03-10 10:27]`).

Em 2023-09-12, Rafael Lima apresentou os números de um piloto do WhatsApp em 40 clínicas, em julho e agosto: "faltas caíram de 18% pra 11%" (`contexto/slack/geral.md`, `[2023-09-12 10:02]`). Os 18% são os do SMS: "o SMS é o 18% do piloto" (`[2023-09-12 10:18]`). A CEO respondeu "eu peço isso desde 2020" (`[2023-09-12 10:03]`).

## Opções consideradas

1. **Ficar só no SMS.** Thiago Fonseca, numa "pergunta de quem chegou depois", quis saber "por que não ficamos só no SMS, já que funcionava?" (`[2023-09-12 10:15]`). Descartada pelo CTO: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (`[2023-09-12 10:18]`).
2. **WhatsApp por um BSP** (provedor intermediário de WhatsApp), que Thiago Fonseca achava "o caminho mais comum" (`[2023-09-12 10:20]`). Descartada: "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana Prado, `[2023-09-12 10:24]`).
3. **WhatsApp direto pela Cloud API da Meta, com o SMS como fallback** (escolhida). Motivo registrado para a integração direta: "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael Lima, `[2023-09-12 10:25]`).

**Needs Input:** quais foram os dois BSPs olhados e qual o custo comparado com o da Cloud API; e por que o WhatsApp exige o aceite do paciente (`aceita_whatsapp`). As fontes registram só que o aceite é exigido (`[2023-09-12 10:01]`), sem o motivo. Quem poderia responder: Juliana Prado, que olhou os BSPs, ou Rafael Lima, que anunciou a decisão; os dois já não estão na empresa (`contexto/slack/geral.md`, `[2023-12-19 17:30]` e `[2024-06-28 16:50]`).

## Decisão

"a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback". O WhatsApp "só vai pra paciente com `aceita_whatsapp` marcado. sem aceite, ou se a mensagem falhar, sai SMS como antes" (Rafael Lima, `contexto/slack/geral.md`, `[2023-09-12 10:00]` e `[2023-09-12 10:01]`). O WhatsApp "entrou como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms" (Marcos Teixeira, `[2023-09-12 10:05]`).

A implementação:

- `174d1ba` (2023-09-05, Marcos Teixeira), "canal de whatsapp pela cloud api": cria `app/Lembretes/Canais/WhatsAppCloud.php`, que envia uma mensagem de template por HTTP para `graph.facebook.com` (timeout de 10 segundos), com o texto do lembrete como parâmetro do template, e acrescenta a seção `whatsapp` em `config/lembretes.php` (driver, versão da API, token, id do número e nome do template).
- `e1dc55f` (2023-09-06, Beatriz Nogueira), "opt-in de whatsapp no cadastro do paciente": a migration `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php` cria a coluna `aceita_whatsapp` em `pacientes`, booleana, com valor padrão falso; o cadastro do paciente no painel (`app/Http/Controllers/PacienteController.php` e as views de pacientes) ganha uma caixa para marcar o aceite dos lembretes por WhatsApp.
- `16d93d2` (2023-09-12, Marcos Teixeira), "whatsapp como canal principal com fallback para sms": a interface `app/Lembretes/CanalLembrete.php` ganha o método `aceita()`; o WhatsApp aceita o paciente com `aceita_whatsapp` marcado e telefone, e o SMS, o paciente com telefone. `app/Lembretes/CanalComFallback.php` percorre os canais em ordem, pula os que não aceitam o paciente, passa ao próximo quando um envio lança exceção (com um aviso no log) e lança `FalhaNoEnvioDoLembrete` (`app/Lembretes/FalhaNoEnvioDoLembrete.php`) se nenhum canal envia. `app/Lembretes/FabricaDeCanais.php` monta a cadeia a partir da lista `'canais' => ['whatsapp', 'sms']` de `config/lembretes.php`, que substitui o canal único `LEMBRETES_CANAL` da ADR-007; a fábrica só reconhece `whatsapp` e `sms`.
- `0e38e8f` (2023-09-19, Marcos Teixeira), "fallback dos canais de lembrete": testes `tests/Unit/CanalComFallbackTest.php` e `tests/Feature/Lembretes/EnviarLembreteTest.php`.

A lista de canais em `config/lembretes.php` continua `['whatsapp', 'sms']` no código atual.

## Consequências

### Positivas

- O WhatsApp entrou como mais uma implementação da interface de 2020: "quase não mexemos no job" (Marcos Teixeira) e "a interface de 2020 se pagou" (Juliana Prado) (`contexto/slack/geral.md`, `[2023-09-12 10:05]` e `[2023-09-12 10:06]`).
- Sem aceite, ou se a mensagem de WhatsApp falhar, o lembrete sai por SMS, "como antes" (`[2023-09-12 10:01]`). Os testes de `0e38e8f` cobrem os dois casos (`test_paciente_sem_whatsapp_recebe_por_sms` e `test_falha_no_whatsapp_cai_para_o_sms`, em `tests/Feature/Lembretes/EnviarLembreteTest.php`).

**Needs Input:** as fontes registram a queda de faltas só nas 40 clínicas do piloto (`[2023-09-12 10:02]`); não há medida depois que o WhatsApp passou a valer para todas as clínicas. Quem poderia responder: Helena Duarte (CEO), que pediu para divulgar os números do piloto e publicou o post (`[2023-09-12 10:30]` a `[2023-09-13 09:40]`).

### Negativas

- O SMS, que o CTO descreve como "caro por mensagem" (`[2023-09-12 10:18]`), segue em uso para pacientes sem aceite e quando o WhatsApp falha (`[2023-09-12 10:00]` e `[2023-09-12 10:01]`).
- A Meta também cobra pelo envio: os BSPs "cobram por mensagem em cima do que a meta já cobra" (Juliana Prado, `[2023-09-12 10:24]`). O valor não está registrado.
- No anúncio, o aceite só podia ser marcado no cadastro do paciente no painel: "o aceite fica no cadastro do paciente no painel. no app entra na próxima versão" (Beatriz Nogueira, `[2023-09-12 10:09]`).

## Evidências

- `contexto/slack/geral.md` `[2023-09-12 10:00]` a `[2023-09-12 10:32]`: anúncio, aceite, números do piloto, perguntas sobre ficar só no SMS e sobre BSP, e respostas.
- `contexto/slack/arquitetura.md` `[2020-03-10 10:06]` a `[2020-03-10 10:27]`: WhatsApp deixado para depois em 2020 e interface preparada para ele.
- `174d1ba` (2023-09-05, Marcos Teixeira): "feat: canal de whatsapp pela cloud api"; cria `app/Lembretes/Canais/WhatsAppCloud.php`.
- `e1dc55f` (2023-09-06, Beatriz Nogueira): "feat: opt-in de whatsapp no cadastro do paciente".
- `16d93d2` (2023-09-12, Marcos Teixeira): "feat: whatsapp como canal principal com fallback para sms"; cria `app/Lembretes/CanalComFallback.php` e `app/Lembretes/FabricaDeCanais.php`.
- `0e38e8f` (2023-09-19, Marcos Teixeira): "test: fallback dos canais de lembrete".
- `config/lembretes.php`: cadeia `['whatsapp', 'sms']` no código atual.
