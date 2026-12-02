# ADR-002: Hospedagem de produção em uma VPS única

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), que contratou a VPS e ficou responsável pelo servidor e pelos backups; registrado na reunião com Helena Duarte e Juliana Prado
- **Relações:**
  - superseded by [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md)

## Contexto

No kickoff técnico de 2019-04-02, a hospedagem aparece entre os "outros pontos de stack", numa linha só: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, l.48). Na mesma lista, o envio de e-mail usa o SMTP do provedor da VPS "por enquanto" (l.49). A ata não registra motivo nem alternativa para a hospedagem.

**Needs Input:** por que uma VPS única foi a escolha para produção. A ata só registra o fato. Quem poderia responder: Rafael Lima, que contratou a VPS e já não está na empresa, ou Helena Duarte, presente na reunião.

## Opções consideradas

1. **Uma VPS única com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor** (escolhida; `docs/ARQUITETURA.md`, l.63).

**Needs Input:** quais outras formas de hospedagem foram avaliadas, se alguma, e por que foram descartadas. Nenhuma fonte registra alternativa. Quem poderia responder: Rafael Lima.

## Decisão

Produção roda numa única VPS, com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor (`docs/ARQUITETURA.md`, l.63). O deploy é o script `scripts/deploy.sh`, criado em `48fa4b5` (2019-06-25): ele entra por SSH no servidor, põe a aplicação em manutenção (`artisan down`), faz `git pull`, instala as dependências, roda as migrations do schema público e as de todas as clínicas, gera os caches, tira a aplicação da manutenção e recarrega o PHP-FPM. O mesmo commit traz o `scripts/crontab`, que chama o `schedule:run` do Laravel a cada minuto.

## Consequências

### Positivas

**Needs Input:** as fontes não registram o que se esperava ganhar com a VPS única nem uma avaliação posterior a favor dela. Quem poderia responder: Rafael Lima.

### Negativas

- O deploy põe a aplicação inteira em manutenção enquanto atualiza o código e roda as migrations (`scripts/deploy.sh` em `48fa4b5`).
- Banco, aplicação e cron dividem o mesmo servidor, e o e-mail sai pelo SMTP do provedor da VPS. Em fevereiro de 2020 a equipe relata que "o smtp da VPS fica lento de tarde" e que o Postgres "já fica apertado na VPS de tarde"; o segundo ponto foi usado para descartar a fila em tabela do banco (`contexto/slack/arquitetura.md`, `[2020-02-11 09:22]` e `[2020-02-12 10:15]`).
- Dumps antigos ocupavam o disco da própria VPS: em 2020-05-06 o disco estava em 85%, o CTO, que cuidava dos backups, respondeu que havia "dump velho lá" e, em 2020-05-11, que tinha limpado e o disco estava em 52% (`contexto/slack/arquitetura.md`, `[2020-05-06 14:20]` a `[2020-05-11 09:10]`). O documento de arquitetura diz que o backup diário do banco é feito pelo provedor (`docs/ARQUITETURA.md`, l.63); a ata atribui os backups ao Rafael (l.48). As fontes não detalham como as duas coisas conviviam.
- Em 2021-06-07 o CTO anuncia que a migração da VPS para a AWS terminou e que a VPS seria desligada no dia 30 (`contexto/slack/arquitetura.md`, `[2021-06-07 09:35]`). O commit `cad4e26` (2021-06-08) remove o `scripts/deploy.sh` e o `scripts/crontab`. A decisão de sair da VPS está na [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md).

## Evidências

- `contexto/atas/2019-04-02-kickoff-tecnico.md` (reunião de 2019-04-02), l.48-49: VPS contratada pelo Rafael e SMTP do provedor.
- `docs/ARQUITETURA.md`, l.63-65: produção numa única VPS e deploy por `scripts/deploy.sh`.
- `48fa4b5` (2019-06-25, Rafael Lima): "script de deploy na vps"; cria `scripts/deploy.sh` e `scripts/crontab`.
- `cad4e26`: remove `scripts/deploy.sh` depois da migração para a AWS.
- `contexto/slack/arquitetura.md`: relatos de 2020-02-11, 2020-02-12 e 2020-05-06 sobre a carga e o disco da VPS; anúncio de 2021-06-07 do fim da migração.
