# Antigravity Operator Backend

A local autonomous AI execution engine that turns high-level engineering goals into structured plans, executes commands and file edits inside a guarded MCP and Docker sandbox, recovers from failures, and streams live progress over FastAPI and WebSockets.

## Features

- **Autonomous Plan, Execute, and Recovery Loop** (`main.py`, `agents/planner.py`): Scans the target workspace, recalls relevant past context, generates a structured `ExecutionPlan` capped by `MAX_PLAN_STEPS`, executes steps sequentially up to `AUTONOMOUS_LOOP_LIMIT`, and runs dynamic `replan` recovery with error-category hints when a step fails.
- **Task Classification and Specialized Routing** (`agents/router.py`, `core/schemas.py`): Combines fast heuristic matching with a lightweight router model (`ROUTER_MODEL`) to classify tasks into `terminal`, `file`, `browser`, or `validate` before dispatching to the matching agent.
- **Model Context Protocol Tool Bridge** (`mcp_bridge/client.py`, `mcp_bridge/server.py`): Runs a thread-safe stdio MCP client connected to a `FastMCP` tool server exposing `run_terminal_command`, `read_file`, `write_file`, and `browser_action`.
- **Docker Sandbox and Command Validation** (`core/docker_manager.py`, `tools/terminal_tool.py`, `configs/settings.py`): Executes terminal tasks inside an isolated `antigravity-sandbox` Docker container (`Dockerfile.sandbox`) when `USE_DOCKER_SANDBOX=true`, and validates every command in chained pipelines (`&&`, `||`, `;`, `|`) against an explicit prefix allowlist, blocklist, shell-injection patterns, and execution timeouts.
- **Path-Safe File Operations** (`agents/file_agent.py`, `tools/file_tool.py`): Creates, reads, edits, appends, and deletes workspace files while blocking path traversal outside the project workspace.
- **Headless Browser Automation** (`agents/browser_agent.py`, `tools/browser_tool.py`): Drives Chromium through Playwright to navigate pages, extract text, capture screenshots, click elements, fill forms, and evaluate JavaScript.
- **Persistent Vector Memory and Session Logs** (`agents/memory.py`, `utils/session_store.py`): Stores actions, errors, and completed workflows in ChromaDB using Ollama embeddings (`EMBED_MODEL`), and saves `OperatorState` snapshots as JSON files in `sessions/`.
- **FastAPI Control Plane and WebSocket Streaming** (`api.py`): Exposes REST endpoints (`/api/start`, `/api/stop`, `/api/status`, `/api/config`, `/api/config/toggle-sandbox`, `/api/files`, `/api/files/content`) and a `/ws/logs` WebSocket endpoint for streaming live logs, plans, and execution steps.
- **Observability, Health Checks, and Context Management** (`utils/metrics.py`, `utils/health_check.py`, `utils/token_counter.py`): Verifies Ollama connectivity and model availability before execution, tracks per-model token estimates and call latency to `logs/`, and trims message history to fit configured model context windows.

## Tech Stack

- **Runtime**: Python 3.11 (`Dockerfile`, `Dockerfile.sandbox`)
- **Local LLM Inference**: Ollama (`ollama>=0.4.0`), configured by default for `qwen2.5-coder:latest` (planner/coder), `llama3.2:latest` (router), and `nomic-embed-text` (embeddings), with automatic fallback chains in `configs/settings.py`
- **API and Streaming**: FastAPI (`fastapi>=0.115.0`), Uvicorn (`uvicorn>=0.34.0`), Pydantic (`pydantic>=2.10.0`), HTTPX (`httpx>=0.28.0`)
- **Tool Protocol**: Model Context Protocol (`mcp>=1.0.0`)
- **Browser Automation**: Playwright (`playwright>=1.49.0`, Chromium)
- **Vector Store**: ChromaDB (`chromadb>=0.6.0`)
- **CLI and Configuration**: Rich (`rich>=13.9.0`), python-dotenv (`python-dotenv>=1.0.0`)
- **Containerization**: Docker and Docker Compose (`Dockerfile`, `Dockerfile.sandbox`, `docker-compose.yml`)

## Architecture

```mermaid
flowchart TD
    Client[CLI or Frontend Client] -->|Goal or REST and WebSocket| ControlPlane[FastAPI Control Plane api.py or CLI main.py]
    ControlPlane --> Operator[AntigravityOperator Engine]
    Operator --> Scanner[ProjectScanner workspace]
    Operator --> Memory[MemoryAgent ChromaDB and Ollama Embed]
    Operator --> Planner[PlannerAgent Ollama Coder Model]
    Planner --> Router[RouterAgent Ollama Router Model]
    Router --> Agents[Specialized Agents - Terminal, File, Browser]
    Agents -->|Stdio| MCP[FastMCP Bridge Server]
    MCP --> TerminalTool[TerminalTool Allowlist and Injection Guard]
    MCP --> FileTool[FileTool Path Traversal Guard]
    MCP --> BrowserTool[BrowserTool Playwright Chromium]
    TerminalTool -->|Sandbox enabled| Sandbox[Docker Sandbox Container]
    TerminalTool -->|Sandbox disabled| HostShell[Host Shell]
    Operator --> StateStore[SessionStore JSON and MetricsTracker Logs]
```

## Project Structure

```text
.
├── agents/                 # Planner, router, terminal, file, browser, and memory agents
├── configs/                # Central settings, model fallbacks, and command allow/block lists
├── core/                   # Pydantic schemas, operator state, and Docker sandbox manager
├── mcp_bridge/             # Thread-safe MCP stdio client and FastMCP server
├── old_api/                # Earlier FastAPI server implementation (v0.2.0)
├── prompts/                # System prompts for planner, terminal, file, and browser agents
├── tools/                  # Validated terminal, file, git, browser, and project scanner tools
├── utils/                  # Health checks, metrics tracking, session store, token counter, config updater
├── workflows/              # Placeholder module for future workflow definitions
├── tests/                  # Test package directory
├── api.py                  # Active FastAPI control plane and WebSocket log server
├── main.py                 # Core AntigravityOperator engine and Rich CLI entrypoint
├── Dockerfile              # Backend container image (runs api.py on port 8000)
├── Dockerfile.sandbox      # Isolated Ubuntu/Python sandbox image for terminal execution
├── docker-compose.yml      # Multi-service Compose file (ollama, backend, frontend)
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variable template
├── ollama_init.sh          # Container startup script to serve Ollama and pull models
├── start.sh / stop.sh      # Linux/WSL Docker Compose launcher and shutdown scripts
├── start.bat / stop.bat    # Windows Docker Compose launcher and shutdown scripts
└── install_docker_wsl.sh   # Native Docker Engine installer script for Ubuntu/WSL
```

## Run Locally

### 1. Prerequisites

- Python 3.11+
- [Ollama](https://ollama.com/) running locally (default `http://localhost:11434`)
- Docker Engine (required when `USE_DOCKER_SANDBOX=true`, which is the default in `configs/settings.py`)

### 2. Install Dependencies

```bash
pip install -r requirements.txt
playwright install chromium
```

### 3. Pull Required Ollama Models

Match the defaults in `.env.example` / `configs/settings.py` (or the `:7b` / `:3b` tags used in `ollama_init.sh` and `MODEL_FALLBACK_CHAIN`):

```bash
ollama pull qwen2.5-coder:latest
ollama pull llama3.2:latest
ollama pull nomic-embed-text
```

### 4. Configure Environment Variables

Copy `.env.example` to `.env` and adjust values as needed. No third-party API keys are required because inference runs against local Ollama.

| Variable | Example / Default | Purpose |
| --- | --- | --- |
| `CODER_MODEL` | `qwen2.5-coder:latest` | Model used by planner, terminal, file, and browser agents |
| `ROUTER_MODEL` | `llama3.2:latest` | Lightweight model used for task classification |
| `EMBED_MODEL` | `nomic-embed-text` | Embedding model used by ChromaDB memory |
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama server base URL |
| `MAX_RETRIES` | `3` | Retry attempts per terminal task |
| `COMMAND_TIMEOUT` | `60` | Terminal command timeout in seconds |
| `MAX_PLAN_STEPS` | `15` | Maximum number of steps in a generated plan |
| `AUTONOMOUS_LOOP_LIMIT` | `50` | Maximum execution loop iterations per run |
| `USE_DOCKER_SANDBOX` | `true` | Run commands in `antigravity-sandbox` Docker container (`false` runs on host) |
| `API_HOST` | `127.0.0.1` | Host binding (used by `old_api/server.py`; `api.py` binds `0.0.0.0`) |
| `API_PORT` | `8000` | Port setting (used by `old_api/server.py`; `api.py` listens on `8000`) |
| `LOG_LEVEL` | `INFO` | Logging verbosity (`INFO`, `DEBUG`, etc.) |

### 5. Run the CLI Operator

Interactive mode:

```bash
python main.py
```

Single-goal mode:

```bash
python main.py "Create a FastAPI health check endpoint"
```

### 6. Run the FastAPI Control Plane

Start the server directly:

```bash
python api.py
```

Submit a goal via HTTP:

```bash
curl -X POST http://localhost:8000/api/start \
  -H "Content-Type: application/json" \
  -d '{"goal": "Create a FastAPI health check endpoint"}'
```

Check status or workspace files:

```bash
curl http://localhost:8000/api/status
curl http://localhost:8000/api/files
```

Live logs, plans, and step updates stream over WebSocket at `ws://localhost:8000/ws/logs`.

### 7. Build and Run with Docker

Build and run the backend container directly:

```bash
docker build -t antigravity-backend .
docker run -p 8000:8000 -v /var/run/docker.sock:/var/run/docker.sock antigravity-backend
```

> **Note on `docker-compose.yml`, `start.sh`, and `start.bat`:** Those orchestration files reference `./backend` and `./frontend` build contexts from a parent full-stack workspace, which are not present inside this standalone backend repository.
