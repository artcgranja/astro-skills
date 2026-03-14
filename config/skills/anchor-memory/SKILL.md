---
name: anchor-memory
description: Use when implementing conversation memory, persistent facts, memory eviction, graph memory, sliding window, summary buffer, or progressive summarization with anchor
---

<oneliner>Conversation memory management, persistent facts, eviction, graph memory, and memory-aware pipelines</oneliner>

# anchor Memory

<overview>
anchor provides a layered memory system: conversation memory (short-term), persistent fact storage (long-term), and graph memory (relational). `MemoryManager` coordinates all layers and plugs into `ContextPipeline` as a `MemoryProvider`.

**Package:** `pip install astro-anchor`
</overview>

## MemoryManager

The central coordinator for all memory types.

```python
from anchor import MemoryManager

memory = MemoryManager(conversation_tokens=4096)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `conversation_tokens` | `int` | `4096` | Token budget for conversation history |
| `tokenizer` | `Tokenizer \| None` | `None` | Custom tokenizer |
| `on_evict` | `Callable \| None` | `None` | Callback when turns are evicted |
| `persistent_store` | `MemoryEntryStore \| None` | `None` | Long-term fact storage |
| `conversation_memory` | `ConversationMemory \| None` | `None` | Custom conversation memory impl |

### Adding Messages

```python
memory.add_user_message("What is RAG?")
memory.add_assistant_message("RAG stands for Retrieval Augmented Generation...")
memory.add_system_message("You are a helpful assistant.")
memory.add_tool_message("Search results: ...")
```

### Persistent Facts

```python
from anchor import MemoryType

# Add a fact
entry = memory.add_fact(
    content="User prefers Python examples",
    tags=["preferences"],
    memory_type=MemoryType.SEMANTIC,
)

# Search facts
results = memory.search_facts("user preferences", top_k=5)

# Delete a fact
memory.delete_fact(entry.id)
```

### Integrating with Pipeline

```python
from anchor import ContextPipeline

pipeline = (
    ContextPipeline(max_tokens=8192)
    .with_memory(memory)  # MemoryManager satisfies MemoryProvider protocol
    .add_step(...)
)
```

## Conversation Memory Types

### SlidingWindowMemory (default)

Keeps the most recent turns within a token budget. FIFO eviction.

```python
from anchor import SlidingWindowMemory

conv_memory = SlidingWindowMemory(
    max_tokens=4096,
    tokenizer=my_tokenizer,
    on_evict=my_evict_callback,
)

memory = MemoryManager(conversation_memory=conv_memory)
```

### SummaryBufferMemory

Summarizes older turns when the buffer fills up.

```python
from anchor import SummaryBufferMemory

conv_memory = SummaryBufferMemory(
    max_tokens=4096,
    summarize_fn=my_summarize_function,  # (list[ConversationTurn]) -> str
    summary_tokens=512,
)
```

### ProgressiveSummarizationMemory

Multi-tier summarization with configurable compaction.

```python
from anchor import ProgressiveSummarizationMemory, TierCompactor

conv_memory = ProgressiveSummarizationMemory(
    max_tokens=4096,
    tiers=[
        TierCompactor(name="recent", max_tokens=2048, compaction_strategy=None),
        TierCompactor(name="summary", max_tokens=1024, compaction_strategy=my_summarizer),
        TierCompactor(name="archive", max_tokens=512, compaction_strategy=my_deep_summarizer),
    ],
)
```

<fix-conversation-memory>

### WRONG: Passing conversation memory as `persistent_store`

```python
# WRONG — SlidingWindowMemory is a ConversationMemory, not a MemoryEntryStore
memory = MemoryManager(persistent_store=SlidingWindowMemory(max_tokens=4096))
```

### CORRECT: Use the `conversation_memory` parameter

```python
memory = MemoryManager(conversation_memory=SlidingWindowMemory(max_tokens=4096))
```
</fix-conversation-memory>

## Eviction Strategies

Control how `SlidingWindowMemory` removes turns when the buffer is full.

| Strategy | Behavior |
|---|---|
| `FIFOEviction` | Remove oldest turns first (default) |
| `ImportanceEviction` | Remove least-important turns (by score) |
| `PairedEviction` | Evict user-assistant pairs together |

```python
from anchor import SlidingWindowMemory, ImportanceEviction

conv_memory = SlidingWindowMemory(
    max_tokens=4096,
    eviction_strategy=ImportanceEviction(score_fn=my_importance_scorer),
)
```

## Eviction-to-Long-Term Promotion

Automatically promote evicted conversation turns to long-term memory.

```python
from anchor import (
    MemoryManager,
    SlidingWindowMemory,
    create_eviction_promoter,
    InMemoryEntryStore,
)

store = InMemoryEntryStore()
promoter = create_eviction_promoter(
    extractor=my_memory_extractor,
    store=store,
    consolidator=my_consolidator,  # optional dedup
)

conv_memory = SlidingWindowMemory(max_tokens=4096, on_evict=promoter)
memory = MemoryManager(conversation_memory=conv_memory, persistent_store=store)
```

## Memory Consolidation

Deduplicate and merge similar memory entries.

```python
from anchor import SimilarityConsolidator

consolidator = SimilarityConsolidator(
    similarity_fn=my_similarity_fn,
    threshold=0.85,
)
```

## Decay Functions

Score memories by recency — older memories decay in relevance.

| Decay | Curve |
|---|---|
| `ExponentialRecencyScorer` | Exponential decay |
| `LinearRecencyScorer` | Linear decay |
| `EbbinghausDecay` | Ebbinghaus forgetting curve |
| `LinearDecay` | Simple linear decay |

```python
from anchor import ExponentialRecencyScorer

scorer = ExponentialRecencyScorer(half_life_hours=48)
score = scorer.score(memory_entry)
```

## Persistent Stores

| Store | Description |
|---|---|
| `InMemoryEntryStore` | In-memory (testing/prototyping) |
| `JsonFileMemoryStore` | JSON file persistence |

```python
from anchor import JsonFileMemoryStore

store = JsonFileMemoryStore(file_path="memories.json")
memory = MemoryManager(persistent_store=store)
```

## Graph Memory

Entity-relationship graph for relational memory.

```python
from anchor import SimpleGraphMemory

graph = SimpleGraphMemory()

# Add entities and relations
graph.add_entity("alice", {"type": "person", "role": "engineer"})
graph.add_entity("project-x", {"type": "project"})
graph.add_relation("alice", "works_on", "project-x")

# Query neighbors
neighbors = graph.get_neighbors("alice", max_depth=2)
```

### Graph Retrieval Pipeline Step

```python
from anchor import graph_retrieval_step

step = graph_retrieval_step(
    graph=graph,
    store=entry_store,
    entity_extractor=my_entity_extractor,  # (str) -> list[str]
    max_depth=2,
    max_items=5,
)

pipeline = ContextPipeline(max_tokens=8192).add_step(step)
```

## Auto-Promotion Pipeline Step

Extract memories from context as a side effect (items pass through unchanged).

```python
from anchor import auto_promotion_step

step = auto_promotion_step(
    extractor=my_memory_extractor,
    store=entry_store,
    consolidator=my_consolidator,
    on_error="skip",  # Don't crash pipeline if extraction fails
)
```

## Memory Garbage Collection

Clean up old or low-relevance entries.

```python
from anchor import MemoryGarbageCollector

gc = MemoryGarbageCollector(
    store=entry_store,
    decay_fn=ExponentialRecencyScorer(half_life_hours=72),
    min_score=0.1,
)

stats = gc.collect()
# stats.entries_scanned, stats.entries_removed
```

## Memory Context Enricher

Enrich queries with recent conversation context for better retrieval.

```python
from anchor import MemoryContextEnricher

enricher = MemoryContextEnricher(
    max_items=5,
    template="{query}\n\nConversation context: {context}",
)

pipeline = ContextPipeline(max_tokens=8192).with_query_enricher(enricher)
```

## Complete Memory Example

```python
from anchor import (
    MemoryManager,
    SlidingWindowMemory,
    InMemoryEntryStore,
    JsonFileMemoryStore,
    create_eviction_promoter,
    ContextPipeline,
    MemoryContextEnricher,
    retriever_step,
    AnthropicFormatter,
)

# Setup persistent store
store = JsonFileMemoryStore(file_path="memories.json")

# Setup eviction promoter
promoter = create_eviction_promoter(
    extractor=my_extractor,
    store=store,
)

# Setup memory manager
memory = MemoryManager(
    conversation_memory=SlidingWindowMemory(max_tokens=4096, on_evict=promoter),
    persistent_store=store,
)

# Build pipeline with memory
pipeline = (
    ContextPipeline(max_tokens=8192)
    .with_memory(memory)
    .with_query_enricher(MemoryContextEnricher(max_items=3))
    .add_step(retriever_step("search", my_retriever, top_k=10))
    .with_formatter(AnthropicFormatter())
    .add_system_prompt("You are a helpful assistant with long-term memory.")
)

# Conversation loop
memory.add_user_message("What is RAG?")
result = pipeline.build("What is RAG?")
memory.add_assistant_message(result.formatted)
```

<fix-memory-order>

### WRONG: Adding memory after pipeline build

```python
# WRONG — memory items won't be in the context
result = pipeline.build("query")
memory.add_user_message("query")  # Too late!
```

### CORRECT: Add messages before building

```python
memory.add_user_message("query")
result = pipeline.build("query")
memory.add_assistant_message(result.formatted)
```
</fix-memory-order>
