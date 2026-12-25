System One models make fast, structured decisions for software. For example: Jev is TypeSafe's flagship model and the first System One model.

See [https://docs.typesafe.ai/concepts/system-one](https://docs.typesafe.ai/concepts/system-one)

`SystemOne` and its provider are a standalone package: nothing in the `Agent` tick loop calls them. `send` blocks (with retries and `Thread.sleep` backoff on HTTP 429/529, up to 3 attempts); use `sendAsync` from a game thread.

## Request and questions

```java
SystemOne.Request request = SystemOne.request("You're in danger!", "jev-latest")
    .ask("choice", SystemOne.choice("What do you do?", Map.of(
        "fight", "Stand your ground",
        "flee", "Run away",
        "hide", "Find cover"
    )))
    .ask("afraid", SystemOne.noul("Are you afraid?", "a lot", "not really"))
    .ask("risk", SystemOne.score("How risky is it?", List.of("none", "low", "high")));
```

- `SystemOne.request(state, model)` starts a request; `.ask(key, question)` adds questions under a key.
- Question factories: `SystemOne.noul(instructions[, yes, no])`, `SystemOne.choice(instructions, options)` (1–255 options), `SystemOne.score(instructions, levels)` (2–10 levels).
- Answers: `NoulAnswer(noul)`, `ChoiceAnswer(choice, probabilities, confidence)`, `ScoreAnswer(score, legend, probabilities, confidence)`; read them from a `Response` with `getNoul(key)`, `getChoice(key)`, `getScore(key)` or `get(key, Type.class)`.

## Sync example

```java
SystemOneProvider provider = new GenericProvider("https://api.typesafe.ai/v1/systemone", apiKey);

try {
    SystemOne.Response res = provider.send(request);
    System.out.println("OK: " + res);
} catch (SystemOneException e) {
    System.err.println("Error: " + e.getMessage());
    if (e.getCause() != null) {
        System.err.println("Cause: " + e.getCause());
    }
}
```

`GenericProvider(url, apiKey)` throws `SystemOneException` for a blank API key, an unexpected status, a bad response body or a network failure.

## Async example

```java
SystemOneProvider provider = new GenericProvider(url, apiKey);

CompletableFuture<Void> job = provider.sendAsync(request)
    .orTimeout(30, TimeUnit.SECONDS)
    .handle((res, ex) -> {
        if (ex != null) {
            Throwable cause = SystemOne.unwrap(ex);
            System.err.println("Error: " + cause.getMessage());
            return null;
        }
        System.out.println("OK: " + res);
        return null;
    });

job.join();
```

`sendAsync(request)` runs on a shared daemon pool; `sendAsync(request, executor)` uses the executor you pass. `SystemOne.unwrap(t)` strips a `CompletionException` wrapper.

## Config

SystemOne settings live in the same mod config as the LLM provider settings, under `[SystemOne]` (`url` and `api_key`). `ModConfig` loads them into `Brainless.CONFIG` (a `ProviderConfig`), and `ProviderConfig.buildSystemOneProvider()` builds the provider from them; the provider itself still receives URL and key explicitly in its constructor. See [LLM providers](LLM-Providers) for the full configuration schema.
