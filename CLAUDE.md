# CLAUDE.md

## Project Overview

**nanobot** (`nanobot-ai`) is a lightweight personal AI assistant framework (~4K core lines) that connects LLM providers to chat platforms via a plugin-based architecture. It supports 12+ chat channels, 15+ LLM providers, and extensible tools/skills.

- **Language:** Python 3.11+ (100% async)
- **License:** MIT
- **Package version:** 0.1.4.post3

## Repository Structure

```
nanobot/                    # Main Python package
├── agent/                  # Core agent logic
│   ├── loop.py             # Agent processing loop (LLM ↔ tools)
│   ├── context.py          # Prompt builder, context assembly
│   ├── memory.py           # Persistent memory (MEMORY.md + HISTORY.md)
│   ├── skills.py           # Skills loader and metadata
│   ├── subagent.py         # Background task execution
│   └── tools/              # Built-in tools
│       ├── base.py         # Tool ABC (name, description, parameters, execute)
│       ├── registry.py     # Dynamic tool registration
│       ├── shell.py        # Shell command execution
│       ├── filesystem.py   # File I/O (read/write/edit/list)
│       ├── web.py          # Web fetch/search
│       ├── cron.py         # Scheduled tasks
│       ├── message.py      # Message publishing
│       ├── spawn.py        # Subagent spawning
│       └── mcp.py          # Model Context Protocol integration
├── channels/               # Chat platform integrations (BaseChannel)
│   ├── telegram.py, discord.py, whatsapp.py, slack.py,
│   │   email.py, feishu.py, dingtalk.py, mochat.py, qq.py, matrix.py
│   └── manager.py          # Channel orchestration
├── providers/              # LLM provider implementations (LLMProvider)
│   ├── registry.py         # Provider registry (ProviderSpec)
│   ├── litellm_provider.py # LiteLLM wrapper (most providers)
│   ├── custom_provider.py  # Direct OpenAI-compatible endpoints
│   ├── azure_openai_provider.py
│   └── openai_codex_provider.py
├── bus/                    # Message routing (MessageBus, async queues)
├── config/                 # Pydantic config models + loader
├── session/                # Conversation persistence (JSONL)
├── cron/                   # Scheduled task execution
├── heartbeat/              # Periodic wake-up service
├── skills/                 # Built-in skills (github, weather, summarize, etc.)
├── cli/                    # Typer CLI (commands.py)
├── utils/                  # Helpers (paths, files, templates)
└── templates/              # Memory consolidation templates
bridge/                     # WhatsApp bridge (TypeScript/Node.js)
tests/                      # pytest test suite
```

## Build & Development

### Prerequisites

- Python 3.11+
- Node.js 20+ (only for WhatsApp bridge)
- `uv` (fast package installer, used in Docker)

### Setup

```bash
pip install -e ".[dev]"          # Install with dev dependencies
pip install -e ".[matrix]"       # Optional: Matrix/Element support
```

### Key Commands

```bash
# Run the agent interactively
nanobot agent

# Send a single message
nanobot agent -m "message"

# Start multi-channel gateway
nanobot gateway

# Show config and status
nanobot status

# Initialize workspace
nanobot onboard
```

### Testing

```bash
pytest tests/                    # Run all tests
pytest tests/<test_file>.py      # Run specific test
```

- Framework: pytest + pytest-asyncio
- Config: `asyncio_mode = "auto"`, `testpaths = ["tests"]`
- 22 test files covering channels, agent loop, providers, tools, CLI

### Linting

```bash
ruff check .                     # Lint
ruff check --fix .               # Lint with auto-fix
```

**Ruff rules** (in `pyproject.toml`):
- Line length: 100
- Target: Python 3.11
- Rules: `E, F, I, N, W` (pyflakes, flake8, isort, pep8-naming, warnings)
- `E501` (long lines) is ignored

### Docker

```bash
docker compose up nanobot-gateway    # Run gateway
docker compose up nanobot-cli        # Run CLI mode
```

## Architecture Patterns

### Plugin-Based Design

All major subsystems are pluggable via abstract base classes:

- **Tools** extend `Tool` ABC (`agent/tools/base.py`): implement `name`, `description`, `parameters`, `execute()`
- **Channels** extend `BaseChannel` ABC (`channels/base.py`): implement `start()`, `stop()`, `send()`
- **Providers** extend `LLMProvider` ABC (`providers/base.py`): implement `chat()`, `get_default_model()`

### Message Bus

Async queue-based routing decouples channels from the agent core:
- `InboundMessage` / `OutboundMessage` dataclasses in `bus/events.py`
- `MessageBus` with async queues in `bus/queue.py`

### Provider Registry

`providers/registry.py` contains a `PROVIDERS` tuple of `ProviderSpec` dataclasses — the single source of truth for supported providers, their env vars, model prefixing rules, and keywords.

### Session Management

- JSONL format for append-only message storage (LLM cache efficiency)
- Workspace-scoped persistence via `SessionManager`
- Session keys: `channel:chat_id`

### Memory System (Two-Layer)

- **MEMORY.md** — Long-term facts, auto-consolidated by the LLM
- **HISTORY.md** — Grep-searchable timestamped log

### Skills System

- Markdown `SKILL.md` files with YAML frontmatter
- Always-active vs on-demand skills
- Workspace skills override built-in skills
- Located in `nanobot/skills/` (built-in) and workspace `skills/` (user-defined)

### Configuration

- Pydantic models in `config/schema.py` (strict validation)
- camelCase ↔ snake_case auto-conversion
- Loaded via `config/loader.py`

## Code Conventions

- **Async-first:** All I/O operations use `async`/`await` (httpx, websockets, asyncio)
- **Type hints:** Use modern Python 3.11+ syntax (`list[str]`, `dict[str, Any]`, `str | None`)
- **Logging:** Use `loguru.logger` (not stdlib `logging`)
- **Imports:** Sorted by isort (enforced by ruff `I` rule)
- **Naming:** Follow PEP 8 (enforced by ruff `N` rule)
- **Config fields:** camelCase in YAML/JSON, snake_case in Python
- **Error handling:** Minimal — trust internal code, validate at boundaries
- **No classes for simple data:** Use `dataclass` or Pydantic models

## Key Interfaces

### Adding a New Tool

Create a class in `nanobot/agent/tools/` extending `Tool`:

```python
class MyTool(Tool):
    @property
    def name(self) -> str: return "my_tool"
    @property
    def description(self) -> str: return "Does something useful"
    @property
    def parameters(self) -> dict: return {"type": "object", "properties": {...}}
    async def execute(self, **kwargs) -> str: ...
```

Register it in `agent/tools/registry.py`.

### Adding a New Channel

Create a class in `nanobot/channels/` extending `BaseChannel`:
- Implement `start()`, `stop()`, `send()`
- Use `self._handle_message()` to forward inbound messages
- `is_allowed()` checks sender permissions via `allow_from` config

### Adding a New Provider

Create a class in `nanobot/providers/` extending `LLMProvider`:
- Implement `chat()` and `get_default_model()`
- Add a `ProviderSpec` entry in `providers/registry.py`

## Security Notes

- Shell execution is sandboxed with blocked patterns (see `SECURITY.md`)
- Channel access controlled via `allowFrom` lists (empty = deny all, `"*"` = allow all)
- API keys managed through environment variables or config
- Never commit secrets or `.env` files
