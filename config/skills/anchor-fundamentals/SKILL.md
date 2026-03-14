---
name: anchor-fundamentals
description: Use when writing code that imports anchor, creates ContextPipeline, ContextItem, QueryBundle, TokenBudget, formatters, or observability components
---

<oneliner>Core anchor pipeline, context items, token budgets, formatters, and observability</oneliner>

# anchor Fundamentals

<overview>
anchor is a context engineering toolkit for AI applications. The central abstraction is `ContextPipeline`, which assembles context from multiple sources into a token-aware, priority-ranked context window.

**Package:** `pip install astro-anchor` (NOT `anchor` or `anchor-ai`)
**Import:** `from anchor import ...` (always from the top-level `anchor` module)
</overview>

## Installation

```bash
pip install astro-anchor
# or
uv add astro-anchor
```

Optional extras for LLM providers:
```bash
pip install astro-anchor[anthropic]   # Anthropic Claude
pip install astro-anchor[openai]      # OpenAI
pip install astro-anchor[groq]        # Groq
pip install astro-anchor[google]      # Google Gemini
pip install astro-anchor[mcp]         # MCP bridge (requires fastmcp)
```

## Core Types

### ContextItem

The atomic unit of context flowing through the pipeline. Immutable (frozen dataclass).

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `str` | auto UUID | Unique identifier |
| `content` | `str` | (required) | Text content |
| `source` | `SourceType` | (required) | Origin: `RETRIEVAL`, `MEMORY`, `SYSTEM`, `USER`, `TOOL`, `CONVERSATION` |
| `score` | `float` | `0.0` | Relevance score [0.0–1.0] |
| `priority` | `int` | `5` | Priority ranking [1–10], higher = more important |
| `token_count` | `int` | `0` | Number of tokens (set by pipeline) |
| `metadata` | `dict[str, Any]` | `{}` | Arbitrary metadata |

```python
from anchor import ContextItem, SourceType

item = ContextItem(
    content="RAG stands for Retrieval Augmented Generation",
    source=SourceType.RETRIEVAL,
    score=0.92,
    priority=7,
    metadata={"doc_id": "intro-rag"},
)
```

### QueryBundle

Encapsulates a query flowing through the pipeline.

| Field | Type | Default | Description |
|---|---|---|---|
| `query_str` | `str` | (required) | Original query text |
| `embedding` | `list[float] \| None` | `None` | Pre-computed embedding |
| `metadata` | `dict[str, Any]` | `{}` | Query metadata |
| `chat_history` | `list[ConversationTurn]` | `[]` | Conversation history |

```python
from anchor import QueryBundle

query = QueryBundle(query_str="What is context engineering?")
```

### ContextResult

Returned by `pipeline.build()` / `pipeline.abuild()`.

| Field | Type | Description |
|---|---|---|
| `items` | `list[ContextItem]` | Final context items |
| `formatted` | `str` | Formatted output string |
| `diagnostics` | `PipelineDiagnostics` | Timing and step info |
| `window` | `ContextWindow` | Token-aware window |

## ContextPipeline

<ex-pipeline-basic>

### Basic Setup

```python
from anchor import (
    ContextPipeline,
    AnthropicFormatter,
    retriever_step,
)

pipeline = (
    ContextPipeline(max_tokens=8192)
    .add_step(retriever_step("search", my_retriever, top_k=10))
    .with_formatter(AnthropicFormatter())
    .add_system_prompt("You are a helpful assistant.")
)

result = pipeline.build("What is context engineering?")
print(result.formatted)
```
</ex-pipeline-basic>

<ex-pipeline-async>

### Async Pipeline

```python
result = await pipeline.abuild("What is context engineering?")
```
</ex-pipeline-async>

### Pipeline Constructor

| Parameter | Type | Default | Description |
|---|---|---|---|
| `max_tokens` | `int` | `8192` | Maximum token budget. Must be positive. |
| `tokenizer` | `Tokenizer \| None` | `None` | Custom tokenizer. Falls back to `TiktokenCounter`. |
| `budget` | `TokenBudget \| None` | `None` | Per-source token allocation. |

### Chaining Methods (all return `self`)

| Method | Description |
|---|---|
| `add_step(step)` | Add a `PipelineStep` |
| `with_memory(memory)` | Attach a `MemoryProvider` |
| `with_formatter(formatter)` | Set output formatter |
| `with_budget(budget)` | Attach `TokenBudget` |
| `with_query_enricher(enricher)` | Attach query enricher for memory-aware expansion |
| `add_system_prompt(content, priority=10)` | Add system prompt as high-priority item |
| `add_callback(callback)` | Register event callback |

### Execution

| Method | Description |
|---|---|
| `build(query)` | Synchronous execution → `ContextResult` |
| `abuild(query)` | Async execution → `ContextResult` |

Both accept `str` (auto-wrapped to `QueryBundle`) or `QueryBundle`.

## Pipeline Steps

<fix-manual-step>

### WRONG: Building PipelineStep manually

```python
# WRONG — verbose and error-prone
from anchor import PipelineStep

step = PipelineStep(
    name="search",
    fn=lambda items, query: items + retriever.retrieve(query, top_k=10),
    is_async=False,
)
```

### CORRECT: Use factory functions

```python
from anchor import retriever_step

step = retriever_step("search", my_retriever, top_k=10)
```
</fix-manual-step>

### Factory Functions

| Function | Creates a step that... |
|---|---|
| `retriever_step(name, retriever, top_k=10)` | Appends retrieved items |
| `async_retriever_step(name, retriever, top_k=10)` | Async retrieval |
| `filter_step(name, predicate)` | Removes items where `predicate(item)` is `False` |
| `postprocessor_step(name, processor)` | Runs a `PostProcessor` |
| `async_postprocessor_step(name, processor)` | Async post-processing |
| `reranker_step(name, reranker, top_k=10)` | Reranks and keeps top-k |
| `async_reranker_step(name, reranker, top_k=10)` | Async reranking |
| `query_transform_step(name, transformer, retriever, top_k=10)` | Multi-query with RRF fusion |
| `classified_retriever_step(name, classifier, retrievers, default, top_k=10)` | Routes query to classifier-selected retriever |
| `auto_promotion_step(extractor, store, consolidator, name, on_error)` | Extracts and stores memories (side-effect only) |
| `graph_retrieval_step(graph, store, entity_extractor, ...)` | BFS traversal on graph memory |

### Decorator-Based Steps

```python
pipeline = ContextPipeline(max_tokens=8192)

@pipeline.step
def add_metadata(items, query):
    """Sync step — receives and returns list[ContextItem]."""
    return [item for item in items if item.score > 0.3]

@pipeline.async_step
async def enrich(items, query):
    """Async step — same signature, but async."""
    enriched = await fetch_extra_context(query.query_str)
    return items + enriched
```

<fix-async-step-decorator>

### WRONG: Using `@pipeline.step` for async functions

```python
# WRONG — raises TypeError
@pipeline.step
async def my_step(items, query):
    return items
```

### CORRECT: Use `@pipeline.async_step`

```python
@pipeline.async_step
async def my_step(items, query):
    return items
```
</fix-async-step-decorator>

## TokenBudget

Fine-grained per-source token allocation.

```python
from anchor import ContextPipeline, TokenBudget, BudgetAllocation, SourceType

budget = TokenBudget(
    max_tokens=8192,
    allocations=[
        BudgetAllocation(source=SourceType.SYSTEM, fraction=0.1),
        BudgetAllocation(source=SourceType.MEMORY, fraction=0.2),
        BudgetAllocation(source=SourceType.RETRIEVAL, fraction=0.7),
    ],
)

pipeline = ContextPipeline(max_tokens=8192).with_budget(budget)
```

<fix-token-budget>

### WRONG: Using non-existent presets

```python
# WRONG — TokenBudget.SMALL, TokenBudget.MEDIUM do not exist
budget = TokenBudget.MEDIUM
```

### CORRECT: Use the constructor or helper functions

```python
from anchor import TokenBudget, default_rag_budget, default_chat_budget, default_agent_budget

budget = TokenBudget(max_tokens=8192)
# or use built-in presets:
budget = default_rag_budget(max_tokens=8192)
budget = default_chat_budget(max_tokens=4096)
budget = default_agent_budget(max_tokens=16384)
```
</fix-token-budget>

## Formatters

Formatters convert the context window into provider-specific output.

| Formatter | Use with |
|---|---|
| `AnthropicFormatter` | Claude / Anthropic API |
| `OpenAIFormatter` | OpenAI API |
| `GenericTextFormatter` | Any text-based provider |

```python
from anchor import AnthropicFormatter, OpenAIFormatter, GenericTextFormatter

pipeline = ContextPipeline(max_tokens=8192).with_formatter(AnthropicFormatter())
```

<fix-formatter>

### WRONG: Forgetting to set a formatter

```python
# WRONG — uses BaseFormatter which may not format optimally for your provider
pipeline = ContextPipeline(max_tokens=8192)
result = pipeline.build("query")
# result.formatted may not be in the format your LLM expects
```

### CORRECT: Always set the appropriate formatter

```python
pipeline = ContextPipeline(max_tokens=8192).with_formatter(AnthropicFormatter())
```
</fix-formatter>

## Observability

### Tracing

```python
from anchor import Tracer, TracingCallback, ConsoleSpanExporter

tracer = Tracer()
tracer.add_exporter(ConsoleSpanExporter())

pipeline = (
    ContextPipeline(max_tokens=8192)
    .add_callback(TracingCallback(tracer))
    .add_step(retriever_step("search", my_retriever))
)
```

### Span Exporters

| Exporter | Output |
|---|---|
| `ConsoleSpanExporter` | Prints spans to stdout |
| `InMemorySpanExporter` | Stores spans in memory (testing) |
| `FileSpanExporter` | Writes spans to a JSON file |
| `OTLPSpanExporter` | Sends spans via OTLP protocol |

### Cost Tracking

```python
from anchor import CostTracker, CostTrackingCallback

tracker = CostTracker()
pipeline = pipeline.add_callback(CostTrackingCallback(tracker))

# After pipeline runs:
summary = tracker.summary()
print(f"Total cost: ${summary.total_cost:.4f}")
```

### PipelineCallback Protocol

Implement any subset of these methods for custom observability:

```python
from anchor import PipelineCallback

class MyCallback:
    def on_pipeline_start(self, query): ...
    def on_step_start(self, step_name, items): ...
    def on_step_end(self, step_name, items, time_ms): ...
    def on_step_error(self, step_name, error): ...
    def on_pipeline_end(self, result): ...

pipeline.add_callback(MyCallback())
```

## Protocols

anchor uses Python `Protocol` classes for extensibility. Implement the protocol — don't subclass.

| Protocol | Required Method | Used By |
|---|---|---|
| `Retriever` | `retrieve(query, top_k) -> list[ContextItem]` | `retriever_step()` |
| `AsyncRetriever` | `aretrieve(query, top_k) -> list[ContextItem]` | `async_retriever_step()` |
| `PostProcessor` | `process(items, query) -> list[ContextItem]` | `postprocessor_step()` |
| `Reranker` | `rerank(query, items, top_k) -> list[ContextItem]` | `reranker_step()` |
| `Tokenizer` | `count_tokens(text) -> int` | `ContextPipeline(tokenizer=...)` |
| `Formatter` | `format(window) -> str` | `with_formatter()` |
| `MemoryProvider` | `get_context_items() -> list[ContextItem]` | `with_memory()` |

<fix-protocol>

### WRONG: Subclassing protocols

```python
# WRONG — protocols are structural, not inheritance-based
class MyRetriever(Retriever):
    def retrieve(self, query, top_k=10):
        return []
```

### CORRECT: Just implement the method signature

```python
class MyRetriever:
    def retrieve(self, query, top_k=10):
        return []
```
</fix-protocol>

## Exceptions

All anchor exceptions inherit from `AstroContextError`.

| Exception | Raised When |
|---|---|
| `PipelineExecutionError` | A pipeline step fails (wraps original error) |
| `RetrieverError` | Retrieval fails |
| `IngestionError` | Document parsing or chunking fails |
| `FormatterError` | Formatting fails |
| `StorageError` | Storage backend operation fails |
| `TokenBudgetExceededError` | Token budget is exceeded |

<fix-import>

### WRONG: Importing from internal modules

```python
# WRONG — internal module paths are not part of the public API
from anchor.pipeline.pipeline import ContextPipeline
from anchor.models.context import ContextItem
```

### CORRECT: Import from the top-level anchor module

```python
from anchor import ContextPipeline, ContextItem
```
</fix-import>
