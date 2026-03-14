---
name: anchor-agents
description: Use when building AI agents with anchor — Agent class, tools, skills, MCP server/client integration, streaming chat
---

<oneliner>Agent framework with tools, skills, MCP bridge, and streaming conversation</oneliner>

# anchor Agents

<overview>
anchor's `Agent` class combines a `ContextPipeline` with an LLM provider for tool-using conversational agents. It supports streaming chat, custom tools, skill registries, and MCP server integration.

**Package:** `pip install astro-anchor[anthropic]` (or whichever LLM provider you need)
**MCP support:** `pip install astro-anchor[mcp]`
</overview>

## Agent

### Basic Setup

```python
from anchor import Agent

agent = (
    Agent(model="claude-sonnet-4-20250514")
    .with_system_prompt("You are a helpful coding assistant.")
)

# Streaming chat
for chunk in agent.chat("Explain context engineering"):
    print(chunk, end="", flush=True)

# Full response
response = agent.chat_full("Explain context engineering")
```

### Constructor

| Parameter | Type | Default | Description |
|---|---|---|---|
| `model` | `str` | `"claude-haiku-4-5-20251001"` | Model identifier |
| `api_key` | `str \| None` | `None` | API key (falls back to env var) |
| `llm` | `LLMProvider \| None` | `None` | Custom LLM provider instance |
| `fallbacks` | `list[str] \| None` | `None` | Fallback model IDs |
| `max_tokens` | `int` | `16384` | Context window budget |
| `max_response_tokens` | `int` | `1024` | Max tokens per response |
| `max_rounds` | `int` | `10` | Max tool-use rounds per chat |

### Configuration Chain (all return `self`)

| Method | Description |
|---|---|
| `with_system_prompt(prompt)` | Set system prompt |
| `with_memory(memory)` | Attach `MemoryManager` |
| `with_tools(tools)` | Add `list[AgentTool]` |
| `with_skill(skill)` | Register a `Skill` |
| `with_skills(skills)` | Register multiple skills |
| `with_mcp_servers(configs)` | Connect to MCP servers |

### Chat Methods

| Method | Returns | Description |
|---|---|---|
| `chat(message)` | `Iterator[str]` | Streaming sync chat |
| `achat(message)` | `AsyncGenerator[str, None]` | Streaming async chat |
| `chat_full(message)` | `str` | Complete response (sync) |
| `achat_full(message)` | `str` | Complete response (async) |

<fix-streaming>

### WRONG: Not consuming the stream

```python
# WRONG — chat() returns an iterator, not a string
response = agent.chat("Hello")
print(response)  # Prints iterator object
```

### CORRECT: Iterate over the stream

```python
for chunk in agent.chat("Hello"):
    print(chunk, end="", flush=True)

# Or use chat_full() for complete response
response = agent.chat_full("Hello")
```
</fix-streaming>

## Tools

### Creating Tools Manually

```python
from anchor import AgentTool

def get_weather(city: str) -> str:
    return f"Weather in {city}: 72°F, sunny"

weather_tool = AgentTool(
    name="get_weather",
    description="Get current weather for a city",
    input_schema={
        "type": "object",
        "properties": {
            "city": {"type": "string", "description": "City name"}
        },
        "required": ["city"],
    },
    fn=get_weather,
)

agent = Agent(model="claude-sonnet-4-20250514").with_tools([weather_tool])
```

### Using the @tool Decorator

```python
from anchor import tool

@tool
def search_docs(query: str, top_k: int = 5) -> str:
    """Search the documentation for relevant information."""
    results = my_retriever.retrieve(query, top_k=top_k)
    return "\n".join(item.content for item in results)

agent = Agent(model="claude-sonnet-4-20250514").with_tools([search_docs])
```

### Built-in Tool Factories

```python
from anchor import Agent, MemoryManager, memory_tools, rag_tools

memory = MemoryManager(conversation_tokens=4096)
retriever = my_retriever

agent = (
    Agent(model="claude-sonnet-4-20250514")
    .with_memory(memory)
    .with_tools(memory_tools(memory))   # add_fact, search_facts, delete_fact
    .with_tools(rag_tools(retriever))   # search_documents
)
```

| Factory | Tools Provided |
|---|---|
| `memory_tools(memory)` | `add_fact`, `search_facts`, `delete_fact` |
| `rag_tools(retriever)` | `search_documents` |

<fix-tools-list>

### WRONG: Passing a single tool instead of a list

```python
# WRONG — with_tools expects a list
agent.with_tools(my_tool)
```

### CORRECT: Wrap in a list

```python
agent.with_tools([my_tool])
```
</fix-tools-list>

## Skills

Skills are pre-built tool + prompt bundles that give the agent domain capabilities.

```python
from anchor import Skill, SkillRegistry, load_skill, load_skills_directory

# Load a single skill
skill = load_skill("path/to/skill_dir/")

# Load all skills from a directory
skills = load_skills_directory("path/to/skills/")

# Register and use
agent = (
    Agent(model="claude-sonnet-4-20250514")
    .with_skills(skills)
)
```

### Skill Registry

```python
registry = SkillRegistry()
registry.register(my_skill)
all_skills = registry.list_skills()
skill = registry.get("skill_name")
```

## MCP Integration

### Connecting to MCP Servers

```python
from anchor import Agent, MCPServerConfig

configs = [
    MCPServerConfig(
        name="filesystem",
        command="python",
        args=["-m", "mcp_server_filesystem", "/tmp"],
    ),
    MCPServerConfig(
        name="database",
        command="python",
        args=["-m", "mcp_server_sqlite", "mydb.sqlite"],
        timeout=60.0,
    ),
]

agent = Agent(model="claude-sonnet-4-20250514").with_mcp_servers(configs)
```

### MCPServerConfig

| Field | Type | Default | Description |
|---|---|---|---|
| `name` | `str` | (required) | Server identifier |
| `command` | `str` | (required) | Executable command |
| `args` | `list[str]` | `[]` | Command arguments |
| `env` | `dict[str, str] \| None` | `None` | Environment variables |
| `timeout` | `float \| None` | `30.0` | Connection timeout (None = no timeout) |

### FastMCPClientBridge (Direct Use)

```python
from anchor import FastMCPClientBridge, MCPServerConfig, mcp_tool_to_agent_tool

config = MCPServerConfig(name="my-server", command="python", args=["server.py"])

async with FastMCPClientBridge(config) as bridge:
    # List tools
    tool_schemas = await bridge.get_tools()

    # Convert to AgentTools
    agent_tools = [mcp_tool_to_agent_tool(t, bridge) for t in tool_schemas]

    # Call a tool directly
    result = await bridge.call_tool("search", {"query": "hello"})

    # List resources
    resources = await bridge.get_resources()
    content = await bridge.read_resource("file:///path/to/doc.md")
```

### MCPClientPool (Multiple Servers)

```python
from anchor import MCPClientPool, MCPServerConfig

configs = [
    MCPServerConfig(name="server-a", command="python", args=["a.py"]),
    MCPServerConfig(name="server-b", command="python", args=["b.py"]),
]

async with MCPClientPool(configs) as pool:
    all_tools = await pool.get_all_tools()
    result = await pool.call_tool("server-a", "search", {"q": "test"})
```

### parse_server_string

Quick config from a command string.

```python
from anchor import parse_server_string

config = parse_server_string("python -m mcp_server_filesystem /tmp")
# MCPServerConfig(name="mcp_server_filesystem", command="python", args=["-m", "mcp_server_filesystem", "/tmp"])
```

### Exposing Agent as MCP Server

```python
from anchor import FastMCPServerBridge, Agent

agent = Agent(model="claude-sonnet-4-20250514").with_tools([my_tool])

# Create server from agent
server = FastMCPServerBridge.from_agent(agent)

# Or build manually
server = FastMCPServerBridge(name="my-anchor-server")
server.expose_tools(agent._tools)
server.expose_resource("docs://readme", lambda: "# My Docs")
server.expose_prompt("summarize", lambda text: f"Summarize: {text}")

# Run
await server.run(transport="stdio")  # or "sse" or "http"
```

<fix-mcp-async>

### WRONG: Using MCP bridge without async context

```python
# WRONG — MCP bridge methods are async
bridge = FastMCPClientBridge(config)
bridge.connect()  # This is a coroutine, not a sync call
tools = bridge.get_tools()
```

### CORRECT: Use async with / await

```python
async with FastMCPClientBridge(config) as bridge:
    tools = await bridge.get_tools()
```
</fix-mcp-async>

## Async Agent

```python
import asyncio
from anchor import Agent

agent = Agent(model="claude-sonnet-4-20250514").with_system_prompt("You help with code.")

async def main():
    # Streaming
    async for chunk in agent.achat("Write a Python function"):
        print(chunk, end="", flush=True)

    # Full response
    response = await agent.achat_full("Explain decorators")
    print(response)

asyncio.run(main())
```

## Complete Agent Example

```python
from anchor import (
    Agent,
    MemoryManager,
    SlidingWindowMemory,
    JsonFileMemoryStore,
    DenseRetriever,
    InMemoryVectorStore,
    InMemoryContextStore,
    memory_tools,
    rag_tools,
    tool,
)

# Setup memory
store = JsonFileMemoryStore(file_path="agent_memory.json")
memory = MemoryManager(
    conversation_memory=SlidingWindowMemory(max_tokens=4096),
    persistent_store=store,
)

# Setup retriever
retriever = DenseRetriever(
    vector_store=InMemoryVectorStore(),
    context_store=InMemoryContextStore(),
    embed_fn=my_embed_fn,
)

# Custom tool
@tool
def calculate(expression: str) -> str:
    """Safely evaluate a math expression."""
    import ast
    return str(ast.literal_eval(expression))

# Build agent
agent = (
    Agent(model="claude-sonnet-4-20250514")
    .with_system_prompt("You are a helpful assistant with memory and search.")
    .with_memory(memory)
    .with_tools(memory_tools(memory))
    .with_tools(rag_tools(retriever))
    .with_tools([calculate])
)

# Chat loop
while True:
    user_input = input("You: ")
    if user_input == "quit":
        break
    print("Assistant: ", end="")
    for chunk in agent.chat(user_input):
        print(chunk, end="", flush=True)
    print()
```
