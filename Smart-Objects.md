A smart object is a block entity or entity that offers GOAP actions. `SmartObjects` discovers nearby ones through a scanner and folds their actions into the action source the agent plans over.

## Interactable

```java
public interface Interactable {
    Set<GoapAction> actions();
}
```

Implement it on your tile entity or entity. Each `GoapAction` carries its own task builder (for example `body -> new WalkToAndSmelt(body, this)`), so the action works for whichever mob is acting.

## SmartObjectScanner

```java
public interface SmartObjectScanner {
    Iterable<Interactable> blocksNear(double x, double y, double z, double radius);
    Iterable<Interactable> entitiesNear(double x, double y, double z, double radius);
}
```

The Minecraft adapter is `MinecraftSmartObjectScanner(World world)` in the `agent` package: it scans loaded tile entities and entities within the radius. The `smartObjects` package itself has no Minecraft imports; tests pass a fake scanner.

## SmartObjects

All methods are static:

- `find(scanner, x, y, z, radius)` — blocks first, then entities; skips nulls.
- `actionsNear(scanner, x, y, z, radius)` — `actionsFrom(find(...))`.
- `actionsFrom(objects)` — collects actions in iteration order, collapses repeated references to the same action, and throws `IllegalArgumentException` when two different actions share an id.

```java
SmartObjectScanner scanner = new MinecraftSmartObjectScanner(world);
List<GoapAction> actions = SmartObjects.actionsNear(scanner, mob.x, mob.y, mob.z, 4.0);
```

## Reaching the agent

`AgentMob` adds a smart-object source to the brain it creates:

```java
protected Agent agent() {
    Agent a = this.agent;
    if (a == null) {
        a = createAgent();
        a.addActionSource(world -> nearbySmartObjectActions());
        this.agent = a;
    }
    return a;
}

public List<GoapAction> nearbySmartObjectActions() {
    return SmartObjects.actionsNear(scanner, this.x, this.y, this.z, smartObjectRadius());
}
```

Override `smartObjectRadius()` (default `4.0`) to change discovery range. The actions run through the same `GoapActionSource` seam as static actions, and the planner rejects conflicting ids throughout.
