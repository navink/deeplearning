# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Course Materials RAG (Retrieval-Augmented Generation) chatbot - a full-stack application that lets users ask questions about course materials and receive AI-powered answers with source citations.

## Commands

### Install dependencies
```bash
uv sync
```

### Run the application
```bash
./run.sh
# Or manually:
cd backend && uv run uvicorn app:app --reload --port 8000
```

### Access points
- Web UI: http://localhost:8000
- API docs: http://localhost:8000/docs

## Architecture

### Request Flow
```
Frontend (script.js)
    → POST /api/query
    → FastAPI (app.py)
    → RAGSystem.query()
    → AIGenerator calls Claude API with tools
    → Claude invokes search_course_content tool
    → CourseSearchTool queries VectorStore
    → ChromaDB semantic search
    → Results formatted and returned to Claude
    → Final answer + sources returned to frontend
```

### Backend Components (backend/)

| File | Purpose |
|------|---------|
| `app.py` | FastAPI endpoints (`/api/query`, `/api/courses`), serves static frontend |
| `rag_system.py` | Orchestrator - connects all components, manages query flow |
| `ai_generator.py` | Claude API wrapper with tool execution loop |
| `search_tools.py` | Tool definitions for Claude (CourseSearchTool), ToolManager |
| `vector_store.py` | ChromaDB interface with two collections: `course_catalog` (metadata) and `course_content` (chunks) |
| `document_processor.py` | Parses course documents (PDF, DOCX, TXT) into structured chunks |
| `session_manager.py` | In-memory conversation history per session |
| `config.py` | Configuration from environment variables |
| `models.py` | Pydantic models: Course, Lesson, CourseChunk |

### Key Design Patterns

1. **Tool-based RAG**: Claude decides when to search using the `search_course_content` tool rather than always retrieving context
2. **Semantic course resolution**: Partial course names (e.g., "MCP") are resolved to full titles via vector similarity search on `course_catalog`
3. **Source tracking**: `CourseSearchTool.last_sources` captures sources during tool execution for UI display
4. **Session-based context**: Conversation history is injected into the system prompt for multi-turn coherence

### Data Flow on Startup
1. `app.py` startup event calls `rag_system.add_course_folder("../docs")`
2. Documents are parsed by `DocumentProcessor` into `Course` and `CourseChunk` objects
3. Course metadata stored in `course_catalog` collection
4. Content chunks (800 chars, 100 overlap) stored in `course_content` collection with embeddings

### Environment Setup
Requires `.env` file with:
```
ANTHROPIC_API_KEY=your-key-here
```
