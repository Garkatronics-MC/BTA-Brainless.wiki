The `llm` package is a standalone chat-completion client: it is not wired into the `Agent` tick and does not stream. It supports non-streaming OpenAI-style function tool calls (with optional helper loops).

## Provider seam

`LlmProvider` has one synchronous call and a non-blocking counterpart:

```java
LlmProvider provider = LlmProviders.openAi(System.getenv("OPENAI_API_KEY"));
LlmResponse reply = provider.complete(LlmRequest.of("gpt-4o-mini",
    LlmRequest.Message.system("You are a helpful game AI assistant."),
    LlmRequest.Message.user("Say hello")));
System.out.println(reply.text());

// non-blocking
LlmRequest request = LlmRequest.of("gpt-4o-mini", LlmRequest.Message.user("Say hello"));
CompletableFuture<LlmResponse> later = provider.completeAsync(request);
```

- `LlmRequest` carries the model and role-tagged messages (`Message.system/user/assistant`); content is validated on construction.
- `LlmResponse` carries the reply text, model name and `Usage(inputTokens, outputTokens)`; missing usage counts read as zero.
- `LlmException` is the single failure type: a blank API key or base URL fails visibly before any request, non-2xx responses surface the status and body, and unparseable or empty responses fail with "Bad response". The API key is never included in errors or logs.

## Tool calls and metadata

A request can declare function tools (`LlmTool`) and a `LlmToolChoice` (`AUTO`, `NONE`, `REQUIRED`, `named(tool)`). `LlmResponse.toolCalls()` exposes each call as `LlmToolCall(id, name, arguments, metadata)`, with `arguments` parsed into an immutable ordered JSON object. Assistant tool-call turns and `role:"tool"` results are built with `Message.assistantToolCalls(...)` and `Message.tool(callId, content)`; arguments are serialized as a JSON string on the wire. Requests without tools keep the exact previous wire shape. Malformed tool definitions/calls fail with `LlmException` naming the tool/id; non-textual response content fails, and `content: null` with tool calls yields empty text.

```java
LlmTool weatherTool = new LlmTool("get_weather", "Look up the weather", Map.of(
    "type", "object",
    "properties", Map.of("city", Map.of("type", "string")),
    "required", List.of("city")));

LlmRequest request = new LlmRequest("gpt-4o-mini",
    List.of(LlmRequest.Message.user("What is the weather in Rosario?")),
    List.of(weatherTool), LlmToolChoice.AUTO);
LlmResponse reply = provider.complete(request);
for (LlmToolCall call : reply.toolCalls()) {
    // call.id(), call.name(), call.arguments() (immutable Map<String, Object>)
}

// Send the assistant tool-call turn and the tool result back to the model:
LlmRequest followUp = new LlmRequest("gpt-4o-mini", List.of(
    LlmRequest.Message.user("What is the weather in Rosario?"),
    LlmRequest.Message.assistantToolCalls(null, reply.toolCalls(), reply.metadata()),
    LlmRequest.Message.tool(reply.toolCalls().get(0).id(), "{\"tempC\":21}")
), List.of(weatherTool), LlmToolChoice.AUTO);
```

Opaque provider metadata round-trips: unknown assistant-message fields (`reasoning_content` from DeepSeek, `reasoning`/`reasoning_details` from OpenRouter) become `LlmResponse.metadata()` and can be passed into `Message.withMetadata(...)`/`assistantToolCalls(..., metadata)`; unknown tool-call sibling fields (`extra_content.google.thought_signature` from Gemini) become `LlmToolCall.metadata()` and are re-emitted with the call on subsequent requests. Metadata is ordered/immutable, allows JSON nulls, rejects cycles and reserved core keys. Boundary: only assistant message siblings and tool-call item siblings are preserved; fields inside `function` or at response top level are ignored.

### Tool loop

`LlmToolLoop` runs model/tool turns over an immutable `LlmToolRegistry` (tool definitions + handlers, registration order preserved, duplicates rejected). It executes handlers only for calls whose tool is declared in the request and registered; undeclared or unregistered calls become sanitized `{"error":...}` tool results and handlers are never invoked for them. Handler exceptions become fixed `{"error":"Tool '<name>' failed"}` results (never raw exception messages); serialization/cycle failures become serialization error results; `InterruptedException` restores the interrupt flag and aborts. `tool_choice=NONE` with model-returned tool calls aborts with `LlmToolLoopException` and zero handlers.

The caller's tool choice applies only to the first provider request; follow-up requests use `AUTO`. `maxIterations` (default 5) counts provider requests; when reached with pending tool calls the loop throws without executing them. A successful `LlmToolResult` has the final response, transcript (including the final assistant message), ordered tool executions (including error results) and accumulated token usage. Failures after start throw `LlmToolLoopException` carrying partial messages/executions/usage and the cause. Provider HTTP retries never re-execute a handler. Some compatible servers (e.g. Ollama) ignore forced `tool_choice`; permissions are always enforced locally by the loop.

```java
LlmToolRegistry registry = LlmToolRegistry.builder()
    .register(weatherTool, args -> Map.of("tempC", 21))
    .build();

LlmToolLoop loop = new LlmToolLoop(provider, registry);
LlmToolResult result = loop.run(new LlmRequest("gpt-4o-mini",
    List.of(LlmRequest.Message.user("What is the weather in Rosario?")),
    registry.tools(), LlmToolChoice.AUTO));

String answer = result.response().text();
List<LlmRequest.Message> transcript = result.messages();
List<LlmToolResult.ToolExecution> executed = result.executions();
LlmResponse.Usage used = result.usage(); // accumulated over all provider turns
```

`run(...)` is synchronous and runs handlers on the calling thread. Do not call it on the server tick thread with a real HTTP provider. Response metadata (`reasoning_content` etc.) is forwarded onto the assistant tool-call turn automatically.

For non-blocking use, `runAsync(request, toolExecutor)` uses the provider's async path and runs response processing and all handlers on the supplied executor (use one that dispatches to the server tick thread for world-touching tools); multiple calls remain sequential. Cancelling or timing out (`orTimeout`) the returned future stops any further provider requests and handlers, including queued tasks, and never overwrites the caller's future. Null request returns a failed future with `NullPointerException`; a null executor throws `NullPointerException` synchronously. Provider/loop failures and executor rejection complete the future exceptionally with `LlmToolLoopException` carrying partial state and cause. Sync and async share the same execution core for permissions, sanitized error results, traceability and usage.

```java
CompletableFuture<LlmToolResult> pending = loop.runAsync(new LlmRequest("gpt-4o-mini",
    List.of(LlmRequest.Message.user("What is the weather in Rosario?")),
    registry.tools(), LlmToolChoice.AUTO), serverTickExecutor);
LlmToolResult result = pending.get(10, TimeUnit.SECONDS);
```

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
