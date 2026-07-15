# Project instructions

This file provides shared guidance to coding agents working in this repository.

## Development commands

### Run the application

```bash
# Quick start (recommended)
chmod +x run.sh
./run.sh

# Manual start
cd backend && uv run uvicorn app:app --reload --port 8000
```

### Set up the environment

```bash
uv sync
```

Create a root `.env` containing:

```dotenv
ANTHROPIC_API_KEY=your_anthropic_api_key_here
```

The application exposes:

- Web interface: `http://localhost:8000`
- API documentation: `http://localhost:8000/docs`
- Query API: `POST /api/query`
- Course statistics: `GET /api/courses`

## Architecture

This is a Retrieval-Augmented Generation (RAG) application with a FastAPI backend and a vanilla JavaScript frontend. It processes course materials and answers questions using semantic retrieval and Anthropic's Claude API.

### Backend (`backend/`)

- `app.py` — FastAPI application, API endpoints, CORS middleware, and frontend serving.
- `rag_system.py` — orchestrates document processing, retrieval, generation, and sessions.
- `vector_store.py` — ChromaDB integration with separate course-catalog and course-content collections.
- `ai_generator.py` — Claude API integration and tool-execution loop.
- `document_processor.py` — course metadata extraction and text chunking.
- `search_tools.py` — tool definitions and vector-store search for the model.
- `session_manager.py` — conversation-history management.
- `models.py` — data models for courses, lessons, and chunks.
- `config.py` — environment and application configuration.

### Frontend (`frontend/`)

- Vanilla HTML, CSS, and JavaScript chat interface.
- Displays course statistics and maintains session-based conversations.

### Data flow

1. Course documents are processed into chunks with metadata.
2. Course metadata and content are stored in separate ChromaDB collections using `all-MiniLM-L6-v2` embeddings.
3. A user query is sent to Claude with the course-search tool and optional conversation history.
4. Tool calls search the vector store and return relevant course content.
5. Claude generates the final response, and the API returns it with the retrieved sources.

### Design constraints and defaults

- The search integration is tool-based: `CourseSearchTool` is registered through `ToolManager`.
- Keep course metadata and content in their existing separate vector collections.
- Preserve asynchronous FastAPI request handling.
- Chunk size: 800 characters with 100-character overlap.
- Maximum search results: 5.
- Conversation history: 2 exchanges.
- ChromaDB path: `./chroma_db`.
- Claude model: `claude-sonnet-4-20250514`.

## Development conventions

- Target Python 3.13 with four-space indentation, descriptive `snake_case` names, PascalCase Pydantic models, and type hints on public functions and dataclasses.
- Match the existing vanilla JavaScript style and use kebab-case CSS classes in the frontend.
- Put pytest tests under `backend/tests/`, mirroring the module hierarchy. Name them `test_<behavior>` and add regression coverage when changing retrieval ranking or prompt handling.
- Run tests with `uv run --with pytest pytest backend/tests`.
- Use focused commits in the repository's existing Conventional Commit style (`Type: summary`).
- Pull requests should state the problem and solution, list validation, include UI screenshots when relevant, link issues, and call out new environment variables or migration steps.
- Keep secrets such as `ANTHROPIC_API_KEY` in the root `.env`; never commit them. Extend settings through `backend/config.py`, document required variables, and rotate any exposed key immediately.
