GOAP plans a sequence of actions that turns a start state into one where the goal is satisfied. The planner is pure and headless; each action also knows how to build the `Task` that performs it.

## GoapState

A map of string keys to floats, with optional ranges.

```java
GoapState state = new GoapState()
    .range("targetDist", 0f, 1f) // declare ranges before setting values
    .set("targetDist", 0.8f)
    .add("something", 0.1f);
```

- Values are rounded to two decimals and clamped to their declared range by `set`.
- `get(key)` returns `0f` for a key that was never set. This is how planner-only effect keys (for example `attacked`) work: they are absent from the initial snapshot and introduced by actions.
- `copy()` copies values and ranges; `toKey()` produces the canonical key the planner uses to detect repeated states.

## Goal

```java
Goal goal = Goal.of(s -> s.get("attacked") >= 1f, world);
Goal cheaper = Goal.of(s -> s.get("safe") >= 1f, s -> s.get("safe") >= 1f ? 0.0 : 10.0, world);
```

A `Goal(Predicate<GoapState> satisfied, ToDoubleFunction<GoapState> heuristic, GoapState start)`. The two-argument factory defaults the heuristic to `0`.

## GoapAction

An action carries its planner view and its task builder in one place.

```java
static final Fact TARGET_DIST = Fact.of("targetDist");

GoapAction approach = new GoapAction(
    "approach",
    s -> s.get(TARGET_DIST.key()) > 0.05f,                        // precondition
    s -> s.set(TARGET_DIST.key(), Math.max(0f, s.get(TARGET_DIST.key()) - 0.4f)), // effect
    s -> 1.0,                                                     // cost
    body -> new Approach(body, ExampleLog.LOGGER));              // task builder
```

- `canApply(state)` checks the precondition.
- `apply(state)` returns a new state with the effect applied (the input is not mutated).
- `cost(state)` gives the step cost.
- `createTask(body)` builds a fresh `Task` for the `MobBody` the agent holds. There is no id-to-task switch: an action cannot be planned without a task to run it.
- `withTask(otherTask)` returns the same planner specification paired with a different task builder, so a specialised job can reuse an action's spec with its own task.

## GoapPlanner

The planner is stateless.

```java
GoapPlanner planner = new GoapPlanner();
Optional<List<GoapAction>> plan = planner.compute(goal, availableActions);
```

- `compute(goal, actions)` runs A* from `goal.start()` over the given candidate actions (a `null` or empty collection yields an empty plan).
- Two different actions sharing an id in the candidate list throw `IllegalArgumentException`; the same action reference repeated is collapsed.
- The returned list is ordered from first action to last; an empty list means the goal already holds in the start state; `Optional.empty()` means no plan exists.

## Action sources

Actions reach the agent through a `GoapActionSource`: a functional interface `(GoapState world) -> List<GoapAction>` evaluated each time the agent plans.

```java
Agent agent = new Agent(psyche, mob, planner, goals, timer, world -> ACTIONS);
agent.addActionSource(world -> nearbySmartObjectActions()); // composes another source
```

- Static action lists are sources.
- `AgentMob` automatically adds the actions of nearby smart objects (see [Smart objects](Smart-Objects)).
- The agent's world is the snapshot converted to a `GoapState`; the same state is passed to `DriveGoals` and every source.
