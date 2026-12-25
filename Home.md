Welcome to the BTA-Brainless wiki!

Brainless is a game AI library for [Better Than Adventure](https://betterthanadventure.net): layered drives, GOAP planning, tasks and a tick loop. It has nothing to do with generative AI or neural networks.

## Guide

- [Agent](Agent) — the tick loop, `Snapshot`, and wiring an agent to a mob
- [Temperament and drives](Temperament-and-Drives) — `Temperament`, `CompiledTemperament`, `Psyche`, `Drive`, `Proposal`
- [GOAP](GOAP) — `Goal`, `GoapState`, `GoapAction`, `GoapPlanner` and action sources
- [Tasks](Tasks) — task lifecycle, `TaskController`, flow combinators, behaviours and `MoveTo`
- [Pathfinding](Pathfinding) — `MobNavigator`, `MobBody` and walk validation
- [Smart objects](Smart-Objects) — nearby interactables as GOAP actions
- [Finite state machine](Finite-State-Machine) — standalone FSM utility
- [SystemOne](SystemOne) — external classifier provider

The library ships an example mob in the `example` package (`ExampleAgent`, `ExampleZombie`); see the repository `README.md` for the package layout and build commands.
