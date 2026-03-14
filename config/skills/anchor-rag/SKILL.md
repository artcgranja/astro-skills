---
name: anchor-rag
description: Use when building retrieval-augmented generation with anchor — ingestion, chunking, retrievers, rerankers, query transformation, routers, evaluation
---

<oneliner>Document ingestion, retrieval, reranking, query transformation, and RAG evaluation</oneliner>

# anchor RAG

<overview>
anchor provides a full RAG pipeline: ingest documents → chunk → index → retrieve → rerank → evaluate. All components plug into `ContextPipeline` via factory step functions.

**Package:** `pip install astro-anchor`
</overview>

## Document Ingestion

### DocumentIngester

Orchestrates parsing, chunking, and metadata extraction.

```python
from anchor import DocumentIngester, RecursiveCharacterChunker, MetadataEnricher

ingester = DocumentIngester(
    chunker=RecursiveCharacterChunker(chunk_size=512, chunk_overlap=50),
    enricher=MetadataEnricher(),
)

# Ingest a file
items = ingester.ingest_file("docs/guide.md")

# Ingest raw text
items = ingester.ingest_text("Some content...", doc_id="manual-1")

# Ingest a directory
items = ingester.ingest_directory("docs/", recursive=True)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `chunker` | `Chunker \| None` | `None` | Chunking strategy. Defaults to `RecursiveCharacterChunker`. |
| `tokenizer` | `Tokenizer \| None` | `None` | Token counter for chunk sizing. |
| `parsers` | `dict[str, DocumentParser] \| None` | `None` | File extension → parser mapping. |
| `enricher` | `MetadataEnricher \| None` | `None` | Metadata enrichment. |
| `source_type` | `SourceType` | `RETRIEVAL` | Source type for generated items. |
| `priority` | `int` | `5` | Default priority for items. |

### Built-in Parsers

| Parser | Extensions | Notes |
|---|---|---|
| `PlainTextParser` | `.txt` | Plain text |
| `MarkdownParser` | `.md` | Markdown with section awareness |
| `HTMLParser` | `.html`, `.htm` | HTML stripping |
| `PDFParser` | `.pdf` | Requires `pypdf` |

## Chunkers

| Chunker | Best For |
|---|---|
| `FixedSizeChunker` | Uniform chunks by token count |
| `RecursiveCharacterChunker` | General-purpose text splitting |
| `SentenceChunker` | Sentence-boundary-aware splitting |
| `SemanticChunker` | Embedding-based semantic boundaries |
| `ParentChildChunker` | Hierarchical parent-child relationships |
| `TableAwareChunker` | Documents with tables |
| `CodeChunker` | Source code files |

<ex-chunkers>

### RecursiveCharacterChunker (most common)

```python
from anchor import RecursiveCharacterChunker

chunker = RecursiveCharacterChunker(
    chunk_size=512,
    chunk_overlap=50,
    separators=["\n\n", "\n", ". ", " "],
)
```

### SemanticChunker (embedding-aware)

```python
from anchor import SemanticChunker

chunker = SemanticChunker(
    embed_fn=my_embed_function,
    similarity_threshold=0.75,
    max_chunk_size=1024,
)
```

### ParentChildChunker (hierarchical)

```python
from anchor import ParentChildChunker, ParentExpander

chunker = ParentChildChunker(
    parent_chunk_size=1024,
    child_chunk_size=256,
)

# Use ParentExpander in pipeline to retrieve children, expand to parents
expander = ParentExpander(document_store=doc_store)
```

### CodeChunker

```python
from anchor import CodeChunker

chunker = CodeChunker(
    max_chunk_size=512,
    language="python",
)
```
</ex-chunkers>

## Retrievers

### DenseRetriever

Embedding-based retrieval with vector store.

```python
from anchor import DenseRetriever, InMemoryVectorStore, InMemoryContextStore

vector_store = InMemoryVectorStore()
context_store = InMemoryContextStore()

retriever = DenseRetriever(
    vector_store=vector_store,
    context_store=context_store,
    embed_fn=my_embed_function,
)

# Index items
retriever.index(items)

# Retrieve
results = retriever.retrieve(query, top_k=10)
```

### SparseRetriever

Keyword-based (BM25-style) retrieval.

```python
from anchor import SparseRetriever

retriever = SparseRetriever(context_store=context_store)
retriever.index(items)
results = retriever.retrieve(query, top_k=10)
```

### HybridRetriever

Combines dense and sparse retrieval with score fusion.

```python
from anchor import HybridRetriever

retriever = HybridRetriever(
    dense=dense_retriever,
    sparse=sparse_retriever,
    dense_weight=0.7,
    sparse_weight=0.3,
)
```

### RoutedRetriever

Routes queries to different retrievers based on rules.

```python
from anchor import RoutedRetriever, KeywordRouter, MetadataRouter, CallbackRouter

# Route by keywords
router = KeywordRouter(rules={"technical": ["api", "code"], "general": ["how", "what"]})
retriever = RoutedRetriever(
    router=router,
    retrievers={"technical": tech_retriever, "general": gen_retriever},
    default="general",
)
```

### LateInteractionRetriever

Token-level similarity scoring (ColBERT-style).

```python
from anchor import LateInteractionRetriever, MaxSimScorer

scorer = MaxSimScorer(encode_fn=my_token_encoder)
retriever = LateInteractionRetriever(
    scorer=scorer,
    context_store=context_store,
)
```

<fix-retriever-index>

### WRONG: Forgetting to index before retrieving

```python
# WRONG — retriever has no items indexed
retriever = DenseRetriever(vector_store=vs, context_store=cs, embed_fn=embed)
results = retriever.retrieve(query, top_k=10)  # Returns empty
```

### CORRECT: Index items first

```python
retriever = DenseRetriever(vector_store=vs, context_store=cs, embed_fn=embed)
retriever.index(items)  # Index first!
results = retriever.retrieve(query, top_k=10)
```
</fix-retriever-index>

## Integrating Retrievers into Pipeline

```python
from anchor import ContextPipeline, retriever_step, reranker_step, filter_step

pipeline = (
    ContextPipeline(max_tokens=8192)
    .add_step(retriever_step("search", my_retriever, top_k=20))
    .add_step(filter_step("score-gate", lambda item: item.score > 0.3))
    .add_step(reranker_step("rerank", my_reranker, top_k=5))
)
```

## Rerankers

| Reranker | Description |
|---|---|
| `ScoreReranker` | Sort by existing score |
| `CrossEncoderReranker` | Cross-encoder model scoring |
| `CohereReranker` | Cohere Rerank API |
| `FlashRankReranker` | FlashRank local model |
| `RoundRobinReranker` | Interleave from multiple sources |
| `RerankerPipeline` | Chain multiple rerankers sequentially |

<ex-reranker>

```python
from anchor import CrossEncoderReranker, RerankerPipeline, ScoreReranker

# Single reranker
reranker = CrossEncoderReranker(model_name="cross-encoder/ms-marco-MiniLM-L-6-v2")

# Chained rerankers
reranker = RerankerPipeline(
    rerankers=[
        ScoreReranker(),               # Sort by initial score
        CrossEncoderReranker(model_name="cross-encoder/ms-marco-MiniLM-L-6-v2"),
    ],
    top_k=5,
)
```
</ex-reranker>

## Query Transformation

Expand or rewrite queries for better retrieval.

| Transformer | Strategy |
|---|---|
| `MultiQueryTransformer` | Generate N query paraphrases |
| `HyDETransformer` | Generate hypothetical document, embed it |
| `DecompositionTransformer` | Break complex query into sub-queries |
| `StepBackTransformer` | Abstract query to broader concept |
| `ContextualQueryTransformer` | Rewrite using conversation context |
| `ConversationRewriter` | Resolve coreferences from chat history |

<ex-query-transform>

### Multi-Query with Pipeline Step

```python
from anchor import query_transform_step, MultiQueryTransformer

transformer = MultiQueryTransformer(
    generate_fn=my_llm_paraphrase,
    num_queries=3,
)

pipeline = ContextPipeline(max_tokens=8192).add_step(
    query_transform_step("multi-query", transformer, my_retriever, top_k=10)
)
```

### HyDE (Hypothetical Document Embedding)

```python
from anchor import HyDETransformer

transformer = HyDETransformer(generate_fn=my_llm_generate)
```

### Query Transform Pipeline

```python
from anchor import QueryTransformPipeline

transform_pipeline = QueryTransformPipeline(
    transformers=[ConversationRewriter(rewrite_fn=my_fn), MultiQueryTransformer(generate_fn=my_fn)],
)
```
</ex-query-transform>

## Query Classification & Routing

Route queries to different retrievers based on classification.

```python
from anchor import classified_retriever_step, KeywordClassifier

classifier = KeywordClassifier(
    rules={"technical": ["api", "code", "function"], "conceptual": ["what", "why", "explain"]},
    default="conceptual",
)

step = classified_retriever_step(
    "router",
    classifier=classifier,
    retrievers={"technical": api_retriever, "conceptual": docs_retriever},
    default="conceptual",
    top_k=10,
)
```

| Classifier | How It Classifies |
|---|---|
| `KeywordClassifier` | Keyword matching rules |
| `EmbeddingClassifier` | Embedding similarity to class exemplars |
| `CallbackClassifier` | Custom function |

## Evaluation

### Retrieval Metrics

```python
from anchor import PipelineEvaluator, RetrievalMetricsCalculator

calculator = RetrievalMetricsCalculator()
metrics = calculator.calculate(
    retrieved=["doc1", "doc2", "doc3"],
    relevant=["doc1", "doc3", "doc5"],
    k=3,
)
# metrics.precision_at_k, metrics.recall_at_k, metrics.ndcg_at_k, metrics.mrr
```

### Full RAG Evaluation (with LLM judge)

```python
from anchor import LLMRAGEvaluator

evaluator = LLMRAGEvaluator(llm=my_provider)
metrics = evaluator.evaluate(
    query="What is RAG?",
    answer="RAG is...",
    contexts=["RAG stands for...", "Retrieval augmented..."],
)
# metrics.faithfulness, metrics.relevance, metrics.coherence
```

### A/B Testing

```python
from anchor import ABTestRunner, EvaluationDataset, EvaluationSample

dataset = EvaluationDataset(samples=[
    EvaluationSample(query="What is RAG?", relevant_ids=["doc1"]),
])

runner = ABTestRunner(
    pipeline_a=pipeline_v1,
    pipeline_b=pipeline_v2,
    metrics_calculator=RetrievalMetricsCalculator(),
)
result = runner.run(dataset)
# result.a_metrics, result.b_metrics, result.winner
```

### Batch Evaluation

```python
from anchor import BatchEvaluator

batch = BatchEvaluator(pipeline=pipeline, calculator=calculator)
results = batch.evaluate(dataset)
```

<fix-eval-ids>

### WRONG: Comparing ContextItem objects in evaluation

```python
# WRONG — evaluation compares IDs, not objects
metrics = calculator.calculate(retrieved=items, relevant=expected_items)
```

### CORRECT: Pass ID strings

```python
metrics = calculator.calculate(
    retrieved=[item.id for item in items],
    relevant=["doc1", "doc3"],
    k=5,
)
```
</fix-eval-ids>

## Storage Backends

| Store | Protocol | Description |
|---|---|---|
| `InMemoryVectorStore` | `VectorStore` | In-memory vector storage |
| `InMemoryContextStore` | `ContextStore` | In-memory context item storage |
| `InMemoryDocumentStore` | `DocumentStore` | In-memory document storage |

```python
from anchor import InMemoryVectorStore, InMemoryContextStore

vector_store = InMemoryVectorStore()
context_store = InMemoryContextStore()
```

## Complete RAG Pipeline Example

```python
from anchor import (
    ContextPipeline,
    DocumentIngester,
    RecursiveCharacterChunker,
    DenseRetriever,
    InMemoryVectorStore,
    InMemoryContextStore,
    AnthropicFormatter,
    retriever_step,
    reranker_step,
    filter_step,
    ScoreReranker,
)

# 1. Ingest
ingester = DocumentIngester(chunker=RecursiveCharacterChunker(chunk_size=512))
items = ingester.ingest_directory("docs/")

# 2. Index
vector_store = InMemoryVectorStore()
context_store = InMemoryContextStore()
retriever = DenseRetriever(
    vector_store=vector_store,
    context_store=context_store,
    embed_fn=my_embed_fn,
)
retriever.index(items)

# 3. Build pipeline
pipeline = (
    ContextPipeline(max_tokens=8192)
    .add_step(retriever_step("search", retriever, top_k=20))
    .add_step(filter_step("score-gate", lambda item: item.score > 0.3))
    .add_step(reranker_step("rerank", ScoreReranker(), top_k=5))
    .with_formatter(AnthropicFormatter())
    .add_system_prompt("Answer based on the provided context.")
)

# 4. Query
result = pipeline.build("How does context engineering work?")
print(result.formatted)
```
