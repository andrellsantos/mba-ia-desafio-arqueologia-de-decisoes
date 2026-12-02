# ADR-003: Isolamento dos dados com um schema por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (CEO), Rafael Lima (CTO) e Juliana Prado (desenvolvedora), a partir da orientação do advogado da empresa (Dr. Otávio)
- **Relações:**
  - superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id.md)

## Contexto

O sistema ia guardar dados de saúde de pacientes de várias clínicas no mesmo banco PostgreSQL. No kickoff técnico de 2019-04-02, a CEO levou a orientação do advogado da empresa: como a LGPD trata dados de saúde como sensíveis, isolar os dados de cada clínica "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, l.55).

## Opções consideradas

1. **Um schema por clínica no mesmo banco** (escolhida): cada clínica ganha um schema `clinica_<slug>` com as mesmas tabelas, e a aplicação aponta para o schema certo em cada requisição (ata, l.57). Com schemas separados, uma consulta esquecida não enxerga outra clínica (ata, l.60).
2. **Banco único com uma coluna `clinica_id` em cada tabela, filtrando por ela nas consultas.** Descartada pelo risco de vazamento entre clínicas: "basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata, l.59-60).

## Decisão

Cada clínica tem o seu schema `clinica_<slug>`. O schema `public` guarda só o que é comum: a tabela `tenants` (as clínicas e o nome do schema de cada uma) e a `users` (`docs/ARQUITETURA.md`, l.23-26). A implementação veio em etapas:

- `3b304c1` (2019-05-06): tabela `tenants` e a classe `app/Tenancy/GerenciadorSchemas.php`, que cria o schema;
- `7a4da6a` (2019-05-08): o middleware `app/Http/Middleware/DefinirSchemaTenant.php` pega a clínica do usuário logado e troca o `search_path` da conexão; as migrations das tabelas da clínica vão para `database/migrations/tenant`;
- `797ec44` (2019-05-10): comando `tenants:migrate` (`app/Console/Commands/TenantsMigrate.php`), que roda essas migrations em todos os schemas;
- `47031f4` (2019-05-17): comando `tenants:criar` (`app/Console/Commands/CriarTenant.php`), que cria o registro, o schema e o usuário admin de uma clínica nova.

## Consequências

### Positivas

- Os dados de saúde de uma clínica nunca ficam na mesma tabela que os de outra, então um filtro esquecido numa consulta não mostra paciente de outra clínica (`docs/ARQUITETURA.md`, l.28; ata, l.60).

### Negativas

- O CTO apontou na própria reunião que seria preciso rodar as migrations em todos os schemas e criar o schema de cada clínica nova (ata, l.62); daí os comandos `tenants:migrate` e `tenants:criar`.
- Migration de tabela da clínica colocada na pasta errada cria a tabela só no `public` "e a tela quebra" (`docs/ARQUITETURA.md`, l.37).
- Em 2022-04-12, com 380 clínicas, o `tenants:migrate` de uma release levou cerca de 5h30, schema por schema, e as clínicas ainda não migradas ficaram com erro 500 no painel e no app durante a execução (`docs/postmortems/2022-04-12-deploy-travado.md`). A troca deste modelo pelo schema único com `tenant_id` está na ADR-014.

## Evidências

- `contexto/atas/2019-04-02-kickoff-tecnico.md` (reunião de 2019-04-02), l.55-62: orientação do advogado, decisão, alternativa descartada e consequência prevista.
- `docs/ARQUITETURA.md`, l.21-37: descrição do modelo em julho de 2019.
- `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`: implementação (maio de 2019).
- `docs/postmortems/2022-04-12-deploy-travado.md`: incidente de 2022 com o `tenants:migrate` em 380 schemas.
