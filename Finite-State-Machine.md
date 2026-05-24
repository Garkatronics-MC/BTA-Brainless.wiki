Define once, instantiate per entity.

```java
enum Moving implements FSMState { GOTO }
enum Working implements FSMState { HARVEST, DONE }

Supplier<FiniteStateMachine<FSMState, Worker>> FARMER =
    FiniteStateMachine.factory(fsm -> fsm
        .start(Moving.GOTO)
        .terminal(Working.DONE)
        .on(Moving.GOTO,      ctx -> ctx.moveToFarm())
        .on(Working.HARVEST,  ctx -> ctx.harvest())
        .onEnter(Working.HARVEST, (ctx, from) -> ctx.resetCounter())
        .onExit(Moving.GOTO,      (ctx, to)   -> ctx.clearPath())
        .transition(Moving.GOTO,     ctx -> ctx.nearFarm() ? Working.HARVEST : null)
        .transition(Working.HARVEST, ctx -> ctx.done()     ? Working.DONE    : null)
    );

// Per entity — fresh state each time
FiniteStateMachine<FSMState, Worker> fsm = FARMER.get();
fsm.tick(worker);
```

States from different enums can be mixed freely as long as they implement `FSMState`.
`transition` returns `null` to stay in the current state.