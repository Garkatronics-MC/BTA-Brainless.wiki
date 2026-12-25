`MobNavigator` follows a [Pathetic](https://github.com/bsommerfeld/pathetic) path for any `MobBody`. It only decides: `think()` returns an `Intent` that the adapter applies to the mob.

## MobBody port

Behaviours and pathfinding talk to bodies through `MobBody`:

- `target()` returns a `Target(x, y, z, alive, name, handle)` or `null`; `liveTarget()` returns it only when alive.
- `posX/posY/posZ/yaw/isOnGround/random`.
- `navigateTo(x, y, z)` (and a 2D default), `stopMoving()`, `face(Target)`, `attack(Target, float)`, `distanceTo(Target)`.

`AgentMob` implements this port for a Minecraft mob.

## MobNavigator

```java
public class MyMob extends AgentMob {
    @Override
    protected MobNavigator createNavigator() {
        Logger log = logger();
        return new MobNavigator(this, log, () -> List.of(new DefaultWalkValidator(world, log)));
    }
}
```

To use it directly:

```java
MobNavigator nav = new MobNavigator(body, logger, () -> List.of(new DefaultWalkValidator(world, logger)));
nav.setTarget(10.5, 64.0, -3.2); // floors each coordinate to its block

// every tick, the adapter applies the intent to the mob's own movement fields:
//   yaw = intent.yRot()
//   moveForward = moveSpeed * intent.forward()   (0 = still, 1 = full speed)
//   if (intent.jumping() && onGround) jump()
MobNavigator.Intent intent = nav.think();
```

- `setTarget(double x, double y, double z)` floors each axis to its block, matching how the path start is floored; `setTarget(TilePos)` and `setTarget(null)` / `clearTarget()` drop the target.
- A new target that drifted less than `RETARGET_SLACK` (1 block) keeps the existing path.
- `think()` runs path thinking and returns the movement `Intent(yRot, forward, jumping)`; when there is no path it steers straight at the target.
- `hasPath()`, `isMoving()`, `getTargetTilePos()`.
- Pathing is asynchronous by default (`async` field); a test can set `this.async = false` in a subclass for a synchronous pathfinder.

### Tuning fields

Set these in the subclass constructor before the navigator is first used (the pathfinder configuration is built lazily on first path computation):

| Field | Default | Description |
|---|---|---|
| `maxIterations` | `8000` | max A* iterations |
| `maxLength` | `64` | max path length with fallback |
| `arrivalThreshold` | `1.0` | distance to a node before advancing |
| `recomputeInterval` | `60` | ticks between path recomputes |
| `strategy` | `DIAGONAL_3D` | neighbor expansion strategy |
| `async` | `true` | compute paths off the tick thread |
| `provider` | all walkable | `NavigationPointProvider` |
| `pathfinder` | lazy | override to supply a custom `Pathfinder` |

`configPathfinding()` builds the `PathfinderConfiguration`; `buildValidators()` returns the list from the validator supplier and can be overridden.

## ValidationProcessor

`DefaultWalkValidator(World world, Logger logger)` accepts a position when:

- the block below the feet is solid (floor),
- the feet block and head block are not solid,
- neither the feet block nor the floor is lava or water.

Override `buildValidators()` or pass your own supplier to replace or extend it:

```java
public class WaterOkValidator implements ValidationProcessor {
    @Override
    public boolean isValid(EvaluationContext context) {
        // your conditions
        return true;
    }
}

MobNavigator nav = new MobNavigator(body, logger, () -> List.of(new WaterOkValidator()));
```

## How it works

```
setTarget(pos) / setTarget(x, y, z)
  └── keep path if target moved less than 1 block, otherwise invalidate

think()
  ├── pathThinking()
  │     ├── skip if airborne, no target, already computing, or arrived
  │     ├── recompute when path invalid/absent, target changed, or interval elapsed
  │     └── pathfinder.findPath(start, target)   (start floored)
  │           ├── found  → applyPath()
  │           └── fail/exception → schedule a retry
  └── pathMotion()
        ├── no path / path done → straight line at the target (latched hop if target is above)
        └── otherwise aim at the next non-vertical node, turn at most 30° per tick,
            slow down while turning, jump when the next node is higher, advance on arrival
```
