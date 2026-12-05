# Soccer Tournament Simulator

A C# console app that plays out a full soccer tournament: every team meets every other team once, each match is simulated action by action, and a leaderboard and bracket are printed at the end.

I wrote it in 2023 as a code assignment for a job application. The brief was the simulation itself; the goal on my side was to keep it small, testable and easy to extend.

## How it works

- **Pairings:** `RoundRobinPairingsGenerator` builds the schedule, so the pairing rule can be swapped behind `IPairingsGenerator`.
- **Matches:** goalkeepers, defenders, midfielders and forwards act by role. Short and long passes, dribbles and shots are met by tackles, interceptions and saves.
- **Outcomes:** `InteractionSimulator` resolves every action against the reaction as probabilities, with an injected `Random` so results can be reproduced in tests.
- **Scores and standings:** match, tournament and leaderboard state live in separate managers that raise events, and the console printers only listen.
- **Teams:** come from `ITeamDatabase`. `MockTeamDatabase` generates sample teams; a real data source would replace it.

## Run it

Needs the .NET 7 SDK.

```bash
git clone https://github.com/AntreasKouloumis/Soccer-Tournament-Simulator.git
cd Soccer-Tournament-Simulator/SoccerTournamentSimulator
dotnet run
```

## Tests

MSTest unit tests cover pairings, match and tournament scores, ball possession, interactions, players, teams and leaderboards.

```bash
dotnet test
```
