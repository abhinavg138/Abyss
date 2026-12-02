# Abyss

> **Multi-Provider AI Assistant & Bounded Tool-Calling Agent**

Abyss is a personal AI assistant prototype supporting multi-provider LLM routing and automatic fallback, persistent SQLite long-term memory, a bounded tool-calling coding/utility agent (`/agent`), AST-guarded runtime skill generation (`Forge`), and three local interfaces: an interactive CLI, a FastAPI web server, and a PySide6 desktop UI.

> [!NOTE]
> **Current Scope:** Abyss is a local-first Python prototype. It requires user-supplied API keys for remote LLM providers and is not deployed as a hosted service.

---

## Architecture

| Directory / File | Responsibility |
| :--- | :--- |
| `assistant/` | Core orchestration (`manager.py`), slash-command parser (`commands.py`), prompt templates (`prompts.py`), tool classification (`tool_router.py`), and bounded 8-step tool-calling agent (`agent.py`). |
| `providers/` | Provider adapters (`mistral.py`, `nvidia.py`, `groq.py`, `gemini.py`, `openai.py`, `openrouter.py`) behind a unified `Router` (`router.py`) with automatic fallback (`mistral -> nvidia -> groq -> gemini`) and vision-capable routing. |
| `backend/` | FastAPI application (`server.py`) and REST/streaming API routes (`/chat`, `/stream`, `/upload`, `/chats/*`, `/memories/*`) in `api.py`. |
| `frontend/` | Browser chat UI (`index.html`, `app.js`, `memory.js`, `code-actions.js`, CSS themes) served by FastAPI under `/static`. |
| `ui/` | Standalone PySide6 desktop GUI (`main.py`, `main_window.py`, `components/`, `pages/`, `styles/`). |
| `desktop/` | Desktop window package (`desktop/window.py` is currently an empty placeholder). |
| `memory/` | SQLite-backed long-term memory database (`database.py`), retrieval/context builder (`manager.py`), and automatic fact extraction (`extractor.py`). |
| `forge/` | `ForgeManager` (`manager.py`): generates constrained Python skills, validates AST against blocked imports/calls, runs generated `unittest` suites, and supports versioned upgrades and self-repair. |
| `tools/` | Workspace tools exposed to commands and `/agent`: `filesystem.py`, `terminal.py`, `calculator.py`, `browser.py`, and `registry.py`. |
| `chat/` | JSON chat persistence (`manager.py`) and cross-conversation search (`search.py`). |
| `config.py`, `app.py` | Environment-driven provider/model configuration (`Config`) and terminal CLI entrypoint (`app.py`). |

---

## Setup Instructions

### Prerequisites
- Python `3.10+`
- At least one supported LLM provider API key (e.g., Mistral, NVIDIA NIM, Groq, Gemini, OpenAI, or OpenRouter)

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/abhinavg138/Abyss.git
cd Abyss
python -m venv .venv
```

Activate the virtual environment and install dependencies from `requirements.txt` *(fixed in this draft to replace the empty/misspelled `recquirements.txt`)*:

```powershell
# Windows (PowerShell)
.venv\Scripts\activate
pip install -r requirements.txt
```

```bash
# Linux / macOS
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env` (never commit `.env` or real keys) and populate the keys for the providers you intend to use:

| Variable | Provider | Default Model in `config.py` | Required |
| :--- | :--- | :--- | :--- |
| `MISTRAL_API_KEY` | Mistral (default primary provider) | `mimo-v2.5-pro-free` | Optional (needed if using Mistral) |
| `NVIDIA_API_KEY` | NVIDIA NIM (agent + fallback) | `moonshotai/kimi-k2.6` | Optional |
| `GROQ_API_KEY` | Groq (agent + fallback) | `llama-3.3-70b-versatile` | Optional |
| `GEMINI_API_KEY` | Google Gemini (fallback) | `gemini-2.5-flash` | Optional |
| `OPENAI_API_KEY` | OpenAI | `gpt-5` | Optional |
| `OPENROUTER_API_KEY` | OpenRouter (agent-capable) | `openai/gpt-4o-mini` | Optional |

### 3. Run Abyss
- **CLI mode:**
  ```bash
  python app.py
  ```
- **FastAPI Web UI** *(ensure `data/uploads` exists first so static mounting succeeds)*:
  ```bash
  python -c "from pathlib import Path; Path('data/uploads').mkdir(parents=True, exist_ok=True)"
  python -m uvicorn backend.server:app --host 127.0.0.1 --port 8000 --reload
  ```
  Then open `http://127.0.0.1:8000`.
- **PySide6 Desktop UI:**
  Check `ui/main.py` / `ui/main_window.py` for Qt widget layout previews.

---

## Testing & Verification

Abyss currently contains manual smoke scripts rather than an offline `pytest` unit test suite:

```bash
# Syntax / bytecode check across all Python modules (offline)
python -m compileall -q assistant backend chat forge memory providers tools ui app.py config.py

# Environment and config check (offline)
python test_config.py
```

Other root test scripts (`test.py`, `test_router.py`, `test_gemini.py`, `test_groq.py`) are manual smoke scripts that write to SQLite (`test.py`) or execute live LLM API calls (`test_router.py`, `test_gemini.py`, `test_groq.py`) and require valid API keys.

---

## Known Limitations

- **Dependency manifest fix pending upstream:** The current `main` branch contains an empty, misspelled `recquirements.txt`; this draft replaces it with a populated `requirements.txt`.
- **No automated offline unit test suite yet:** Verification currently relies on `compileall`, `test_config.py`, and manual provider smoke tests.
- **Empty `desktop/window.py`:** `desktop/window.py` is currently an empty file; desktop UI code resides in `ui/`.
- **Upload directory creation:** `backend/server.py` mounts `data/uploads` at import time, so the directory must exist before starting Uvicorn.
- **Committed sample chat logs:** `data/chats/` currently contains sample conversation JSON files from local development.
- **PySide6 UI decoupling:** `ui/main.py` provides layout scaffolding and is not wired as a full live client of `AssistantManager` compared to `backend/server.py` + `frontend/`.
