# Arqueologia de decisões da Horalis

Este repositório é um fork do desafio [Arqueologia de Decisões](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes). O enunciado original está no repositório base e também no commit `683762f` deste fork. Este README conta como a entrega foi feita: as ferramentas de IA usadas, a ordem do trabalho, os prompts, os erros da IA que foram pegos e como navegar a entrega.

O código, a configuração, os testes e os rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`) não foram alterados. A entrega está em `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e neste `README.md`.

## Ferramentas de IA e papel de cada uma

| Ferramenta | Papel |
| --- | --- |
| Claude Code, com o modelo Claude Sonnet 5.5 no orquestrador | Conduziu a esteira de agentes descrita abaixo, repassou a cada agente a tarefa da vez e fez os commits por tarefa. Não registrei o modelo usado por cada subagente. |
| Plugin de esteira `mba` para o Claude Code: agente analista | Leu o enunciado, os rastros e o histórico do git e montou o inventário de requisitos, critérios de aceite, fricções entre fontes e candidatos a decisão, com a evidência de cada um. Não escreveu nenhum entregável. |
| Plugin `mba`: agente planejador | Transformou a análise em plano com fases, tarefas e critério de pronto verificável, incluindo o inventário das 16 ADRs (número, data, status, evidência mínima) e as relações entre elas. |
| Plugin `mba`: agente implementador | Escreveu as ADRs, o índice, o HLD e os diagramas C4, uma tarefa por vez, e registrou a evidência de cada critério de pronto. |
| Plugin `mba`: agente revisor | Conferiu cada tarefa contra o plano, o enunciado e as fontes. Reprovou ou aprovou com ressalvas várias vezes; vários dos erros listados abaixo vieram dessas revisões. |
| Plugin `mba`: agente auditor | Conferência final da entrega contra todos os critérios do enunciado, como o avaliador faria. |

As ferramentas abaixo não são IA: serviram para conferir, sem depender de modelo, o que os agentes produziram.

| Ferramenta | Papel |
| --- | --- |
| PlantUML oficial (`plantuml.jar` 1.2026.10) num contêiner Docker `eclipse-temurin:21-jre` | Rodou o mesmo `-checkonly` do avaliador nos arquivos PlantUML de `docs/c4/`, já que não havia Java instalado na máquina. |
| mermaid-cli em Docker (`minlag/mermaid-cli:11.4.2`) | Renderizou o diagrama Mermaid do índice das ADRs para confirmar que o bloco não tem erro de sintaxe. |
| Script de verificação em shell, fora do repositório | Conferiu sem depender da IA: nomes e metadados das ADRs, seções obrigatórias, existência de cada hash (`git cat-file -e`), histórico de cada caminho citado, datas, simetria das relações, índice contra metadados e os três diagramas. |

## Como o trabalho foi organizado

1. **Análise.** Leitura do enunciado, de `contexto/LEIA-ME.md`, dos demais rastros e do `git log` completo. O resultado foi uma lista de candidatos a decisão, cada um com o primeiro registro, os commits que o implementam, se há motivo e alternativas nas fontes, e as fricções entre fontes (por exemplo, a ata de 2022-05-20 contra o Slack de 2023-10-17 sobre o motivo da unificação do banco).
2. **Plano.** Escolha das decisões que viram ADR (16, o teto do enunciado), numeração, datas, status, relações (14 relações em 13 pares de ADRs) e a ordem de produção: ADRs antes do índice, ADRs antes do HLD, C1 compilado cedo, README por último.
3. **Ferramental.** PlantUML em Docker e o script de verificação, testado com uma ADR falsa (hash inexistente, caminho sem histórico, status traduzido) para confirmar que cada checagem falha quando deve.
4. **Conferência do inventário.** Antes de escrever, cada hash do plano foi conferido com `git cat-file -e`, cada caminho com `git log main -- <caminho>` e cada data contra o commit ou o carimbo do rastro.
5. **ADRs, em ordem cronológica.** Decisões de 2019 (monólito, VPS, schema por clínica, e-mail no cron); 2020 (fila no Redis, SMS, interface de canal); 2021 (API v1, Sanctum, AWS, S3, sessão no Redis); 2022 (criptografia de campo, schema único com `tenant_id`, com a divergência entre fontes); 2023 (WhatsApp com fallback, remoção do e-mail). Cada bloco passou por revisão e, quando necessário, correção.
6. **Revisão cruzada das 16 ADRs.** Relações simétricas, datas dentro da janela, consequências sem fonte retiradas e descrições de commits corrigidas.
7. **Índice.** Tabela, linha do tempo e grafo Mermaid em `docs/adrs/README.md`, depois a lista de candidatos avaliados que não viraram ADR, com o motivo de cada um.
8. **C1.** Primeiro diagrama, compilado logo de saída para validar o ferramental.
9. **HLD.** Primeiro objetivo, arquitetura, componentes, fluxos, dados e interfaces; depois escalabilidade, segurança, observabilidade e riscos. Os riscos vieram de achados no código anotados durante as ADRs, conferidos de novo no HEAD, e de achados novos na leitura do código para o HLD.
10. **C2 e C3**, seguidos de uma conferência cruzada entre HLD, os três diagramas e o código do HEAD.
11. **README.**

Um diário de prompts e de erros da IA foi mantido durante todo o trabalho e serviu de base para as duas seções abaixo.

## Prompts

Os blocos abaixo foram copiados do diário. Indico a origem de cada um. Nos prompts gerados pela esteira, a adaptação para este README foi trocar caminhos de arquivos de trabalho e identificadores internos da esteira (numeração de tarefas e de questões em aberto) por descrições, sem mudar o pedido.

**1. Instrução que escrevi para iniciar o trabalho.** Depois do comando `/mba:resolver`, que aciona a esteira analista → planejador → implementador ⇄ revisor → auditor, escrevi (texto literal):

```
usar sempre as opcoes recomendadas de forma automatica até que todo plano seja executado
```

**2. Prompt do orquestrador ao agente analista.** Gerado pelo orquestrador da esteira que acionei; adaptado aqui (caminhos de arquivo trocados por descrição).

```
Analise o desafio deste repositório. O enunciado está congelado numa cópia de trabalho, fora do repositório. Gere a análise seguindo integralmente o seu processo e autoverificação. Na resposta final, seja curto: nº de requisitos/critérios de aceite, e liste separadamente as questões em aberto que BLOQUEIAM o plano (com a suposição padrão de cada uma) e as não bloqueantes.
```

**3. Prompt do orquestrador ao agente planejador.** Gerado pelo orquestrador a partir da minha instrução de adotar as opções recomendadas; adaptado aqui (caminhos de arquivo e numeração das questões em aberto removidos).

```
Gere o plano a partir da análise e do enunciado, seguindo seu processo e autoverificação. Orientação do usuário: adotar as suposições padrão de TODAS as questões em aberto da análise, em especial: retratar produção AWS no C2/HLD com mapeamento dos equivalentes de dev; PoC Scout/Meilisearch vai para descartados; separar S3/sessão Redis, REST/Sanctum, SMS/CanalLembrete, juntar criptografia de campo + cpf_hash, remoção do e-mail como ADR Needs Input, cortar Postgres ou VPS para ficar ≤16; só ADR onde fontes registram decisão; supersedes quando o mecanismo antigo some, amends quando continua vivo. Java não está instalado: planeje validação PlantUML viável (ex.: via Docker) ou registre a limitação. Política de commit: por tarefa (commits feitos pelo orquestrador, não no plano). Na resposta final, seja curto: fases (com marcos/tags), nº de tarefas, decisões principais e a cobertura dos critérios de aceite no formato X/Y.
```

## Erros da IA que foram pegos

Cada item traz o que a IA afirmou, a evidência que derrubou a afirmação e a correção feita. Os comandos citados podem ser rodados neste fork.

1. **Commit errado como evidência da fila de lembretes.**
   - Afirmação: o planejador listou `e4cf1d5` como o commit que sustenta `app/Console/Commands/EnfileirarLembretes.php`.
   - Evidência: `git show --stat e4cf1d5` mexe só em `.env.example`, `docker-compose.yml`, `docker/Dockerfile`, `scripts/deploy.sh` e na configuração do supervisor. `git log --reverse -- app/Console/Commands/EnfileirarLembretes.php` começa em `d79772d`, e o job `app/Jobs/EnviarLembreteAgendamento.php` nasce em `2fb26b9`.
   - Correção: a [ADR-005](docs/adrs/ADR-005-fila-redis-com-worker-para-lembretes.md) cita cada commit pelo que o diff faz: `e4cf1d5` (infraestrutura), `2fb26b9` (job), `d79772d` (comando), `8142e75` (trava contra duplicidade).

2. **Commits errados para a decisão dos anexos no S3.**
   - Afirmação: o planejador listou `72295a3` e `6ac7756` como os commits da decisão de guardar anexos no S3 com URL pré-assinada.
   - Evidência: `git show --stat 72295a3` mexe só em `composer.json`, `docker-compose.yml` (serviço S3 local) e `.env.example`; `6ac7756` é a correção do content-type. O `app/Anexos/ArmazenamentoAnexos.php` com a URL temporária nasce em `1eec607`, e o comando de cópia dos anexos antigos em `220dd2e`.
   - Correção: a [ADR-011](docs/adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md) inclui `1eec607` e `220dd2e` e descreve cada commit pelo seu diff.

3. **Origem errada da classe do canal de e-mail.**
   - Afirmação: o planejador escreveu que `5b4aca3` remove o canal de e-mail "criado em `2187466`".
   - Evidência: `git log --reverse -- app/Lembretes/Canais/EmailCanal.php` começa em `850b301` (2020-03-10, interface de canal). `2187466` (2019-06-04) criou o lembrete por e-mail, antes de existir a classe.
   - Correção: a [ADR-016](docs/adrs/ADR-016-remocao-do-canal-de-email.md) cita `2187466` como origem do lembrete por e-mail e `850b301` como criação da classe.

4. **"Memória de quem não participou" na divergência sobre a unificação do banco.**
   - Afirmação: para preferir a ata ao Slack, o planejador justificou que a mensagem de 2023-10-17 era "memória posterior de quem não participou".
   - Evidência: a lista de participantes da ata (`contexto/atas/2022-05-20-reuniao-tenancy.md`, l.7) inclui Thiago Fonseca, que responde no Slack "sim, a conta caiu bastante depois disso" (`contexto/slack/geral.md`, `[2023-10-17 15:04]`). Dos dois, só Helena Duarte, autora da afirmação sobre o RDS, não estava na reunião.
   - Correção: a seção de divergência da [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id.md) separa os dois: Helena não participou; Thiago participou, e a resposta dele fala da conta que caiu, o efeito colateral que ele mesmo citou na reunião.

5. **Conta errada do atraso máximo do lembrete.**
   - Afirmação: o analista escreveu que, com `tries = 3` e `backoff` de 30, 120 e 300 s, o lembrete leva "até ~7,5 min de atraso antes de ir para `failed_jobs`" (a soma dos três valores).
   - Evidência: `app/Jobs/EnviarLembreteAgendamento.php` (l.17 e l.21) tem `$tries = 3` e `$backoff = [30, 120, 300]`. No Laravel, o valor i da lista vale para a i-ésima nova tentativa; com três execuções há duas esperas (30 s e 120 s), e o 300 s não é usado.
   - Correção: a seção de escalabilidade do [HLD](docs/HLD.md) diz que o job roda no máximo três vezes, com 30 s e 120 s de espera, e que o terceiro valor só valeria numa quarta execução.

6. **Consequência negativa sem fonte na ADR da interface de canal.**
   - Afirmação: o implementador pôs como consequência negativa da [ADR-007](docs/adrs/ADR-007-interface-canal-lembrete.md) que o job grava `lembrete_enviado_em` mesmo quando o canal não envia, e emendou que em 2023 a interface ganhou `aceita()`, sugerindo relação de causa. O texto está no commit `272aa8f` (`git show 272aa8f:docs/adrs/ADR-007-interface-canal-lembrete.md`, l.39).
   - Evidência: nenhum rastro registra esse problema. O commit `16d93d2` e a conversa de 2023-09-12 (`contexto/slack/geral.md`) falam do fallback e do aceite do paciente, não de corrigir o carimbo.
   - Correção: a frase saiu da ADR em `3166168`. A troca do canal único pela cadeia de canais ficou como fato, sem ligação causal. A observação sobre o job foi conferida no HEAD antes de redigir os riscos do HLD e ficou de fora, porque hoje a cadeia de canais lança exceção antes do carimbo quando nenhum canal envia.

7. **Motivo da decisão classificado como custo na ADR da API.**
   - Afirmação: o implementador listou como consequência negativa da [ADR-008](docs/adrs/ADR-008-api-rest-versionada-na-url.md) o "compromisso de não quebrar o contrato da v1" (`git show 3ed6684:docs/adrs/ADR-008-api-rest-versionada-na-url.md`, l.42).
   - Evidência: em `contexto/slack/arquitetura.md`, `[2021-02-17 10:10]` e `[10:11]`, Beatriz Nogueira apresenta o compromisso como o motivo da proposta ("então a gente não pode quebrar contrato"), e ele valeria para qualquer forma de versionar. Nenhuma fonte o trata como custo.
   - Correção: a consequência saiu em `3166168`; o compromisso continua como motivo, na descrição da opção escolhida.

8. **Data da ADR do monólito.**
   - Afirmação: o planejador datou a ADR do monólito Laravel com Blade em 2019-04-02, a data da ata do kickoff, e registrou que todas as datas do inventário estavam conferidas.
   - Evidência: `git log -1 --date=short --format=%ad c5c258b` e o mesmo para `92b00f0` dão 2019-04-01. A janela da decisão começa no primeiro registro (discussão ou commit, o que vier antes), e os commits vêm um dia antes da ata.
   - Correção: a [ADR-001](docs/adrs/ADR-001-monolito-laravel-com-blade.md) tem data 2019-04-01 e explica no contexto que a ata do dia seguinte registra a mesma escolha como "Decidido".

## Como navegar a entrega

Ordem sugerida de leitura:

1. **Este README**, para entender como a entrega foi produzida.
2. **[`docs/adrs/README.md`](docs/adrs/README.md)**: índice das 16 ADRs com status e data, linha do tempo por ano, grafo Mermaid das relações (supersedes, amends, depends on, relates to) e a lista de candidatos avaliados que não viraram ADR, com o motivo.
3. **As ADRs em `docs/adrs/`**, de [ADR-001](docs/adrs/ADR-001-monolito-laravel-com-blade.md) a [ADR-016](docs/adrs/ADR-016-remocao-do-canal-de-email.md), em ordem cronológica. Cada uma tem contexto, opções consideradas, decisão, consequências e evidências (hashes, caminhos e rastros). O que as fontes não registram aparece como Needs Input. A [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id.md) tem a seção de divergência entre a ata e o Slack.
4. **[`docs/HLD.md`](docs/HLD.md)**: a arquitetura de hoje, com containers de produção e de desenvolvimento, componentes, fluxos, modelo de dados, interfaces, escalabilidade, segurança, observabilidade e riscos. Os riscos e problemas vistos no código estão aqui, e não nas ADRs.
5. **Os diagramas C4 em `docs/c4/`**, no mesmo estado do HLD:
   - [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml): contexto (pessoas e sistemas externos);
   - [`docs/c4/horalis-c2.puml`](docs/c4/horalis-c2.puml): containers, com a tecnologia ou o protocolo de cada relação;
   - [`docs/c4/horalis-c3.puml`](docs/c4/horalis-c3.puml): componentes do container da aplicação.

   Para compilar: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`.
