## Blog Generation Service (LangGraph + FastAPI)

A minimal agentic blog generation API built with FastAPI, LangChain, and LangGraph. It creates SEO-friendly blog titles and detailed Markdown content from a topic, with optional translation workflows (Hindi, French) powered by Groq's Llama 3.1 models.

### Features
- **Topic-based blog generation**: Title + detailed Markdown content
- **Language-aware workflow**: Optional translation to Hindi or French via routing
- **Composable graph**: LangGraph `StateGraph` with clear nodes and edges
- **FastAPI endpoint**: Simple `/blogs` POST endpoint ready for integration
- **Env-configured**: Uses `.env` for API keys and LangSmith integration

### Tech Stack
- **API**: FastAPI, Uvicorn
- **LLM**: Groq `ChatGroq` (`llama-3.1-8b-instant`)
- **Orchestration**: LangGraph, LangChain

### Project Structure
```
app.py                     # FastAPI app exposing /blogs
langgraph.json             # LangGraph Studio config
request.json               # Sample requests for topic and language flows
src/
  graphs/graph_builder.py  # Builds LangGraph workflows (topic/language)
  llms/groqllm.py          # Groq LLM wrapper
  nodes/blog_node.py       # Title, content, translation, routing nodes
  states/blogstate.py      # Pydantic models and state typing
```

### Prerequisites
- Python 3.10+
- Groq API key
- (Optional) LangSmith/LangChain API key for tracing

### Setup
1) Clone and enter the project directory.

2) Create a `.env` file (you can copy `_copy.env`):
```
LANGCHAIN_PROJECT="your-project-name"
LANGCHAIN_API_KEY="your-langsmith-or-langchain-key"
GROQ_API_KEY="your-groq-key"
```

3) Install dependencies (pick one):
- Using `pip`:
```
pip install -r requirements.txt
```
- Using `uv` (pyproject):
```
uv sync
```

### Run the API
```
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```
- Swagger UI: `http://localhost:8000/docs`

### API Usage
POST `/blogs`
- Generates blog title and content from `topic`.
- If `language` is provided (`hindi` or `french`), content is translated accordingly.

Request bodies:
```
{
  "topic": "Agentic AI"
}
```
```
{
  "topic": "Agentic AI",
  "language": "french"
}
```

Response (example):
```
{
  "data": {
    "blog": {
      "title": "...",
      "content": "...markdown..."
    },
    "current_language": "french"
  }
}
```

### How It Works
- `src/llms/groqllm.py` creates a Groq `ChatGroq` client from `GROQ_API_KEY`.
- `src/graphs/graph_builder.py` builds a `StateGraph` with nodes:
  - `title_creation` → `content_generation` → `route` (for language flow)
  - Conditional edges route to `hindi_translation` or `french_translation`.
- `src/nodes/blog_node.py` implements node functions using the LLM:
  - Title generation, content generation (Markdown), and structured translation.
- `app.py` selects the graph based on payload fields and returns the final state.

### Development Notes
- `langgraph.json` provides a pointer for LangGraph Studio (`blog_generator_agent`).
- `request.json` includes sample bodies for quick testing.
- Be sure to set both `GROQ_API_KEY` and (optionally) `LANGCHAIN_API_KEY` before running.

### Troubleshooting
- Missing keys: Ensure `.env` is loaded and values are set.
- 401/403 from LLM: Verify `GROQ_API_KEY` and model access.
- Empty output: Confirm `topic` is provided; check server logs.

### License
MIT (or your chosen license)
