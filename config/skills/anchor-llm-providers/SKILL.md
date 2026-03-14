---
name: anchor-llm-providers
description: Use when configuring LLM providers with anchor — BaseLLMProvider, create_provider, FallbackProvider, streaming, tool calls, cost tracking, error handling
---

<oneliner>LLM provider configuration, streaming, fallback chains, tool calls, and cost tracking</oneliner>

# anchor LLM Providers

<overview>
anchor provides a unified LLM provider interface with built-in retry logic, streaming, tool calling, fallback chains, and cost tracking. Providers are created via a factory function or by implementing the `LLMProvider` protocol.

**Package:** Install the provider extra you need:
```bash
pip install astro-anchor[anthropic]   # Claude
pip install astro-anchor[openai]      # GPT-4, etc.
pip install astro-anchor[groq]        # Groq
pip install astro-anchor[google]      # Gemini
```
</overview>

## Creating Providers

### Factory Function (recommended)

```python
from anchor import create_provider

# Anthropic
provider = create_provider("anthropic", model="claude-sonnet-4-20250514")

# OpenAI
provider = create_provider("openai", model="gpt-4o", api_key="sk-...")

# Groq
provider = create_provider("groq", model="llama-3.1-70b-versatile")

# Google
provider = create_provider("google", model="gemini-2.0-flash")
```

| Parameter | Type | Description |
|---|---|---|
| `provider_name` | `str` | Provider identifier: `"anthropic"`, `"openai"`, `"groq"`, `"google"` |
| `model` | `str` | Model ID |
| `api_key` | `str \| None` | API key (falls back to env var) |
| `max_retries` | `int` | Max retry attempts (default: 3) |
| `timeout` | `float` | Request timeout in seconds |

<fix-provider-name>

### WRONG: Using model name as provider name

```python
# WRONG — first arg is the provider, not the model
provider = create_provider("claude-sonnet-4-20250514")
```

### CORRECT: Specify provider, then model

```python
provider = create_provider("anthropic", model="claude-sonnet-4-20250514")
```
</fix-provider-name>

## Invoking Providers

### Synchronous

```python
from anchor import Message

messages = [
    Message(role="user", content="What is context engineering?"),
]

response = provider.invoke(messages, max_tokens=1024)
print(response.content)           # Response text
print(response.usage.input_tokens)  # Token usage
print(response.stop_reason)        # StopReason enum
```

### Streaming

```python
for chunk in provider.stream(messages, max_tokens=1024):
    if chunk.delta:
        print(chunk.delta, end="", flush=True)
```

### Async

```python
response = await provider.ainvoke(messages, max_tokens=1024)

async for chunk in provider.astream(messages, max_tokens=1024):
    if chunk.delta:
        print(chunk.delta, end="", flush=True)
```

## Message Types

### Message

```python
from anchor import Message

# Text message
msg = Message(role="user", content="Hello")

# Message with tool result
msg = Message(role="tool", content="42", tool_call_id="call_123")
```

| Field | Type | Description |
|---|---|---|
| `role` | `str` | `"user"`, `"assistant"`, `"system"`, `"tool"` |
| `content` | `str \| list[ContentBlock]` | Text or structured content |
| `tool_calls` | `list[ToolCall] \| None` | Tool calls (assistant messages) |
| `tool_call_id` | `str \| None` | Tool call ID (tool messages) |

### ContentBlock

```python
from anchor import ContentBlock

block = ContentBlock(type="text", text="Hello world")
block = ContentBlock(type="image", image_url="https://...")
```

## Tool Calling

```python
from anchor import ToolSchema, ToolCall, ToolResult, Message

# Define tool schema
tool_schema = ToolSchema(
    name="get_weather",
    description="Get weather for a city",
    input_schema={
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
)

# Invoke with tools
response = provider.invoke(messages, tools=[tool_schema])

# Check for tool calls
if response.tool_calls:
    for tc in response.tool_calls:
        print(f"Tool: {tc.name}, Args: {tc.arguments}")
        # Execute tool, then send result back
        result_msg = Message(
            role="tool",
            content="72°F, sunny",
            tool_call_id=tc.id,
        )
        messages.append(Message(role="assistant", content="", tool_calls=[tc]))
        messages.append(result_msg)
        response = provider.invoke(messages, tools=[tool_schema])
```

## LLMResponse

| Field | Type | Description |
|---|---|---|
| `content` | `str` | Response text |
| `tool_calls` | `list[ToolCall]` | Tool calls (if any) |
| `usage` | `Usage` | Token usage stats |
| `stop_reason` | `StopReason` | Why generation stopped |
| `model` | `str` | Model ID used |

### Usage

| Field | Type | Description |
|---|---|---|
| `input_tokens` | `int` | Input token count |
| `output_tokens` | `int` | Output token count |
| `total_tokens` | `int` | Total tokens |

### StopReason

| Value | Meaning |
|---|---|
| `StopReason.END_TURN` | Natural completion |
| `StopReason.MAX_TOKENS` | Hit token limit |
| `StopReason.TOOL_USE` | Model wants to call a tool |
| `StopReason.STOP_SEQUENCE` | Hit a stop sequence |

## StreamChunk

| Field | Type | Description |
|---|---|---|
| `delta` | `str \| None` | Text delta |
| `tool_call_delta` | `ToolCallDelta \| None` | Partial tool call |
| `usage` | `Usage \| None` | Final usage (last chunk) |
| `stop_reason` | `StopReason \| None` | Stop reason (last chunk) |

## FallbackProvider

Automatically falls back to alternative providers on failure.

```python
from anchor import FallbackProvider, create_provider

primary = create_provider("anthropic", model="claude-sonnet-4-20250514")
backup = create_provider("openai", model="gpt-4o")

provider = FallbackProvider(providers=[primary, backup])

# Uses primary; falls back to backup on error
response = provider.invoke(messages)
```

<fix-fallback>

### WRONG: Using try/except for LLM fallback

```python
# WRONG — manual fallback is verbose and misses edge cases
try:
    response = anthropic_provider.invoke(messages)
except Exception:
    response = openai_provider.invoke(messages)
```

### CORRECT: Use FallbackProvider

```python
from anchor import FallbackProvider

provider = FallbackProvider(providers=[anthropic_provider, openai_provider])
response = provider.invoke(messages)  # Automatic fallback
```
</fix-fallback>

## Error Handling

All provider errors inherit from `ProviderError`.

| Exception | Meaning |
|---|---|
| `ProviderError` | Base class for all provider errors |
| `AuthenticationError` | Invalid API key |
| `RateLimitError` | Rate limit exceeded |
| `ContentFilterError` | Content blocked by safety filter |
| `ModelNotFoundError` | Invalid model ID |
| `ServerError` | Provider server error (5xx) |
| `TimeoutError` | Request timed out |
| `ProviderNotInstalledError` | Optional provider package not installed |

```python
from anchor import ProviderError, RateLimitError

try:
    response = provider.invoke(messages)
except RateLimitError as e:
    print(f"Rate limited. Retry after: {e}")
except ProviderError as e:
    print(f"Provider error: {e}")
```

<fix-provider-install>

### WRONG: Importing provider without installing the extra

```python
# WRONG — raises ProviderNotInstalledError
provider = create_provider("anthropic", model="claude-sonnet-4-20250514")
# Error: pip install astro-anchor[anthropic] is required
```

### CORRECT: Install the provider extra first

```bash
pip install astro-anchor[anthropic]
```

```python
provider = create_provider("anthropic", model="claude-sonnet-4-20250514")
```
</fix-provider-install>

## BaseLLMProvider

Base class for implementing custom providers. Provides retry logic, timeout, and streaming support.

```python
from anchor import BaseLLMProvider, Message, LLMResponse, StreamChunk

class MyProvider(BaseLLMProvider):
    @property
    def model_id(self) -> str:
        return "my-model"

    @property
    def provider_name(self) -> str:
        return "my-provider"

    def _invoke(self, messages: list[Message], **kwargs) -> LLMResponse:
        # Implement actual API call
        ...

    def _stream(self, messages: list[Message], **kwargs):
        # Implement streaming
        yield StreamChunk(delta="Hello ")
        yield StreamChunk(delta="world!")
```

### Retry Logic

`BaseLLMProvider` automatically retries on transient errors (`ServerError`, `TimeoutError`, `RateLimitError`).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `max_retries` | `int` | `3` | Maximum retry attempts |
| `timeout` | `float` | `60.0` | Request timeout in seconds |

## Registering Custom Providers

```python
from anchor import register_provider, create_provider

register_provider("my-provider", MyProvider)

# Now usable via factory
provider = create_provider("my-provider", model="my-model")
```

## Cost Tracking

```python
from anchor import CostTracker, CostTrackingCallback, MODEL_PRICING, calculate_cost

# Check pricing
print(MODEL_PRICING)  # Dict of model -> (input_cost_per_1k, output_cost_per_1k)

# Calculate cost manually
cost = calculate_cost(model="claude-sonnet-4-20250514", input_tokens=1000, output_tokens=500)

# Track costs across pipeline
tracker = CostTracker()
pipeline = pipeline.add_callback(CostTrackingCallback(tracker))

# After running:
summary = tracker.summary()
print(f"Total: ${summary.total_cost:.4f}")
print(f"Entries: {summary.entries}")  # list[CostEntry]
```

### CostEntry

| Field | Type | Description |
|---|---|---|
| `model` | `str` | Model ID |
| `input_tokens` | `int` | Input tokens |
| `output_tokens` | `int` | Output tokens |
| `cost` | `float` | Calculated cost |

## LLMProvider Protocol

To create a provider from scratch (without `BaseLLMProvider`), implement these:

```python
from anchor import LLMProvider

class MyProvider:
    @property
    def model_id(self) -> str: ...

    @property
    def provider_name(self) -> str: ...

    def invoke(self, messages, *, tools=None, max_tokens=None,
               temperature=None, stop=None, **kwargs) -> LLMResponse: ...

    def stream(self, messages, *, tools=None, max_tokens=None,
               temperature=None, stop=None, **kwargs) -> Iterator[StreamChunk]: ...

    async def ainvoke(self, messages, *, tools=None, max_tokens=None,
                      temperature=None, stop=None, **kwargs) -> LLMResponse: ...

    async def astream(self, messages, *, tools=None, max_tokens=None,
                      temperature=None, stop=None, **kwargs) -> AsyncIterator[StreamChunk]: ...
```

<fix-protocol-vs-base>

### WRONG: Subclassing LLMProvider protocol

```python
# WRONG — LLMProvider is a Protocol, not a base class
class MyProvider(LLMProvider):
    ...
```

### CORRECT: Subclass BaseLLMProvider or implement structurally

```python
# Option A: Use BaseLLMProvider (recommended — gives you retries)
class MyProvider(BaseLLMProvider):
    def _invoke(self, messages, **kwargs) -> LLMResponse: ...
    def _stream(self, messages, **kwargs): ...

# Option B: Structural protocol (just implement the methods)
class MyProvider:
    def invoke(self, messages, **kwargs) -> LLMResponse: ...
    def stream(self, messages, **kwargs): ...
    async def ainvoke(self, messages, **kwargs) -> LLMResponse: ...
    async def astream(self, messages, **kwargs): ...
```
</fix-protocol-vs-base>
