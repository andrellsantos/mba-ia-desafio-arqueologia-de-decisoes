# ADR-013: Criptografia de CPF e notas clínicas campo a campo, com hash do CPF para a busca

- **Status:** Accepted
- **Data:** 2022-05-03
- **Decisores:** Rafael Lima (CTO), que respondeu à DPO em 2022-05-04 confirmando o que seria feito, com cópia para Helena Duarte (CEO). A orientação é de Paula Mendes, encarregada de dados (DPO) da consultoria externa
- **Relações:** nenhuma declarada nesta ADR

## Contexto

Desde 2019 cada clínica tinha o seu schema no PostgreSQL (ADR-003). Depois do deploy travado de 2022-04-12 (`docs/postmortems/2022-04-12-deploy-travado.md`), a equipe passou a avaliar guardar os dados de todas as clínicas juntos e consultou a DPO. A resposta dela, por e-mail em 2022-05-03 (`contexto/emails/2022-05-03-dpo-criptografia.md`), diz que a unificação "não é proibido, mas muda o nível de proteção" que vinha da separação (l.14), e traz quatro orientações:

1. CPF e conteúdo das notas clínicas gravados já criptografados pela aplicação, campo a campo, de modo que "quem olhar diretamente a tabela vê apenas um texto embaralhado" (l.16-17).
2. A criptografia de disco do banco na AWS "deve continuar", mas não basta: protege contra alguém levar o disco ou um backup, e não contra acesso pela aplicação nem contra consultas (l.19-20).
3. A busca por CPF precisa continuar funcionando. Como o CPF criptografado não pode ser pesquisado diretamente, a DPO sugere guardar ao lado dele um hash com chave secreta, que dá sempre o mesmo resultado para o mesmo CPF; a chave desse cálculo "deve ficar separada do banco" (l.22-23).
4. Unificar só depois que a criptografia estiver em produção e os dados existentes convertidos; a DPO desaconselha fazer as duas coisas ao mesmo tempo e também "criptografar depois" (l.25-26).

O e-mail recomenda ainda atualizar o relatório de impacto (RIPD) de 2021, manter testes automatizados de isolamento entre clínicas e restringir o acesso direto ao banco de produção (l.28-32).

## Opções consideradas

1. **Criptografia de CPF e notas clínicas pela aplicação, campo a campo, com um hash com chave do CPF para a busca** (escolhida): orientações 1 e 3 do e-mail.
2. **Ficar só com a criptografia em repouso do banco gerenciado**, que já estava ativa. Descartada pela DPO: ela "protege contra outro tipo de risco (alguém levar o disco ou um backup)" e "Não protege contra acesso pela aplicação nem contra consultas"; com tudo numa base só, uma consulta mal escrita que traga registros de outra clínica mostra os dados em texto claro (e-mail, l.20).
3. **Unificar a base primeiro e criptografar depois, ou fazer as duas coisas ao mesmo tempo.** Descartada pela DPO (orientação 4, l.26). Rafael Lima respondeu que a criptografia viria "antes de qualquer unificação" (l.52).

## Decisão

Em 2022-05-04, Rafael Lima respondeu à DPO: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu" (e-mail, l.52). No mesmo dia encaminhou a resposta à equipe, resumindo: "CPF e notas clínicas criptografados campo a campo + hash do CPF para busca, e só depois disso a gente mexe na estrutura do banco" (l.65). A data desta ADR é a da orientação da DPO (2022-05-03), que deu origem à decisão; a resposta que a confirma é do dia seguinte.

A reunião de 2022-05-20 registrou a forma como condição para a unificação: `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel, coluna `cpf_hash` (HMAC-SHA256 com chave própria) para a busca e dados existentes convertidos em todos os schemas (`contexto/atas/2022-05-20-reuniao-tenancy.md`, l.64-70).

A implementação veio nestes commits:

- `1be1d22` (2022-05-10, Rafael Lima), "criptografia de cpf e notas clínicas": cast `encrypted` no `cpf` de `app/Models/Paciente.php`, que também passa a esconder o `cpf` quando o model é serializado, e nas `notas_clinicas` de `app/Models/Agendamento.php`; migration que muda a coluna `cpf` para `text` nos schemas das clínicas (`database/migrations/tenant/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`); campo de notas clínicas no formulário de agendamento e na ficha do paciente. O mesmo commit acrescenta um botão de agendar na ficha do paciente e troca `Carbon` por `CarbonImmutable` em `app/Http/Controllers/AgendamentoController.php`.
- `98ff77d` (2022-05-12, Juliana Prado), "busca de paciente por cpf com hash": `app/Criptografia/HashCpf.php` calcula o HMAC-SHA256 dos dígitos do CPF com a chave `cpf_hash_key` de `config/app.php`, lida da variável de ambiente `CPF_HASH_KEY`; coluna `cpf_hash` com índice (`database/migrations/tenant/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`); o model `Paciente` recalcula o hash ao salvar quando o CPF muda; rota e formulário de busca por CPF no painel (`app/Http/Controllers/PacienteController.php`, `routes/web.php`).
- `1896d92` (2022-05-17, Rafael Lima), "comando para criptografar dados existentes": comando `pacientes:criptografar` (`app/Console/Commands/CriptografarDadosPacientes.php`), que percorre os schemas das clínicas, criptografa o CPF e as notas clínicas gravados em texto claro, preenche o `cpf_hash` e pula o que já está criptografado.
- `0b019de` (2022-05-24, Marcos Teixeira), "criptografia de campos e busca por cpf": `tests/Feature/CriptografiaTest.php` confere que o CPF gravado na tabela difere do digitado, que o model o devolve legível e que o `cpf_hash` é preenchido; `tests/Unit/HashCpfTest.php` cobre o hash (pontuação ignorada, dependência da chave, CPF vazio).

Na reunião de 2022-05-20, a ata registra: "Os casts e o `cpf_hash` já estão em produção desde 17/05 (Rafael e Juliana). Falta confirmar que o comando de conversão rodou em todos os schemas sem pendência" (l.72); a confirmação ficou com Juliana Prado, com prazo em 2022-05-27 (l.78). As fontes não registram essa confirmação.

No código atual, os casts continuam em `app/Models/Paciente.php` e `app/Models/Agendamento.php`, e `app/Criptografia/HashCpf.php` continua com o mesmo cálculo. As duas migrations saíram de `database/migrations/tenant` para `database/migrations` na unificação (`08fab1a`, ADR-014).

## Consequências

### Positivas

- O CPF e as notas clínicas ficam ilegíveis para quem lê a tabela diretamente; só a aplicação, com a chave, consegue ler (e-mail, l.17). O teste de `0b019de` confere isso para o CPF.
- A busca por CPF continua funcionando, pelo `cpf_hash` (e-mail, l.23; `98ff77d`).
- A criptografia em produção era a condição para começar a unificação dos dados das clínicas (ata, l.66), que está na ADR-014.

### Negativas

- O CPF criptografado não pode ser pesquisado diretamente (e-mail, l.23); a busca depende do `cpf_hash` e de uma segunda chave, que a DPO pede para guardar fora do banco, como a chave de criptografia (l.23).
- Os dados gravados antes precisaram de um comando de conversão rodado em todos os schemas, e a reunião de 2022-05-20 ainda tinha de confirmar que ele rodara sem pendência (ata, l.72).

## Evidências

- `contexto/emails/2022-05-03-dpo-criptografia.md`: e-mail da DPO de 2022-05-03 (l.5-40, orientações nas l.16-26), resposta de Rafael Lima de 2022-05-04 (l.44-57, decisão na l.52) e encaminhamento à equipe (l.59-65).
- `contexto/atas/2022-05-20-reuniao-tenancy.md` (reunião de 2022-05-20), l.64-72 e l.78: condição para a unificação, estado em produção e confirmação pendente.
- `docs/postmortems/2022-04-12-deploy-travado.md`: incidente que levou à avaliação do modelo de multi-tenancy.
- `1be1d22` (2022-05-10, Rafael Lima): "criptografia de cpf e notas clínicas".
- `98ff77d` (2022-05-12, Juliana Prado): "busca de paciente por cpf com hash".
- `1896d92` (2022-05-17, Rafael Lima): "comando para criptografar dados existentes".
- `0b019de` (2022-05-24, Marcos Teixeira): "criptografia de campos e busca por cpf".
- `08fab1a` (2022-06-09, Marcos Teixeira): move as migrations das clínicas para `database/migrations`.
- `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `config/app.php`: estado atual.
