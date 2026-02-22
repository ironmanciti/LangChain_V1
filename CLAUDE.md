# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A 3-day LangChain/LangGraph training course (Korean) covering AI agent development — from fundamentals through multi-agent patterns. Each topic has a paired `.py` (jupytext percent format) and `.ipynb` file, plus corresponding Streamlit apps for hands-on practice.

## Environment Setup

- **Python**: 3.12, managed via Conda (`conda activate langchain`)
- **Dependencies**: `environment.yml` for Conda; `requirements.txt` at root for pip
- **Env vars**: Create `.env` and set: `OPENAI_API_KEY` (required), `GOOGLE_API_KEY`, `TAVILY_API_KEY`, `NOTION_API_KEY`, `LANGCHAIN_API_KEY` (optional LangSmith tracing)

## Running Code

```bash
# Run a tutorial script directly
conda activate langchain
python 100_Models_Messages_Context.py

# Launch Jupyter
jupyter notebook

# Run Streamlit apps (from the subdirectory)
cd streamlit-llm_LangChain
streamlit run 050_ChatGPT.py

# Run MCP agent (requires two terminals)
python DB_MCP_Agent/agent_server.py   # Terminal 1
python DB_MCP_Agent/agent_client.py   # Terminal 2
```

## File Synchronization

`project.toml` configures jupytext with `formats = "ipynb, py:percent"`. Always edit the `.py` version as the source of truth — Jupyter auto-syncs to `.ipynb` on open.

## Architecture

### Tutorial Files (numbered progression)
- **100–102**: Fundamentals — models/messages, tools/agents, memory
- **110–120**: Semantic search (Chroma vector store) and RAG agents
- **210–220**: Data analysis (Pandas) and SQL agents (Chinook.db via SQLDatabaseToolkit)
- **310–350**: Multi-agent patterns — subagents, handoffs, router, skills, human-in-the-loop
- **400**: Deep Agent (planning + code execution + artifact generation)

`Template_Creation.ipynb` at root serves as the boilerplate template for new tutorial files.

### Common Code Patterns

Every tutorial file starts with:
```python
from dotenv import load_dotenv
import os
load_dotenv()
langsmith_api_key = os.getenv("LANGCHAIN_API_KEY", "")
if langsmith_api_key:
    os.environ["LANGCHAIN_TRACING_V2"] = "true"
```

Model initialization uses the provider-agnostic API:
```python
from langchain.chat_models import init_chat_model
model = init_chat_model("gpt-5-nano", model_provider="openai")
# Alternatives: "gemini-2.5-flash" / "google_genai", Anthropic models
```

### Streamlit Apps (`streamlit-llm_LangChain/`)
Each app mirrors a tutorial topic. Apps use `st.session_state` for LLM, agent, message history, and vector store persistence across Streamlit reruns. The Streamlit apps do **not** use jupytext — they are standalone `.py` files only.

### DB_MCP_Agent/
Standalone MCP server/client for Chinook database analysis:
- `agent_server.py`: FastMCP server using `@mcp.tool()` decorators and `asynccontextmanager` lifespan for DB connection management. Has its own `Chinook.db` copy.
- `agent_client.py`: Async LangChain agent using `MultiServerMCPClient`

### Data Files
- `Chinook.db` / `Chinook_Sqlite.sql`: Music store SQLite DB used by SQL agents (copy also in `DB_MCP_Agent/`)
- `data/sales_data.csv`: Sample CSV for data analysis agent demos
- `example_data/nke-10k-2023.pdf`: Nike 10-K filing for RAG/semantic search demos
- `chroma_langchain_db/`: Persistent Chroma vector store with pre-built embeddings
- `checkpoints.db`, `long_term_memory.db`, `memory_checkpoints.db`: SQLite checkpoint stores for LangGraph memory persistence

### Key Library Versions
- `langchain` 1.2, `langgraph` 1.0, `langchain-mcp-adapters` 0.1, `streamlit` 1.51
- `deepagents` 0.4 (used in 400_Deep_Agent.py), `fastmcp` 2.14 (used in DB_MCP_Agent)
