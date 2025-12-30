# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Retrieval-Augmented Generation (RAG) chatbot system that answers questions about course materials. The system uses ChromaDB for vector storage, Anthropic's Claude API for AI responses, and implements tool-based semantic search for intelligent query handling.

## Development Commands

### Running the Application

**Quick start:**
```bash
./run.sh
```

**Manual start:**
```bash
cd backend
uv run uvicorn app:app --reload --port 8000
```

The application will be available at:
- Web Interface: `http://localhost:8000`
- API Docs: `http://localhost:8000/docs`

### Dependency Management

```bash
# Install dependencies
uv sync

# Python version is managed by .python-version (3.13+)
```

### Environment Setup

Create `.env` file in root directory:
```bash
ANTHROPIC_API_KEY=your_anthropic_api_key_here
```

## High-Level Architecture

### Core Components (backend/)

The system follows a modular RAG architecture with these key components:

1. **RAGSystem** (`rag_system.py`) - Main orchestrator that coordinates all components
   - Manages document processing, vector storage, AI generation, and session state
   - Implements tool-based query processing workflow

2. **VectorStore** (`vector_store.py`) - Dual-collection ChromaDB implementation
   - `course_catalog` collection: Stores course metadata for semantic course name matching
   - `course_content` collection: Stores chunked lesson content for retrieval
   - Supports fuzzy course name matching and lesson filtering

3. **AIGenerator** (`ai_generator.py`) - Claude API integration with tool calling
   - Implements agentic tool use pattern (extended conversation turns)
   - System prompt enforces single search per query and direct responses

4. **DocumentProcessor** (`document_processor.py`) - Parses structured course documents
   - Expects specific format: Course Title/Link/Instructor, then Lesson N: Title format
   - Sentence-based chunking with configurable overlap (config: CHUNK_SIZE=800, CHUNK_OVERLAP=100)

5. **ToolManager & CourseSearchTool** (`search_tools.py`) - Tool system for AI
   - Implements abstract Tool interface for extensibility
   - CourseSearchTool uses VectorStore.search() unified interface
   - Tracks sources for frontend display via last_sources attribute

6. **SessionManager** (`session_manager.py`) - Conversation history management
   - Maintains per-session message history with configurable limit (MAX_HISTORY=2)
   - Auto-truncates old messages to stay within limits

### Data Models (`models.py`)

- **Course**: Container for course metadata and lessons list
- **Lesson**: Individual lesson with number, title, optional link
- **CourseChunk**: Text chunk with course/lesson attribution and chunk_index

### API Layer (`app.py`)

FastAPI application with key endpoints:
- `POST /api/query` - Main query endpoint, returns QueryResponse with answer, sources, session_id
- `GET /api/courses` - Returns course statistics and titles

On startup, automatically loads documents from `../docs/` directory.

## Key Data Flow Patterns

### Document Ingestion Flow

1. `RAGSystem.add_course_folder()` → checks for existing courses to avoid duplicates
2. `DocumentProcessor.process_course_document()` → parses structured text into Course + CourseChunks
3. `VectorStore.add_course_metadata()` → adds to catalog collection (title is ID)
4. `VectorStore.add_course_content()` → adds chunks to content collection

### Query Processing Flow (Tool-Based)

1. User query → `RAGSystem.query()`
2. Builds prompt with conversation history from SessionManager
3. `AIGenerator.generate_response()` with tool definitions
4. Claude may invoke `search_course_content` tool
5. `ToolManager.execute_tool()` → `CourseSearchTool.execute()`
6. `VectorStore.search()` handles course name resolution + content search
7. Tool results returned to Claude for final synthesis
8. Response + sources returned to user
9. Exchange saved to SessionManager

### Vector Store Search Resolution

The `VectorStore.search()` method is the unified interface:
1. If course_name provided: fuzzy match against catalog via `_resolve_course_name()`
2. Build ChromaDB filter from resolved course_title and/or lesson_number
3. Search content collection with semantic query + filters
4. Return SearchResults dataclass

## Important Conventions

### Course Document Format

Course documents in `docs/` must follow this structure:
```
Course Title: [title]
Course Link: [url]
Course Instructor: [name]

Lesson 0: [title]
Lesson Link: [url]
[lesson content...]

Lesson 1: [title]
[lesson content...]
```

First three lines are metadata, then lessons with "Lesson N:" markers. Links are optional.

### Chunk Context Injection

DocumentProcessor adds context to chunks for better retrieval:
- First chunk of lesson: `"Lesson {N} content: {text}"`
- Last lesson chunks: `"Course {title} Lesson {N} content: {text}"`

This helps the vector store understand chunk context during semantic search.

### ChromaDB ID Strategy

- **Course catalog**: Uses `course.title` as ID (allows direct lookup)
- **Course content**: Uses `"{course_title}_{chunk_index}"` as ID

### Tool Execution Pattern

The AIGenerator implements extended conversation pattern for tools:
1. Initial API call with tools
2. If `stop_reason == "tool_use"`: collect tool results
3. Continue conversation with tool results as user message
4. Get final response without tools (prevents loops)

### Configuration (config.py)

All tunable parameters centralized in Config dataclass:
- `CHUNK_SIZE=800, CHUNK_OVERLAP=100`: Document chunking parameters
- `MAX_RESULTS=5`: Default search results limit
- `MAX_HISTORY=2`: Conversation turns to remember (2 = 4 messages total)
- `ANTHROPIC_MODEL="claude-sonnet-4-20250514"`
- `EMBEDDING_MODEL="all-MiniLM-L6-v2"`: Sentence transformer for ChromaDB

## Frontend Structure

Located in `frontend/`:
- `index.html` - Main web interface
- `script.js` - Client-side logic for API calls
- `style.css` - Styling

The app mounts static files at root path, served by FastAPI.
