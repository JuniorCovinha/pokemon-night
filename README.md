# Pokémon Night

[Leia em português](#português)

A browser-based tool for organizing casual Pokémon TCG events. Assign decks, run a knockout bracket, or manage a Swiss tournament for 4–16 players.

## What you can do

- **Deck Draw (Sorteio):** assign decks to players at random and run a single-elimination bracket.
- **Championship (Campeonato):** register players and decks, generate Swiss pairings, record results, and follow standings as the rounds progress.
- **Correct results:** reopen the most recently closed Swiss round with a reason. The event log keeps before-and-after snapshots of changes.
- **Search for cards:** the catalog looks up cards through TCGdex in Portuguese, falls back to English, and can use PokéAPI and local data when needed.

## Engineering highlights

- **Swiss pairing:** a memoized search finds pairings that avoid rematches and repeat byes and minimize score differences between opponents. If no valid pairing exists, the app keeps the current event unchanged.
- **Testable rules:** tournament logic lives in `src/services/`, separate from the React UI. The reducer in `src/contexts/` delegates to those services, and standings are derived from confirmed results.
- **Automated tests:** Vitest covers deck assignment, bracket progression, Swiss pairings, standings, and result corrections. Start with [Swiss pairing tests](src/services/swissPairingService.test.ts) or [round audit tests](src/services/roundAudit.test.ts).

**Stack:** React, TypeScript, Vite, Tailwind CSS, React Router, and Vitest.

## Run locally

Use Node.js 24 LTS and npm.

```bash
git clone https://github.com/JuniorCovinha/pokemon-night.git
cd pokemon-night
npm ci
npm run dev
```

Open the local URL printed by Vite. To try a full Swiss flow, choose **Campeonato**, register four sample players, generate the first round, record the results, and check the standings.

| Command | Purpose |
| --- | --- |
| `npm run test` | Run the Vitest suite |
| `npm run lint` | Run ESLint |
| `npm run build` | Type-check and build for production |

**Current limits:** Events and the audit log are held in memory. Reloading the page loses the event. Export/import and automatic Top Cut generation after Swiss rounds are not implemented. This is an unofficial fan project that uses local tournament rules, not an official Play! Pokémon tournament tool.

## Português

Pokémon Night é um app de navegador para organizar campeonatos casuais de Pokémon TCG. No **Sorteio**, você distribui decks e monta uma chave eliminatória. No **Campeonato**, cadastra de 4 a 16 jogadores, gera rodadas suíças, registra resultados e acompanha a classificação.

O pareamento suíço evita revanches e byes repetidos e busca confrontos entre jogadores com pontuações próximas. A última rodada encerrada pode ser reaberta com justificativa, e o histórico guarda o antes e o depois das correções. As regras ficam separadas da interface React e são cobertas por testes com Vitest.

Pra rodar, siga os [comandos de instalação](#run-locally). O evento fica na memória: recarregar a página perde os dados. Ainda não há exportação/importação nem geração automática de Top Cut após o Suíço. É um projeto de fã, sem vínculo com o Play! Pokémon.
