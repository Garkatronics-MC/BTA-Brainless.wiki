Tasks are what touch the world. A task is started once, ticked every game tick, and stopped once with a reason.

## Task

```java
public interface Task {
    void start();
    TaskStatus tick();                       // RUNNING, SUCCESS, FAILURE
    void stop(StopReason reason);            // COMPLETED, FAILED, CANCELLED
    default boolean interruptible() { return true; }
    default void bindErrors(Consumer<Throwable> errorHandler) {}
}
```

- Before `start()`, the execution scope calls `bindErrors` with its error handler; composites forward the handler to their children. A runtime exception thrown from `start` or `tick` is reported to the handler and the task is stopped as `FAILED`.
- `interruptible()` says whether the current run may be cancelled or replaced. The controller calls it on the outer task; combinators delegate to their active children.

## TaskController

`TaskController<O>` owns exactly one run and releases it when it ends. `O` is the caller's origin type (`Agent` uses `Drive`).

```java
TaskController<Drive> controller = new TaskController<>(errors::add);
controller.onFinished(run -> { /* runs after the controller is empty */ });
controller.setCurrent(task, drive); // false when the current run is not interruptible
controller.tick();                  // advances; finishes and notifies on SUCCESS/FAILURE
controller.clear();                 // cancels the current run
controller.current();               // Optional<Child<O>>
```

- `setCurrent` replaces the current run only when it is interruptible; the replaced run is cancelled and reported to `onFinished`.
- The controller releases its reference before stopping the task and before notifying `onFinished`, so a re-entrant `clear()` or `setCurrent()` from a callback sees an empty controller.
- A finished run is not retained.

## TaskExecution and Child

`TaskExecution` is the multi-child scope used by flow combinators and owns the `Child` run object.

- `TaskExecution.start(Task)` creates and starts a child, remembering it for `cancelAll()`, `canInterruptAll()` and `children()`.
- `Child<O>`: `tick()`, `cancel()`, `canInterrupt()`, `isRunning()`, `endedBy()`, `origin()`, `elapsed()`.

## Flow combinators

Combinators take `Supplier<Task>` steps created lazily when reached.

| Combinator | Behaviour |
|---|---|
| `Sequence.of(a, b)` / `new Sequence(list)` | Runs steps in order; advances on `SUCCESS`, ends on `FAILURE`. Starts with no steps → `SUCCESS`. |
| `Fallback.of(a, b)` / `new Fallback(list)` | Tries options in order; advances on `FAILURE`, ends on `SUCCESS`. Starts with no options → `FAILURE`. |
| `new Retry(factory, maxAttempts)` | Repeats `factory.get()` on `FAILURE` until `SUCCESS` or attempts run out (`maxAttempts >= 1`). |
| `Parallel.all(a, b)` | Runs children together; `FAILURE` as soon as one fails, `SUCCESS` when all succeed. |
| `Parallel.any(a, b)` | Runs children together; `SUCCESS` as soon as one succeeds, `FAILURE` when all fail. |

- `Sequence`, `Fallback` and `Retry` share one stepping path (`Stepwise`): `stop` cancels all children, `interruptible` follows the active child, and `tick()` before `start()` returns `FAILURE` without creating children.
- Stopping any combinator cancels all children with the `CANCELLED` reason.

## Behaviours

Behaviour tasks act on a `MobBody` (not on Minecraft types directly) and log through an injected SLF4J logger.

| Task | Constructor | Result |
|---|---|---|
| `Approach` | `(MobBody, Logger)` | Walks to the live target, `SUCCESS` within reach or when the target is gone, `FAILURE` after 160 ticks |
| `Attack` | `(MobBody, Logger)` | Faces and strikes in reach (`FAILURE` if the target moves beyond 4 blocks) |
| `Flee` | `(MobBody, Logger)` | Picks a point away from the target and re-aims when closed in or reached; `SUCCESS` at 10 blocks, `FAILURE` after 200 ticks |
| `Recover` | `(MobBody, long ticks, Logger)` | Waits; `FAILURE` early when the target is within `dangerDistance()` (default 6) |
| `Wander` | `(MobBody, Logger)` | Walks to a random point within `radius()` (default 8) for 60 ticks, then `SUCCESS` |
| `Wait` | `Wait.ofTicks(n)` / `Wait.ofSecs(s)` | Succeeds when the duration elapses |

### MoveTo

`Approach`, `Flee` and `Wander` are configurations of `MoveTo`, which owns navigating every tick, stopping movement on every exit, and the timeout.

```java
public abstract class MoveTo implements Task {
    public static final float REACH = 2.5f; // shared with Attack

    protected MoveTo(MobBody mob, long timeoutTicks);
    protected abstract Waypoint destination();  // null stops moving this step
    protected TaskStatus check() { return null; }   // result that ends the move, or null
    protected void onStart() {}
    protected TaskStatus onTimeout() { return TaskStatus.FAILURE; }
}
```

`start()` resets the timeout, calls `onStart()` and steers once. `tick()` ticks the timeout, calls `check()`, steers, and returns `onTimeout()` when the timeout elapsed. `finish` and `stop` call `mob.stopMoving()`.

`MobBody.liveTarget()` returns `target()` when it is alive, otherwise `null`; behaviours use it instead of repeating the null-or-dead guard.

## Writing a task

```java
public class WaitForDay implements Task {
    private final MobBody mob;
    private final Logger logger;

    public WaitForDay(MobBody mob, Logger logger) {
        this.mob = mob;
        this.logger = logger;
    }

    @Override public void start() {}
    @Override public TaskStatus tick() { return TaskStatus.RUNNING; }
    @Override public void stop(StopReason reason) {}
}
```

`Timer` (tick domain) utilities: `Timer.fromTicks(n)`, `Timer.fromSecs(s)`, `reset()`, `tick()`, `hasElapsed()`; durations round up and `fromSecs` accepts infinity for "never".
