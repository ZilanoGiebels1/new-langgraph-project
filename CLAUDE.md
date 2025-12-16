# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

This is a **LangGraph agent template** project - a Python-based starter template for building conversational agents using [LangGraph](https://github.com/langchain-ai/langgraph). It provides a minimal, single-node graph implementation designed for use with LangGraph Server and LangGraph Studio.

## Project Structure

```
├── src/agent/           # Main application source code
│   ├── __init__.py      # Exports the graph
│   └── graph.py         # Core graph definition with State, Context, and nodes
├── tests/
│   ├── conftest.py      # Pytest fixtures (asyncio backend)
│   ├── unit_tests/      # Fast, isolated tests
│   └── integration_tests/  # Tests requiring external services
├── langgraph.json       # LangGraph configuration (defines graph entry point)
├── pyproject.toml       # Project dependencies and tool config
├── Makefile             # Development commands
└── .env.example         # Environment variable template
```

## Key Components

### Graph Definition (`src/agent/graph.py`)

- **State**: Dataclass defining input/output structure for the graph
- **Context**: TypedDict for runtime configuration parameters
- **Nodes**: Async functions that process state (e.g., `call_model`)
- **Graph**: Built using `StateGraph` with `context_schema` for configuration

### Configuration (`langgraph.json`)

Defines the graph entry point: `./src/agent/graph.py:graph`

## Development Commands

### Using Make

```bash
make test              # Run unit tests
make integration_tests # Run integration tests
make lint              # Run all linters (ruff, mypy)
make format            # Auto-format code
make spell_check       # Check spelling
make spell_fix         # Fix spelling issues
```

### Using Python directly

```bash
# Unit tests
python -m pytest tests/unit_tests/

# Integration tests
python -m pytest tests/integration_tests/

# Linting
python -m ruff check .
python -m mypy --strict src/
```

### Running the LangGraph Server

```bash
pip install -e . "langgraph-cli[inmem]"
langgraph dev
```

## Code Quality Standards

### Linting (Ruff)

- Enabled rule sets: E (pycodestyle), F (pyflakes), I (isort), D (pydocstyle), T201, UP
- Tests are exempt from docstring requirements (D) and upgrade rules (UP)
- Docstrings follow **Google convention**

### Type Checking (MyPy)

- **Strict mode** is enforced for `src/`
- All functions should have type annotations

### Formatting

```bash
ruff format .           # Format all files
ruff check --select I --fix .  # Fix import sorting
```

## Testing Conventions

### Unit Tests (`tests/unit_tests/`)

- Fast, no external dependencies
- Test file naming: `test_*.py`
- Run on every PR via CI

### Integration Tests (`tests/integration_tests/`)

- May require API keys (ANTHROPIC_API_KEY, LANGSMITH_API_KEY)
- Use `@pytest.mark.langsmith` marker for LangSmith-dependent tests
- Use `@pytest.mark.anyio` for async tests
- Run daily via scheduled CI

### Async Testing

The project uses `anyio` with asyncio backend. Configure async tests with:

```python
import pytest
pytestmark = pytest.mark.anyio

async def test_something():
    ...
```

## Environment Setup

1. Copy `.env.example` to `.env`
2. Add required API keys:
   - `LANGSMITH_API_KEY` - For tracing (optional)
   - Additional keys as needed for LLM providers

## CI/CD Pipeline

### Unit Tests (on push/PR)

- Runs on Python 3.11, 3.12
- Steps: lint (ruff), type check (mypy), spell check, pytest

### Integration Tests (daily)

- Runs on Python 3.11, 3.12
- Requires secrets: ANTHROPIC_API_KEY, LANGSMITH_API_KEY

## Common Tasks for AI Assistants

### Adding a New Node

1. Define the async function in `src/agent/graph.py`:
   ```python
   async def new_node(state: State, runtime: Runtime[Context]) -> Dict[str, Any]:
       """Process and return state updates."""
       return {"field": "value"}
   ```

2. Add to graph builder:
   ```python
   graph = (
       StateGraph(State, context_schema=Context)
       .add_node(call_model)
       .add_node(new_node)
       .add_edge("call_model", "new_node")
       .compile(name="New Graph")
   )
   ```

### Extending State

Update the `State` dataclass with new fields:
```python
@dataclass
class State:
    changeme: str = "example"
    new_field: Optional[str] = None
```

### Adding Configuration Options

Update the `Context` TypedDict:
```python
class Context(TypedDict):
    my_configurable_param: str
    new_config_option: bool
```

### Writing Tests

- Unit tests should not require external services
- Integration tests can use `graph.ainvoke()` with real inputs
- Always use type annotations in test files

## Dependencies

### Runtime

- `langgraph>=1.0.0` - Core graph framework
- `python-dotenv>=1.0.1` - Environment variable loading

### Development

- `mypy>=1.13.0` - Type checking
- `ruff>=0.8.2` - Linting and formatting
- `pytest>=8.3.5` - Testing
- `anyio>=4.7.0` - Async testing support
- `langgraph-cli[inmem]>=0.4.7` - Local development server

## Important Notes

- Python version: **>=3.10** required
- All async code uses Python's `asyncio`
- Graph is exposed via `agent.graph` for external consumption
- LangGraph Studio provides visual debugging at localhost when running `langgraph dev`
