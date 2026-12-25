Welcome to the BTA-Brainless wiki!

Brainless is a game AI library for [Better Than Adventure](https://betterthanadventure.net): layered drives, GOAP planning, tasks and a tick loop. Its game AI is deterministic and uses no generative AI or neural networks; the optional provider clients are separate packages.

## Guide

- [Agent](Agent) — the tick loop, `Snapshot`, and wiring an agent to a mob
- [Temperament and drives](Temperament-and-Drives) — `Temperament`, `CompiledTemperament`, `Psyche`, `Drive`, `Proposal`
- [GOAP](GOAP) — `Goal`, `GoapState`, `GoapAction`, `GoapPlanner` and action sources
- [Tasks](Tasks) — task lifecycle, `TaskController`, flow combinators, behaviours and `MoveTo`
- [Pathfinding](Pathfinding) — `MobNavigator`, `MobBody` and walk validation
- [Smart objects](Smart-Objects) — nearby interactables as GOAP actions
- [Finite state machine](Finite-State-Machine) — standalone FSM utility
- [LLM providers](LLM-Providers) — OpenAI-compatible chat client, presets, tool calls, provider metadata, sync/async tool loop and configuration
- [SystemOne](SystemOne) — external classifier provider

The library ships an example mob in the `example` package (`ExampleAgent`, `ExampleZombie`); see the repository `README.md` for the package layout and build commands.
