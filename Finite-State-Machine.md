A small generic state machine: define transitions once, instantiate per entity. It is a standalone utility and is not wired into the `Agent` tick loop.

States implement `FSMState` (`String name()`); states from different enums can be mixed freely.

```java
enum Moving implements FSMState { GOTO }
enum Working implements FSMState { HARVEST, DONE }

FSMDefinition<Worker> definition = FSMDefinition.<Worker>builder()
    .transition(Moving.GOTO, ctx -> ctx.nearFarm() ? Working.HARVEST : null)
    .transition(Working.HARVEST, ctx -> ctx.done() ? Working.DONE : null)
    .whileIn(Working.HARVEST, ctx -> ctx.stunned(), Working.DONE)
    .always(ctx -> ctx.cancelled(), Moving.GOTO)
    .onEnter(Working.HARVEST, (ctx, from) -> ctx.resetCounter())
    .onExit(Moving.GOTO, (ctx, to) -> ctx.clearPath())
    .build();

FSM<Worker> fsm = new FSM<>(definition, Moving.GOTO);

fsm.dispatch(worker);   // applies the transition declared for the current state; true if one ran
fsm.update(worker);     // evaluates whileIn rules for the current state, then always rules
fsm.forceState(worker, Working.DONE);
fsm.current();
fsm.previous();
```

- `transition(from, ctx -> nextOrNull)`: one transition per source state, keyed by `from`; returning `null` stays.
- `whileIn(state, condition, target)`: checked in declaration order while currently in `state`.
- `always(condition, target)`: checked after the scoped rules, in declaration order.
- `onEnter(state, (ctx, previous) -> ...)` runs after the state changes; `onExit(state, (ctx, next) -> ...)` runs before. Neither runs when the state does not change.
- `FSMState` equality is used to decide whether a state changed (`equals`, so records or enums work).
