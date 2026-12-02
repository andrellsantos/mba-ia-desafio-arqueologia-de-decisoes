# ADR-001: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora) e Helena Duarte (CEO), participantes do kickoff técnico
- **Relações:** nenhuma declarada nesta ADR

## Contexto

A Horalis começou como um MVP para três clínicas parceiras, com prazo de três meses e uso em produção no começo de julho de 2019. A CEO tratou o prazo como inegociável, porque a primeira mensalidade das parceiras começava a contar em julho (`contexto/atas/2019-04-02-kickoff-tecnico.md`, l.20-28). O escopo era agenda, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório mensal. App para o paciente ficou fora do MVP (mesma ata, l.22-30).

A data desta ADR é 2019-04-01, a dos commits `c5c258b` (projeto inicial em Laravel 5.8) e `92b00f0` ("remove frontend do skeleton, vamos de blade puro"). A ata do kickoff, do dia seguinte (2019-04-02), registra a mesma escolha como "Decidido", junto com os motivos e a alternativa descartada.

## Opções consideradas

1. **Monólito em PHP com Laravel e telas renderizadas no servidor em Blade, sem front-end separado** (escolhida). Motivos registrados na ata (l.36-40): o time (Rafael e Juliana) domina PHP e Laravel e já entregou projetos assim; com três meses de prazo não há espaço para aprender stack nova nem para manter dois projetos (API e front); as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.
2. **Back-end em Node com uma SPA em React.** Descartada porque ninguém do time tinha experiência real com essa combinação e o prazo do MVP não comportava a curva de aprendizado (ata, l.42-43).

## Decisão

Um único projeto Laravel serve o painel da clínica, com cada tela como uma view Blade e sem build de JavaScript. O commit `c5c258b` cria o projeto (`composer.json` com Laravel 5.8, `routes/web.php`) e o `92b00f0`, no mesmo dia, apaga o front-end que vinha no skeleton: `package.json`, `webpack.mix.js`, os arquivos de `resources/js` e o componente Vue de exemplo. O documento de arquitetura de julho de 2019 descreve o resultado: "um monólito Laravel (5.8) com as telas renderizadas no servidor em Blade. Não existe front-end separado nem build de JavaScript" (`docs/ARQUITETURA.md`, l.11).

Em 2021, quando o app do paciente entrou no escopo, Beatriz Nogueira perguntou se "hoje tudo é Blade", o CTO confirmou, e a API foi criada dentro do mesmo monólito, em `routes/api.php` (ADR-008; `contexto/slack/arquitetura.md`, `[2021-02-17 10:02]` e `[2021-02-17 10:03]`).

## Consequências

### Positivas

- O MVP foi construído na stack que o time já dominava, num projeto só, que é o que a ata usa como motivo (l.38-39). O MVP entrou no ar para as três parceiras em 2019-07-01 (`contexto/slack/arquitetura.md`, `[2019-07-01 09:00]`).
- Sem build de JavaScript: cada tela é uma view Blade e o visual vem de um CSS simples (`docs/ARQUITETURA.md`, l.11).

### Negativas

- A ata registra a ressalva do CTO de que a escolha poderia ser revista "se houver app ou front mais rico, mas não agora" (l.43).

## Evidências

- `c5c258b` (2019-04-01, Rafael Lima): "projeto inicial (laravel 5.8)"; cria `composer.json` e `routes/web.php`.
- `92b00f0` (2019-04-01, Rafael Lima): "remove frontend do skeleton, vamos de blade puro"; remove `package.json` e `webpack.mix.js`.
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, l.34-43: decisão, motivos e alternativa descartada.
- `docs/ARQUITETURA.md`, l.11: descrição do monólito em Blade em julho de 2019.
- No HEAD, o `composer.json` declara Laravel 10 e as telas do painel continuam em `resources/views`.
