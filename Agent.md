An `Agent` is one brain. Its `tick` takes a `Snapshot` of what the body senses, updates the psyche, re-plans on a timer, and advances the current task.

## One tick

1. `psyche.apply(snapshot.values())` — every declared temperament input must be present and no unknown fact is accepted.
2. If the update timer elapses: select a drive, ask `DriveGoals` for a `Goal`, ask the `GoapPlanner` for a plan over the available actions, and start the plan as a `Sequence` of tasks.
3. Advance the current task on the `TaskController`. Finishing or failing the plan clears the drive and plan.

`Agent.tick(snapshot)` returns a `TickResult`:

- `planning()`: `SKIPPED_TIMER`, `NO_DRIVE`, `SAME_DRIVE`, `NO_GOAL`, `NO_PLAN`, `BLOCKED`, `PLANNED`
- `task()`: `NONE`, `RUNNING`, `COMPLETED`, `FAILED`, `CANCELLED`
- `activatedPlan()`: the `Plan(drive, actions)` started this tick, if any

## Drive selection

`Agent` picks the highest-priority `Proposal` at or above its floor; otherwise it falls back to the configured drive.

```java
new Agent(psyche, body, planner, goals, timer, actionSource)
    .minPriority(0.30)          // Agent.DEFAULT_MIN_PRIORITY
    .fallbackDrive(WANDER)
    .addActionSource(world -> extraActions);
```

- `minPriority(double)` defaults to `0.30`.
- `fallbackDrive(Drive)` may be `null` (no fallback: `NO_DRIVE`).
- `body` is the `MobBody` each action's task acts on; it may be `null` when no action needs one.
- `actionSource` is a `GoapActionSource` (`GoapState world -> List<GoapAction>`). Static actions are simply a source; `AgentMob.agent()` adds the nearby smart-object actions with `addActionSource`.
- `cancelCurrent()` cancels the current task (it receives `CANCELLED`) and clears the active drive and plan; the next re-think can plan again. Adapters use it when replacing an agent, for example on a job change.

## Snapshot and facts

A `Snapshot` holds every fact sensed this tick. Values feed the `Psyche`; the same names seed the planner's world state.

```java
Snapshot snapshot = Snapshot.builder()
    .set(AgentMob.HEALTH, healthFraction())
    .set(AgentMob.TARGET_DIST, targetDistance())
    .range(AgentMob.TARGET_DIST, 0f, 1f) // planner range, applied before the value
    .build();

agent.tick(snapshot);
```

- Sensed facts are declared once as `Fact` constants (`Fact.of("hunger")`, or `AgentMob.HEALTH`, `AgentMob.TARGET_DIST`). Use the same `Fact` for the temperament input and the planner state key.
- Every input declared on the temperament must be present in the snapshot, and unknown facts are rejected with `IllegalArgumentException`.
- Facts that exist only inside the planner as action effects (for example `attacked`) are not part of the snapshot and read as `0` until an action sets them.

`Snapshot.of(fact, value)` builds a one-fact snapshot; `snapshot.toGoapState()` produces the planner world state.

## Connecting to a mob: `AgentMob`

Extend `AgentMob`, return an `Agent` from `createAgent()`, and override `acquireTarget()` / `strike()`.

```java
public class MyZombie extends AgentMob {
    public MyZombie(World world) {
        super(world);
    }

    @Override
    protected Agent createAgent() {
        return ExampleAgent.build(this);
    }

    @Override
    protected Entity acquireTarget() {
        // nearest player, or null
    }

    @Override
    protected void strike(Entity target, float distance) {
        target.hurt(this, 3, DamageType.COMBAT);
    }

    @Override
    protected void addSenses(Snapshot.Builder senses) {
        // optional: senses.set(MY_FACT, value);
    }
}
```

`AgentMob` does not call `super.updateAI()`: its `tick()` acquires the target, builds `snapshot()`, calls `brain.tick(snapshot)`, logs the plan via `onPlan`, and applies the navigator's `Intent` to `yRot`, `moveForward` and `isJumping`.

Hooks you can override:

| Hook | Purpose |
|---|---|
| `createAgent()` | Build the brain (required) |
| `acquireTarget()` / `strike(Entity, float)` | Target acquisition and damage |
| `snapshot()` / `addSenses(Snapshot.Builder)` | Extra facts to sense |
| `logger()` | Logger used by navigation and plan output |
| `createNavigator()` | Replace or tune the `MobNavigator` |
| `onPlan(Optional<Plan>)` | Observe new plans |
| `smartObjectRadius()` | Radius for nearby smart-object discovery (default 4) |

`AgentMob` implements `MobBody`, so behaviours and pathfinding act on it through that port. `target()` returns the current target as a `MobBody.Target` carrying the underlying `Entity` as `handle`.
