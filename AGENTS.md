# ChatGPT2API — AGENTS.md

This file describes the project conventions, architecture, and operational rules for AI coding agents working on this codebase. Keep it updated as the project evolves.

## Project Overview

**chatgpt2api** reverse-engineers ChatGPT's official image generation (DALL·E), image editing, and multi-image compositing capabilities, exposing them as an OpenAI-compatible API. It includes a web management panel, account pool management (with refresh and health checks), multiple account import methods, image storage (local / WebDAV), and Docker self-hosting with optional WARP + FlareSolverr for Cloudflare evasion.

Version: `1.5.0` (see `VERSION` file)

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.13+ (requires-python >= 3.13) |
| Backend framework | FastAPI |
| ASGI server | uvicorn |
| Package manager | uv (pip-compatible) |
| HTTP client | curl-cffi (Cloudflare bypass), httpx (general), custom `utils/http_client.py` |
| Image processing | Pillow |
| Tokenization | tiktoken |
| Config | YAML + dotenv |
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS 4 |
| UI components | Radix UI primitives, lucide-react icons, class-variance-authority |
| State | zustand |
| Routing | react-router-dom v7 |
| Deploy | Docker, docker-compose, WARP, FlareSolverr |

## Project Structure

```
chatgpt2api/
├── main.py                  # Entry point: creates FastAPI app, runs uvicorn
├── api/                     # FastAPI route definitions (thin layer)
│   ├── __init__.py          # Re-exports create_app
│   ├── app.py               # FastAPI app factory (create_app)
│   ├── ai.py                # /v1/* OpenAI-compatible endpoints (chat, images, responses)
│   ├── accounts.py          # Account management endpoints
│   ├── image_tasks.py       # Image task query endpoints
│   ├── register.py          # Registration endpoints
│   ├── system.py            # System config, logs, info endpoints
│   ├── support.py           # Helpers: identity extraction, web asset resolution
│   ├── image_inputs.py      # Parsing image edit/generation request inputs
│   └── errors.py            # Global exception handlers
├── services/                # Business logic layer
│   ├── protocol/            # OpenAI protocol converters
│   │   ├── openai_v1_chat_complete.py
│   │   ├── openai_v1_image_generations.py
│   │   ├── openai_v1_image_edit.py
│   │   ├── openai_v1_models.py
│   │   ├── openai_v1_response.py
│   │   ├── anthropic_v1_messages.py
│   │   ├── openai_search.py
│   │   └── web_search_tool.py
│   ├── register/            # Account registration logic
│   │   ├── openai_register.py
│   │   └── mail_provider.py
│   ├── config.py            # Configuration loading (YAML + .env)
│   ├── account_service.py   # Account pool CRUD, refresh, health check
│   ├── auth_service.py      # Authentication for API endpoints
│   ├── image_service.py     # Image file serving, thumbnails, cleanup
│   ├── image_task_service.py# Image generation task lifecycle
│   ├── image_storage_service.py # Local + WebDAV image storage
│   ├── log_service.py       # Structured logging for accounts
│   ├── proxy_service.py     # Proxy resolution and routing
│   ├── content_filter.py    # Prompt content filtering
│   ├── cpa_service.py       # CPA (conversation) persistence
│   ├── editable_file_task_service.py # File-based editing tasks
│   ├── oauth_login_service.py # OAuth login handling
│   ├── openai_backend_api.py # Low-level ChatGPT API calls
│   ├── sub2api_service.py   # Subscription-to-API mapping
│   ├── codex_api.py         # Codex channel integration
│   ├── chat_completion_cache.py # Chat completions response caching
│   └── conversation.py      # Conversation state management
├── utils/                   # Utility modules
│   ├── helper.py            # Helpers: token anonymization, model constants, image validation
│   ├── http_client.py       # HTTP client helpers
│   ├── image_tokens.py      # Image token counting
│   ├── log.py               # Logger with sensitive data sanitization
│   ├── pkce.py              # PKCE (OAuth) flow helper
│   ├── pow.py               # Proof-of-work helper
│   ├── sentinel.py          # Sentinel value
│   ├── turnstile.py         # Cloudflare Turnstile helper
│   └── __init__.py
├── test/                    # Test files
├── scripts/                 # Helper scripts
│   ├── init_proxy_config.py # Init proxy_runtime defaults
│   └── privoxy-warp.conf    # Privoxy config template
├── web/                     # React frontend
│   ├── src/
│   │   ├── app/             # Route pages (page.tsx per route)
│   │   ├── components/      # Shared components (ui/ subfolder with shadcn-style primitives)
│   │   ├── lib/             # Frontend API client, auth, request helpers
│   │   ├── store/           # zustand stores
│   │   ├── hooks/           # Custom React hooks
│   │   └── constants/       # Frontend constants
│   └── ...config files
├── data/                    # Runtime data (images, etc.)
├── .env                     # Environment variables (not committed)
├── .env.example             # Environment variable template
├── config.yaml              # Runtime configuration (not committed)
├── config.example.yaml      # Configuration template
├── pyproject.toml           # Python project definition
├── VERSION                  # Version file (single line, e.g. "1.5.0")
├── Dockerfile
├── docker-compose.yml
├── docker-compose.warp.yml  # WARP + FlareSolverr variant
└── CHANGELOG.md
```

### Architecture Notes

- **Route layer** (`api/`) is thin — it parses requests, calls `services/` and `protocol/`, and returns responses.
- **Service layer** (`services/`) contains all business logic, including protocol converters under `protocol/`.
- **Utils** (`utils/`) are pure helpers with minimal dependencies on other project modules.
- The frontend (`web/`) is a separate Vite project that gets built into the FastAPI static serving path.
- The `services/config.py` singleton (`config`) is the central configuration object, loaded from YAML + `.env`.

## Coding Conventions

### Python

- **Imports**: Always use `from __future__ import annotations` as the first import in every file.
- **Type annotations**: Use PEP 484 annotations. Prefer `|` for unions (e.g. `str | None`) over `Optional[str]`.
- **Naming**:
  - Modules: `snake_case.py`
  - Classes: `PascalCase`
  - Functions/methods: `snake_case`
  - Private members: prefixed with `_`
  - Constants: `UPPER_SNAKE_CASE`
- **Singletons**: Service classes (e.g. `AccountService`, `LogService`) are instantiated as module-level singletons and imported by name (e.g. `from services.account_service import account_service`). See `account_service.py` for the canonical pattern — the class name is `AccountService` and the singleton is `account_service = AccountService()` at module bottom.
- **Error handling**: Use `fastapi.HTTPException` for API errors. Install custom handlers via `install_exception_handlers()` in `api/errors.py`.
- **Logging**: Use the project's `utils.log.logger` singleton (NOT `logging.getLogger()` directly). The logger automatically sanitizes tokens and base64 data.
- **HTTP clients**: Use `utils.http_client.get()` / `post()` (wraps httpx) for general requests. Use `curl_cffi` for requests that need Cloudflare impersonation.
- **Concurrency**: Use `threading.Thread`, `threading.Lock`, `threading.Condition`, `threading.Event`, `concurrent.futures.ThreadPoolExecutor`. Use `asyncio.to_thread()` or `fastapi.concurrency.run_in_threadpool()` to bridge sync code in async endpoints.
- **Pydantic models**: Use `BaseModel` from pydantic, with `model_config = ConfigDict(extra="allow")` for flexible schemas.

### Frontend (TypeScript / React)

- **TypeScript**: strict mode. No `any` where avoidable.
- **Imports**: Use `@/` path alias (e.g. `@/lib/api`, `@/components/ui/button`).
- **Components**: Functional components with hooks. UI primitives in `components/ui/`.
- **State**: zustand stores in `store/`. Each store is a separate module exporting a `useXxxStore` hook.
- **API calls**: Use the client defined in `lib/api.ts` and `lib/request.ts`.
- **Icons**: lucide-react for all icons.
- **CSS**: Tailwind CSS 4. Use `cn()` utility from `tailwind-merge` + `clsx` for conditional classes.
- **Formatting**: Prettier with `prettier-plugin-tailwindcss` and `prettier-plugin-organize-imports`.
- **Package manager**: bun (see `web/package.json`).

## Configuration

### Priority (highest to lowest)

1. Environment variables (`.env`) — `CHATGPT2API_*` prefixed keys
2. `config.yaml` — runtime YAML config
3. `config.example.yaml` — defaults template (auto-copied if `config.yaml` doesn't exist)

### Key config modules

| File | Purpose |
|------|---------|
| `services/config.py` | Loads and exposes all config as a `Config` singleton |
| `api/support.py` | Resolves base URL for image links |
| `services/proxy_service.py` | Proxy resolution (account-level, runtime, global) |

### Environment variables (`.env`)

See `.env.example` for all available vars. Key ones:
- `CHATGPT2API_AUTH_KEY` (required) — API authentication key
- `CHATGPT2API_BASE_URL` — public base URL for image URLs
- `CHATGPT2API_PROXY_RUNTIME_*` — WARP/FlareSolverr proxy runtime config

## Development Workflow

### Backend
```bash
uv sync                    # Install dependencies (uses mirrors.aliyun.com)
uv run main.py             # Start the FastAPI dev server
```

### Frontend
```bash
cd web
bun install                # Install JS dependencies
bun run dev                # Start Vite dev server on :5173
```

### Docker
```bash
docker compose up -d               # Standard deployment
docker compose -f docker-compose.warp.yml up -d --build  # WARP + FlareSolverr
```

## Testing

Tests live in `test/`. They use direct imports of project modules (no test runner config file found yet). To run:

```bash
uv run pytest
```

Test naming convention: `test_<module_or_feature>.py`. Tests cover image generation, editing, chat completion, account operations, proxy config, and storage services.

## Key Patterns & Gotchas

1. **`from __future__ import annotations`** — must be the first import in every Python file.
2. **Services are singletons** — defined at the bottom of their module and imported directly (e.g. `from services.log_service import log_service`). Never instantiate them manually.
3. **`config` is a module-level singleton** — import it via `from services.config import config`. It is loaded once at import time from `config.yaml` + `.env`.
4. **Threading** — background threads (account watcher, image cleanup) use `threading.Event` for graceful shutdown via the FastAPI lifespan.
5. **Image models** — the canonical image model ID is `gpt-image-2`. Prefixed variants like `plus-gpt-image-2`, `team-gpt-image-2`, `pro-gpt-image-2` exist for plan-based routing. Constants are in `utils/helper.py`.
6. **Logger sanitization** — the custom logger in `utils/log.py` automatically masks tokens (`access_token`, `dx` fields) and base64 data. Do NOT log raw tokens manually.
7. **CORS** — the app allows all origins (`allow_origins=["*"]`) via middleware in `api/app.py`.
8. **Web assets** — the frontend build output is served by FastAPI via `resolve_web_asset()` in `api/support.py`, which falls back to `index.html` for SPA routing.
9. **Account pool thread safety** — `AccountService` uses `Lock` and `Condition` for concurrent access. The `_accounts` dict is keyed by `access_token`.
10. **Proxy resolution** — three layers: account-level proxy (per-account), runtime proxy (WARP/FlareSolverr), and legacy global proxy (`config.proxy`). Account proxy takes precedence.
11. **uv package index** — configured to use `https://mirrors.aliyun.com/pypi/simple` as the default in `pyproject.toml`.
12. **No `package.json` at root** — this is a Python project. The `web/` subdirectory has its own `package.json` for the frontend.
