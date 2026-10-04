System One models make fast, structured decisions for software. 
For example: Jev is TypeSafe’s flagship model and the first System One model.

See [https://docs.typesafe.ai/concepts/system-one](https://docs.typesafe.ai/concepts/system-one)

## Sync Example
```java
SystemOneProvider provider = new GenericProvider();

SystemOne.Request request = SystemOne.request("You're in danger!", "jev-latest")
	.ask("choice", SystemOne.choice("What do you do?", Map.of(
		"fight", "Stand your ground",
		"flee", "Run away",
		"hide", "Find cover"
	)));

try {
	SystemOne.Response res = provider.send(request);
	System.out.println("OK: " + res);
} catch (SystemOneException e) {
	System.err.println("Error: " + e.getMessage());
	if (e.getCause() != null) {
		System.err.println("Causa: " + e.getCause());
	}
}
```
## Async Example
```java
SystemOneProvider provider = new GenericProvider();

SystemOne.Request request = SystemOne.request("You're in danger!", "jev-latest")
	.ask("choice", SystemOne.choice("What do you do?", Map.of(
		"fight", "Stand your ground",
		"flee", "Run away",
		"hide", "Find cover"
	)));

CompletableFuture<Void> job = provider.sendAsync(request)
	.orTimeout(30, TimeUnit.SECONDS)      // límite total, incluidos reintentos
	.handle((res, ex) -> {
		if (ex != null) {
			Throwable cause = unwrap(ex);
			System.err.println("Error: " + cause.getMessage());
			return null;
		}
		System.out.println("OK: " + res);
		return null;
	});

job.join(); 
```