A temperament is a reusable evaluation graph: inputs are sensed facts, layers of mixes compute values from them, and mixes ask for drives while their value sits in a band. Compile it once, then create one `Psyche` per agent.

## Temperament

```java
static final Fact HUNGER = Fact.of("hunger");
static final Fact FEAR = Fact.of("fear");

Temperament temperament = new Temperament();
temperament.inputs(in -> in
    .declare(HUNGER, 0.0)
    .declare(FEAR, 0.0));

temperament.layer("drives", layer -> {
    layer.mix("proximity")
        .bias(1.0)
        .sub(FEAR, 1.0);

    layer.mix("anger")
        .bias(1.0)
        .mul("proximity", 1.0)
        .mul(HUNGER, 1.0)
        .onHigh(Drives.ANGER);

    layer.mix("eat")
        .bias(0.0)
        .add(HUNGER, 1.0)
        .suppressedBy(FEAR, 0.7)
        .onHigh(Drives.HUNGER);
});

CompiledTemperament plan = temperament.compile();
```

- `inputs`: declare each input once; declaring the same name twice is an error. `declare(Fact)` / `declare(String)` default the initial value to `0.0`.
- `layer(name, layer -> ...)`: mixes in a layer are evaluated in declaration order; layers run in declaration order.
- `mix(name)` compute rules: start from `bias`, then apply each influence in order as `total = op(total, input * weight)`, using the input's current value. `add`, `sub`, `mul`, `div` (0 on zero divisor), `max`, `min`, `op(custom)` all accept a `Fact` or a name.
- Value shaping: the result is clamped to `[min, max]` (default `[0, 1]`); `bound(min, max)` changes the bounds; `sigmoid(factor)` applies a logistic curve normalised into the bounds, and `bound`/`sigmoid` apply before the clamp.
- `suppressedBy(inhibitor, threshold)`: the mix's drive requests are silenced while the inhibitor is at or above the threshold (applies across the whole value range).
- Ask for a drive inside a band: `onHigh(Drive)` = `[0.7, 1.0]`, `onMedium(Drive)` = `[0.3, 0.7)`, `onLow(Drive)` = `[0.0, 0.3)`, or `onRange(min, max, [maxInclusive], Drive)`, `above(t, Drive)`, `below(t, Drive)`, `onExact(value, epsilon, Drive)`.
- `debug(label)` prints each computed value to stdout.
- `temperament.edit(name).bias(...)` mutates a node in the builder before compiling; `temperament.getNode(name)` exposes the node.
- `temperament.extend()` returns a fresh independent copy (nodes copied, layers in the same order); editing the copy never affects the original. `layerFirst(name, config)` adds a layer that evaluates before every existing layer. `declaredDrives()` lists the drives the temperament can propose, and `getNodes()` exposes the nodes read-only.

`Temperament` is a mutable builder. `compile()` returns an immutable `CompiledTemperament`; editing the temperament afterwards does not change an existing plan.

## Psyche

```java
CompiledTemperament plan = temperament.compile(); // once per mob type
Psyche psyche = new Psyche(plan);                  // one per agent
psyche.set("hunger", 0.9);
List<Proposal> proposals = psyche.proposals();
```

- `new Psyche(plan)` uses `BandPolicy`; `new Psyche(plan, policy)` accepts a custom `DrivePolicy`.
- All psyches from one plan share it and keep their own values (`Urges`).
- `set(name, value)` / `get(name)` read and write a single node; `get` throws `IllegalArgumentException` for an unknown name.
- `apply(Map<Fact, Double>)` applies a tick's snapshot: every declared input must be present and unknown facts are rejected. `Agent.tick` calls this for you.
- `proposals()` evaluates the plan's layers and asks the policy which drives are asking.

## Drives and proposals

- `Drive.of("hunger")` returns an interned drive; ids are case-insensitive. `Drives` ships `HUNGER`, `FEAR`, `FATIGUE`, `HAPPINESS`, `ANGER`, `STRESS`.
- `Proposal(Drive drive, double priority)`: a drive and how strongly it asks.

## Policies

`DrivePolicy` is `(Urges, List<DriveBinding>) -> List<Proposal>`. `BandPolicy` (default) returns a proposal for every binding whose band matches; if none matches, it proposes the loudest non-silenced binding once. It applies no urgency floor: choosing among proposals, or falling back to a drive when none clears the floor, is `Agent`'s job (`minPriority`, `fallbackDrive`).

`DriveBinding` exposes the plain binding data: `name()`, `sensorIndex()`, `min()`, `max()`, `maxInclusive()`, `drive()`, `matches(value)`, `silenced(value, urges)`.
