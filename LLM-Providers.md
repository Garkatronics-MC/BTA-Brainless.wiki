The `llm` package is a standalone chat-completion client: it is not wired into the `Agent` tick, does not stream, and does not call tools.

## Provider seam

`LlmProvider` has one synchronous call and a non-blocking counterpart:

```java
LlmProvider provider = LlmProviders.openAi(System.getenv("OPENAI_API_KEY"));
LlmResponse reply = provider.complete(LlmRequest.of("gpt-4o-mini",
    LlmRequest.Message.system("You are a helpful game AI assistant."),
    LlmRequest.Message.user("Say hello")));
System.out.println(reply.text());

// non-blocking
CompletableFuture<LlmResponse> later = provider.completeAsync(request);
```

- `LlmRequest` carries the model and role-tagged messages (`Message.system/user/assistant`); content is validated on construction.
- `LlmResponse` carries the reply text, model name and `Usage(inputTokens, outputTokens)`; missing usage counts read as zero.
- `LlmException` is the single failure type: a blank API key or base URL fails visibly before any request, non-2xx responses surface the status and body, and unparseable or empty responses fail with "Bad response". The API key is never included in errors or logs.

## Presets

All three services share the OpenAI-compatible HTTP adapter (`OpenAiCompatibleProvider`), which posts to `{baseUrl}/chat/completions` with Bearer auth:

| Preset | Default base URL | Extra headers |
|---|---|---|
| `LlmProviders.openAi(apiKey)` | `https://api.openai.com/v1` | — |
| `LlmProviders.openRouter(apiKey)` | `https://openrouter.ai/api/v1` | optional `HTTP-Referer` and `X-Title` via `openRouter(apiKey, referer, title)` or `openRouter(apiKey, baseUrl, referer, title)` |
| `LlmProviders.openCode(apiKey)` | `https://opencode.ai/inference/openai/v1` | — |

```java
// OpenRouter with attribution headers
LlmProvider router = LlmProviders.openRouter(System.getenv("OPENROUTER_API_KEY"),
    "https://my-mod.example", "Paperwork");
LlmResponse routed = router.complete(LlmRequest.of("openai/gpt-4o-mini",
    LlmRequest.Message.user("Pick a task for this employee")));

// OpenCode against its default endpoint
LlmProvider openCode = LlmProviders.openCode(System.getenv("OPENCODE_API_KEY"));
LlmResponse coded = openCode.complete(LlmRequest.of("deepseek-v4.1-flash",
    LlmRequest.Message.user("Describe this room in one sentence")));
```

Every preset has an overload taking an explicit `baseUrl` to target another compatible endpoint. The model is chosen per request, not in the preset. Blank referer/title values are not sent.

## Retries

`OpenAiCompatibleProvider` retries transient failures: HTTP 429 and any 5xx response, with exponential backoff from `initialDelayMillis` (default `RetryPolicy(3, 500)`). Client errors (other 4xx) fail on the first attempt. The policy is configurable with the four-argument constructor taking a `RetryPolicy`; `RetryPolicy.none()` disables retries. The async path schedules its wait instead of blocking the caller thread.

## Configuration

The mod config declares each setting once. `Brainless.CONFIG` is a `ProviderConfig` loaded at mod initialization; `ProviderConfig` can also be built from a map of keys in tests with no Minecraft or world.

```toml
[LLM]
	provider = "openai"        # openai | openrouter | opencode
	url = ""                   # blank uses the selected preset's default base URL
	api_key = ""
	model = "gpt-4o-mini"
	referer = ""               # OpenRouter optional attribution header
	title = ""                 # OpenRouter optional attribution header

[SystemOne]
	url = "https://api.typesafe.ai/v1/systemone"
	api_key = ""
```

- Missing keys use defaults; an unknown `provider` value, a blank `model` or a blank SystemOne URL fails while loading the config.
- A blank API key is allowed in the config file but fails visibly when the provider is built (LLM) or used (SystemOne).
- `ProviderConfig.buildLlmProvider()` returns the selected preset with URL/attribution applied; `ProviderConfig.request(messages...)` builds a request with the configured default model; `ProviderConfig.buildSystemOneProvider()` returns the configured SystemOne provider.
- `ProviderConfig.toString()` masks API keys with `***`.
