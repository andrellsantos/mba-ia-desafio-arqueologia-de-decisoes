# ADR-006: Lembretes por SMS, com o Twilio como provedor

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO) e Helena Duarte (CEO), com Juliana Prado (desenvolvedora) e Marcos Teixeira na conversa do canal #arquitetura
- **Relações:**
  - amends [ADR-004](ADR-004-lembretes-por-email-em-comando-agendado.md)
  - amended by [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto

Até março de 2020 o lembrete do atendimento ia só por e-mail (ADR-004), enviado por um worker de fila desde fevereiro (ADR-005). Em 2020-03-10 a CEO relatou que 6 clínicas diziam a mesma coisa, "paciente não lê e-mail", e que a Odonto Vila Mariana tinha medido faltas de 22% em fevereiro. As clínicas pediam SMS, e muitas pediam WhatsApp (`contexto/slack/arquitetura.md`, `[2020-03-10 10:02]` a `[2020-03-10 10:06]`).

## Opções consideradas

1. **Continuar só no e-mail, melhorando o texto e o horário** (por exemplo, um lembrete 24 horas antes e outro 2 horas antes; Marcos, `[2020-03-10 10:12]`). Descartada: "o paciente não abre o e-mail, não é questão de horário" (CEO, `[2020-03-10 10:14]`) e "ficar só no e-mail não resolve as faltas" (CTO, `[2020-03-10 10:15]`).
2. **WhatsApp.** Pedido por muitas clínicas, mas a CEO já o via como "mais complicado" (`[2020-03-10 10:06]`), e Juliana registrou que o "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido" (`[2020-03-10 10:10]`). Ficou para depois: "um dia vai ter WhatsApp, deixa preparado" (CEO, `[2020-03-10 10:22]`).
3. **SMS por um provedor externo, o Twilio** (escolhida; CTO, `[2020-03-10 10:15]` e `[2020-03-10 10:18]`). O único motivo registrado para o provedor é o do CTO: "olhei o Twilio, API simples e tem número brasileiro".

**Needs Input:** se outros provedores de SMS foram comparados com o Twilio, quais e por que ficaram de fora, e qual era o custo por mensagem considerado. A CEO perguntou o custo e a resposta foi "uns centavos, te mando a planilha" (`[2020-03-11 14:12]` e `[2020-03-11 14:15]`); a planilha não está no material recuperado. Quem poderia responder: Rafael Lima, que olhou o Twilio e saiu da empresa em 2024 (`[2024-06-28 17:00]`), ou Marcos Teixeira, que criou a conta e citou a planilha.

## Decisão

"Vamos de SMS" com provedor externo: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro" (CTO, `contexto/slack/arquitetura.md`, `[2020-03-10 10:15]` e `[2020-03-10 10:18]`). O SMS passa a ser o canal do lembrete no lugar do e-mail; na mesma conversa, o e-mail passou a ser uma das implementações da interface de canal, ao lado do SMS (ADR-007).

A implementação:

- `8aad430` (2020-03-12): classe `app/Lembretes/Canais/SmsTwilio.php`, que chama a API do Twilio por HTTP (Guzzle, timeout de 10 segundos) com o telefone do paciente no formato `+55`, e as credenciais do Twilio em `config/lembretes.php`.
- `ecca671` (2020-03-16): o canal padrão em `config/lembretes.php` passa de e-mail para SMS, e o `.env.example` ganha `LEMBRETES_CANAL=sms` e as variáveis do Twilio.

A conta do Twilio foi criada em 2020-03-11, com as credenciais no ambiente de produção (`[2020-03-11 14:10]`), e o SMS entrou em produção primeiro nas 3 clínicas parceiras, em 2020-03-16 (`[2020-03-16 11:45]`).

## Consequências

### Positivas

- O SMS entrou em produção seis dias depois da decisão, primeiro nas 3 clínicas parceiras (`[2020-03-16 11:45]`).

**Needs Input:** o efeito do SMS sobre as faltas não foi registrado em 2020. A única medida nas fontes é de 2023: faltas de 18% com SMS nas 40 clínicas do piloto do WhatsApp (`contexto/slack/geral.md`, `[2023-09-12 10:02]` e `[2023-09-12 10:18]`), sem comparação com o período em que só havia e-mail. Quem poderia responder: Helena Duarte, que trouxe os números de faltas das clínicas em 2020.

### Negativas

- O lembrete passou a ter custo por mensagem. Em 2023, ao explicar por que o SMS deixou de ser o canal principal, o CTO resumiu: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (`contexto/slack/geral.md`, `[2023-09-12 10:18]`).
- O envio depende da disponibilidade do Twilio. Na tarde anterior ao relato de 2024-03-12, com o provedor "estourando timeout direto", houve jobs de lembrete presos e alguns lembretes repetidos (`contexto/slack/arquitetura.md`, `[2024-03-12 09:50]`).

## Evidências

- `contexto/slack/arquitetura.md` `[2020-03-10 10:02]` a `[2020-03-10 10:22]`: faltas, opções e escolha do SMS e do Twilio; `[2020-03-11 14:10]` a `[2020-03-16 11:45]`: conta, custo e entrada em produção.
- `contexto/slack/geral.md` `[2023-09-12 10:18]`: custo e leitura do SMS comparados ao WhatsApp no piloto de 2023.
- `8aad430` (2020-03-12, Marcos Teixeira): "canal de sms (twilio)"; cria `app/Lembretes/Canais/SmsTwilio.php`.
- `ecca671` (2020-03-16, Marcos Teixeira): "config dos lembretes no env".
