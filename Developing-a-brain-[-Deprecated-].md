> Since v1.0.0

> updated to v1.2.0

> deprecated since 1.5.0-pre1, use "agent" package instead.

## Brain
 
The brain models an entity's internal state and desire system.
Define inputs, layer them into desires, and let the scheduler act on them.
 
```java
AI.<MyMob>factory(
    brain -> {
        // Inputs — raw values fed each tick
        brain.inputs()
            .add("trait_social",      0.5)  // constant — set once
            .add("trait_brave",       0.5)
            .add("trait_hardworking", 0.5)
            .add("trait_lazy",        0.5)
            .add("social",  0.0)            // dynamic — updated each tick
            .add("danger",  0.0)
            .add("fatigue", 0.0)
            .add("hunger",  0.0)
            .add("work",    0.0);
 
        // Layer — groups of output nodes computed from inputs
        brain.layer("desires", layer -> {
 
            // mix — weighted sum of inputs, outputs a single node value [0..1]
            layer.mix("desire_talk")
                .add("social",       1.0)   // positive contribution
                .add("trait_social", 0.8)
                .sub("danger",       0.5)   // negative contribution
                .sub("hunger",       0.3)
                .sigmoid(6);                // steepness of the activation curve
 
            layer.mix("desire_eat")
                .add("hunger",  1.0)
                .sub("danger",  0.5)
                .sub("fatigue", 0.2)
                .sigmoid(6);
 
            layer.mix("desire_rest")
                .add("fatigue",     1.0)
                .add("trait_lazy",  0.4)
                .sub("hunger",      0.3)
                .sub("danger",      0.5)
                .sigmoid(6);
 
            layer.mix("desire_work")
                .add("work",              1.0)
                .add("trait_hardworking", 0.6)
                .sub("hunger",  0.5)
                .sub("fatigue", 0.4)
                .sub("danger",  0.7)
                .sub("social",  0.2)
                .sigmoid(5);
 
            layer.mix("desire_scape")
                .add("danger",      1.0)
                .sub("trait_brave", 0.6)
                .sigmoid(8);
        });
    },
    scheduler -> { /* see Scheduler section */ }
)
```
 
### Concepts
 
**input** — a named scalar `[0..1]` updated every tick via `ai.update(...)`.
Use inputs for both dynamic needs (`hunger`, `fatigue`) and static traits (`trait_brave`).
Traits are set once; needs change over time.
 
**layer** — a named group of output nodes computed in declaration order.
A layer can reference inputs or outputs from previous layers.
 
**mix** — defines an output node as a weighted sum of inputs.
`.add(name, weight)` contributes positively.
`.sub(name, weight)` contributes negatively.
`.sigmoid(k)` applies logistic activation — higher `k` makes transitions sharper.
 
### Updating inputs each tick
 
```java
ai.update(
    input -> input
        // traits — same every tick
        // .set("trait_social",      traitSocial)
        // .set("trait_brave",       traitBrave)
        // .set("trait_hardworking", traitHardworking)
        // .set("trait_lazy",        traitLazy)
        // needs — change over time
        .set("social",  social)
        .set("danger",  danger)
        .set("fatigue", fatigue)
        .set("hunger",  hunger)
        .set("work",    work),
    this
);
```
 
---
 
## Scheduler
 
The scheduler reads desire node values from the brain and decides which job to run.
 
```java
AI.<MyMob>factory(
    brain -> { /* see Brain section */ },
    a -> {
        PersistentJobScheduler<MyMob> queue = a.persistentQueue();
 
        // register a definition — name, desire node, job factory
        queue.register(
            AI.define("Eat", a.getBrain().getNode("desire_eat"), () -> List.of(
                new JobGoto<>(() -> foodPlace, "food", 2.0),
                new JobStay<>("food", () -> hunger, 0.15)
            ))
            .withCategory(0)      // priority tier — higher interrupts lower
            .withThreshold(0.15)  // desire gap needed to interrupt current job
        );
 
        queue.register(
            AI.define("Rest", a.getBrain().getNode("desire_rest"), () -> List.of(
                new JobGoto<>(() -> bedCoordinates, "bed", 2.0),
                new JobStay<>("bed", () -> fatigue, 0.05)
            ))
            .withCategory(0)
            .withThreshold(0.20)
        );
 
        queue.register(
            AI.define("Work", a.getBrain().getNode("desire_work"), () -> List.of(
                new JobGoto<>(() -> workCoordinates, "work", 2.5),
                new JobStay<>("work", () -> 1.0 - work, 0.15)
            ))
            .withCategory(0)
            .withThreshold(0.10)
        );
 
        queue.register(
            AI.define("Flee", a.getBrain().getNode("desire_scape"), () -> List.of(
                AI.<MyMob>inlineJob("flee", o -> {}, o -> danger <= 0.1, o -> 0.0, o -> {})
            ))
            .withCategory(2)  // higher category — always interrupts category 0
        );
    }
)
```
 
### Concepts
 
**JobDefinition**: pairs a desire node with a job factory.
The factory is a `Supplier<List<Job>>` called fresh each time the job starts.
 
**category**: priority tier. A job in category `2` always interrupts one in category `0`,
regardless of desire values.
 
**threshold**: minimum desire gap required to interrupt the current job within the same category.
Prevents constant job-switching when desires are close in value.
 
**job sequence**: `List.of(jobA, jobB)` runs jobs in order.
When `jobA` completes, the scheduler automatically advances to `jobB`.
Jobs are flat and independent — neither knows about the other.
 
**job parent**: each job in a sequence receives the name of the previous job via `setParent(...)`.
Useful for conditional behavior inside a job.
 
```java
@Override
public void tick(CTX ctx) {
    if (hasParent() && parentJobName().equals("food_goto")) {
        // arrived here after a goto — do something different
    }
}
```
 
### Scheduler modes
 
| Mode | Behavior |
|------|----------|
| `HIGHEST_WINS` | always runs the highest desire job (default) |
| `FIFO_TIERED` | respects registration order within tiers |
| `WEIGHTED_RANDOM` | picks jobs probabilistically by desire value |
 
```java
new PersistentJobScheduler<>(AbstractJobScheduler.Mode.WEIGHTED_RANDOM)
```