An `Action<T>` wraps a runnable with guard rules and result callbacks.
Rules are checked before execution — if any fail, the action is blocked and error callbacks fire.
 
```java
Action<Player> attack = Action.create(player -> player.dealDamage(10))
    .addRule(() -> player.hasWeapon())
    .addRule(new NamedRule("not stunned", () -> !player.isStunned()))
    .onOk(player -> System.out.println("attacked"))
    .onErr(failed -> failed.forEach(r -> System.out.println("blocked by: " + r.name())));
 
Result<Void, List<RuleData>> result = attack.run(player);
```
 
### Rules
 
Rules are checked in order. Any that return `true` are considered **failed** and block execution.
 
```java
action.addRule(() -> someConditionFails());          // anonymous
action.addRule(new NamedRule("name", () -> fails())); // named — shows in RuleData
action.quitRule(rule);                                // remove at runtime
```
 
`RuleData` holds the index and name of each failed rule.
 
### Callbacks
 
```java
action.onOk(ctx -> /* ran successfully */)
action.onErr(failed -> /* list of RuleData that blocked it */)
 
action.quitOk(consumer);
action.quitErr(consumer);
```
 
### Result
 
`run(T)` returns `Result<Void, List<RuleData>>`.
 
```java
Result<Void, List<RuleData>> result = action.run(ctx);
if (result.isOk())  { /* executed */ }
if (result.isErr()) { /* blocked — result.err() has the failed rules */ }
```
 
---
 
## Reversible
 
A `Reversible` action also carries an undo operation.
Implements `Undoable<T>` — call `.undo(ctx)` to reverse the effect.
 
```java
Action<World> place = Reversible.of(
    world -> world.placeBlock(pos, block),
    world -> world.removeBlock(pos)
);
 
place.run(world);
((Undoable<World>) place).undo(world); // reverts
```
 
---
 
## ActionChain
 
Ordered sequence of actions run in series.
Each action still evaluates its own rules independently.
 
```java
ActionChain.of(
    Action.create(ctx -> ctx.openDoor()),
    Action.create(ctx -> ctx.walk()),
    Action.create(ctx -> ctx.closeDoor())
);
```