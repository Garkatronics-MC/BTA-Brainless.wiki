
Brainless ships [Pathetic](https://github.com/bsommerfeld/pathetic) as a transitive dependency.
`MobPathfinder` wraps it to eliminate boilerplate — extend it and get A* pathfinding out of the box.
 
---
 
## MobPathfinder
 
Extend `MobPathfinder` instead of `Mob`. Call `setTarget(TilePos)` to move the entity.
Path computation is async. Motion is applied every tick automatically.
 
```java
public class MyMob extends MobPathfinder {
    public MyMob(World world) {
        super(world);
    }
}
 
// Move to a position
mob.setTarget(new TilePos(x, y, z));
 
// Clear movement
mob.setTarget(null);
```
 
### Configurable fields
 
Set these before `super(world)` or in the constructor before the pathfinder is built.
 
| Field | Default | Description |
|-------|---------|-------------|
| `maxIterations` | `8000` | max A* iterations before giving up |
| `maxLength` | `64` | max path length in blocks |
| `arrivalThreshold` | `1.0` | distance to node before advancing |
| `recomputeInterval` | `60` | ticks between path recomputes |
| `strategy` | `DIAGONAL_3D` | neighbor expansion strategy |
 
```java
public MyMob(World world) {
    maxIterations = 10_000;
    maxLength = 128;
    super(world); // pathfinder built here using the fields above
}
```
 
### Heuristic weights
 
Override `pathFinderConfig` after `super(world)` to tune path shape.
 
```java
HeuristicWeights weights = HeuristicWeights.create(
    0.0,  // Manhattan   — disabled
    1.0,  // Octile      — natural diagonal movement
    3.0,  // Height      — avoids climbing
    4.0   // Perpendicular — hugs walls, stays on line
);
 
pathFinderConfig = PathfinderConfiguration.builder()
    .async(true)
    .fallback(true)
    .maxIterations(maxIterations)
    .maxLength(maxLength)
    .neighborStrategy(strategy)
    .validationProcessors(buildValidators())
    .provider(provider)
    .heuristicWeights(weights)
    .heuristicStrategy(HeuristicStrategies.LINEAR)
    .build();
```
 
---
 
## ValidationProcessor
 
Controls which positions are walkable. Override `buildValidators()` to provide your own.
 
```java
@Override
protected List<ValidationProcessor> buildValidators() {
    return List.of(new MyWalkValidator(world));
}
```
 
`DefaultWalkValidator` is used when no override is provided. It accepts a position if:
 
- current block is **not solid** (mob can stand in it)
- block below is **solid** (floor exists)
- neither block is **lava** or **water**
```java
public class DefaultWalkValidator implements ValidationProcessor {
    @Override
    public boolean isValid(EvaluationContext context) {
        PathPosition pos = context.getCurrentPathPosition();
        // current block must be passable
        // floor block must be solid
        // no lava or water
    }
}
```
 
To extend it — for example, allowing water crossing or blocking specific blocks:
 
```java
public class EmployeeWalkValidator implements ValidationProcessor {
    @Override
    public boolean isValid(EvaluationContext context) {
        // your conditions here
    }
}
```
 
---
 
## How it works internally
 
```
setTarget(pos)
  └── invalidates current path
 
updateAI() each tick
  ├── pathThinking()
  │     ├── skip if not onGround        ← avoids computing while falling
  │     ├── skip if already computing   ← async guard
  │     ├── skip if target reached
  │     └── findPath(start, target)
  │           ├── ifPresent  → applyPath()
  │           ├── orElse     → schedule retry
  │           └── exceptionally → schedule retry
  └── pathMotion()
        ├── rotate toward next node
        ├── apply moveForward with turn penalty
        ├── jump if node is above
        └── advance pathIndex when node reached
```
 
Path recomputes every `recomputeInterval` ticks or immediately when target changes.