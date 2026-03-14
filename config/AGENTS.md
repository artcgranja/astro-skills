# Anchor Skills — Cross-Cutting Instructions

When any anchor skill is active, follow these rules:

## Package Name
- The pip package is **`astro-anchor`**, NOT `anchor` or `anchor-ai`
- Install: `pip install astro-anchor` or `uv add astro-anchor`
- Optional extras: `astro-anchor[anthropic]`, `astro-anchor[openai]`, `astro-anchor[groq]`, `astro-anchor[google]`, `astro-anchor[mcp]`

## Import Convention
- Always import from `anchor`: `from anchor import ContextPipeline, ContextItem`
- Never import from internal submodules like `anchor.pipeline.pipeline`

## Design Patterns
- **Fluent chaining:** All builder methods return `self` — chain them: `pipeline.add_step(...).with_memory(...).with_formatter(...)`
- **Factory functions over manual construction:** Use `retriever_step()`, `filter_step()`, `reranker_step()` instead of building `PipelineStep` manually
- **Protocol-based extension:** Implement protocols (`Retriever`, `PostProcessor`, `Reranker`, etc.), don't subclass
- **Sync and async parity:** Most components have sync and async variants (`build`/`abuild`, `retrieve`/`aretrieve`)

## Error Handling
- anchor exceptions inherit from `AstroContextError`
- Pipeline steps support `on_error="skip"` for fault tolerance
- Use `FallbackProvider` for LLM resilience, not try/except wrappers

## Token Awareness
- Always specify `max_tokens` on `ContextPipeline`
- Use `TokenBudget` for per-source allocation in complex pipelines
- `TiktokenCounter` is the default tokenizer — override via the `tokenizer` parameter
