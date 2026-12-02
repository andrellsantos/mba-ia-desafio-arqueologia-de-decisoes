# ADR-011: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), na conversa do canal #arquitetura com Thiago Fonseca (infra) e Juliana Prado (desenvolvedora), que dividiram a implementação
- **Relações:**
  - depends on [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md)

## Contexto

Em 2019, exames e documentos enviados pela recepção ficavam no disco local do servidor, no diretório storage/app/anexos (disco `anexos` do `config/filesystems.php`), e o download passava pelo Laravel em `GET /anexos/{id}`, que conferia o login antes de entregar o arquivo (`docs/ARQUITETURA.md`, l.55).

Já na AWS (ADR-010), Thiago Fonseca subiu "a segunda instância da aplicação atrás do balanceador" no fim do dia 2021-08-09 (`contexto/slack/arquitetura.md`, `[2021-08-10 09:12]`). Na manhã seguinte, uma clínica relatou que "o anexo sumiu": o exame enviado de manhã dava 404, e Marcos Teixeira reproduziu o erro "uma vez sim uma vez não" (`[2021-08-10 10:40]` e `[2021-08-10 10:42]`). Juliana Prado explicou: "anexo vai pra storage/app/anexos, disco local do servidor. upload caiu numa instância e o download na outra" (`[2021-08-10 10:45]`). O CTO mandou tirar a segunda instância "por enquanto", e a produção voltou a uma instância "até resolver" (`[2021-08-10 10:50]` e `[2021-08-10 10:51]`).

## Opções consideradas

1. **Anexos no S3, download por URL pré-assinada que expira em poucos minutos, sem arquivo público** (escolhida; `[2021-08-10 11:05]`).

**Needs Input:** quais outras formas de guardar os anexos com mais de uma instância foram avaliadas, se alguma, e por que foram descartadas. A conversa registra só a decisão. Quem poderia responder: Rafael Lima, Thiago Fonseca ou Juliana Prado.

## Decisão

"anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (Rafael Lima, `[2021-08-10 11:05]`). Thiago Fonseca criaria "o bucket com bloqueio de acesso público e criptografia, e uma role pra aplicação só com put/get nele" (`[2021-08-10 11:08]`), e avisou em 2021-08-12 que bucket e role estavam prontos em produção (`[2021-08-12 10:15]`).

A implementação:

- `72295a3` (2021-08-10, Thiago Fonseca), "disco s3 e serviço s3 local no compose": acrescenta o pacote league/flysystem-aws-s3-v3 ao `composer.json`; no `docker-compose.yml`, cria o serviço `s3` com a imagem do MinIO e o serviço `s3-bucket`, que cria o bucket `horalis-anexos` com o cliente do MinIO; no `.env.example`, aponta as variáveis `AWS_*` para esse serviço local.
- `1eec607` (2021-08-11, Juliana Prado), "anexos no s3 com url temporária": cria `app/Anexos/ArmazenamentoAnexos.php`, que grava cada arquivo no disco `s3` com uma chave de objeto por clínica e agendamento (o prefixo tenants, o id da clínica, agendamentos, o id do agendamento e um uuid com a extensão do arquivo) e gera a URL temporária com validade de 10 minutos; o download em `app/Http/Controllers/AnexoController.php` deixa de entregar o arquivo do disco `anexos` e passa a redirecionar para essa URL; o disco `s3` do `config/filesystems.php` ganha `endpoint_publico` (`AWS_PUBLIC_ENDPOINT`), usado para gerar as URLs com outro endereço.
- `220dd2e` (2021-08-12, Thiago Fonseca): comando `anexos:migrar-para-s3` (`app/Console/Commands/MigrarAnexosParaS3.php`), que copia cada arquivo do disco `anexos` para o S3 e atualiza o caminho no banco, com opção `--dry-run`.
- `6ac7756` (2021-08-24, Juliana Prado), "content-type dos anexos": o upload passa a gravar o objeto com o tipo do arquivo (`ContentType`).
- `d7a7363` (2022-08-09, Thiago Fonseca), "remove comandos de migração já executados": apaga o comando de cópia e o disco `anexos` do `config/filesystems.php`.

A cópia e a volta da segunda instância foram registradas em 2021-08-18: "anexos copiados (uns 41 mil arquivos), sessão no redis, duas instâncias de volta no balanceador" (`[2021-08-18 08:50]`). Juliana conferiu as contagens e apagou os arquivos do disco local no dia seguinte (`[2021-08-18 10:05]` e `[2021-08-19 11:40]`).

No código atual, `app/Anexos/ArmazenamentoAnexos.php` continua usando o disco `s3` com URL temporária de 10 minutos, e o `config/filesystems.php` mantém o `endpoint_publico`. O serviço S3 local de desenvolvimento citado na conversa de 2021 como "minio no compose de dev" (`[2021-08-10 11:12]`) hoje é outro: `23ac85a` (2025-07-08, Thiago Fonseca) trocou o MinIO pela imagem adobe/s3mock no `docker-compose.yml`, com o bucket criado na subida do serviço. Nenhuma fonte registra o motivo dessa troca.

## Consequências

### Positivas

- Com os anexos no S3, a produção voltou a ter duas instâncias no balanceador (`[2021-08-18 08:50]`), e o upload e o download funcionaram alternando a instância: "testei upload e download alternando instância, tudo ok" (Marcos Teixeira, `[2021-08-18 10:02]`).

### Negativas

**Needs Input:** as fontes não registram custo, problema ou concessão atribuídos à ida dos anexos para o S3. Quem poderia responder: Thiago Fonseca ou Juliana Prado.

## Evidências

- `contexto/slack/arquitetura.md` `[2021-08-10 09:12]` a `[2021-08-10 11:12]`: segunda instância, anexo com 404, explicação, decisão e divisão do trabalho; `[2021-08-12 10:15]` a `[2021-08-19 11:40]`: bucket pronto, cópia dos arquivos, duas instâncias de volta e limpeza do disco local.
- `docs/ARQUITETURA.md`, l.55: anexos no disco local em 2019.
- `72295a3` (2021-08-10, Thiago Fonseca): "disco s3 e serviço s3 local no compose".
- `1eec607` (2021-08-11, Juliana Prado): "anexos no s3 com url temporária".
- `220dd2e` (2021-08-12, Thiago Fonseca): "comando para migrar anexos locais para o s3".
- `6ac7756` (2021-08-24, Juliana Prado): "content-type dos anexos".
- `d7a7363` (2022-08-09, Thiago Fonseca): "remove comandos de migração já executados".
- `23ac85a` (2025-07-08, Thiago Fonseca): "bucket criado na subida do s3 local" (troca do MinIO pelo s3mock no ambiente de desenvolvimento).
- `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`, `docker-compose.yml`: estado atual.
