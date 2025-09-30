# Sample MCP Server for ChatGPT Deep Research

This is a sample **Model Context Protocol (MCP)** server designed to work with ChatGPT’s **Deep Research** feature. It provides semantic search through [OpenAI Vector Store](https://platform.openai.com/docs/vector-stores) and document‑retrieval capabilities, demonstrating how to build custom MCP servers that extend ChatGPT with company‑specific knowledge and tools.

## Features

- **Search tool** — semantic search using OpenAI Vector Store API
- **Fetch tool** — complete document retrieval (full text + metadata)
- **SSE transport** — Server‑Sent Events for real‑time communication with ChatGPT
- **Sample data** — five technical documents bundled for quick tests
- **MCP compliant** — follows the official MCP spec for deep‑research integrations

## Requirements

|          | Version             |
| -------- | ------------------- |
| Python   | 3.8 +               |
| fastmcp  | ≥ 2.9.0             |
| uvicorn  | ≥ 0.34.3            |
| openai   | latest              |
| pydantic | (pulled by fastmcp) |

## Installation

```bash
pip install fastmcp uvicorn openai
```

Export your OpenAI key:

```bash
export OPENAI_API_KEY="YOUR_API_KEY"
```

Run the server:

```bash
python main.py
```

The server listens on [**http://0.0.0.0:8000**](http://0.0.0.0:8000) (or the `$PORT` Render passes) with SSE enabled.

---

## Usage

### Connect to ChatGPT Deep Research

1. **ChatGPT → Settings**
2. Open the **Connectors** tab
3. **Add connector** with URL `http://<your-domain>:8000/sse/`
4. Click **Test connection** — it should show *available*

### Endpoints

| Endpoint | Purpose                                        |
| -------- | ---------------------------------------------- |
| `/sse/`  | Main MCP endpoint (SSE)                        |
| `/`      | Health‑check (tool registration shows in logs) |

### Tools

#### Search

| Field   | Value                                   |
| ------- | --------------------------------------- |
| Purpose | Semantic search of the vector store     |
| Input   | Natural‑language query                  |
| Output  | List of docs (`id`, `title`, `snippet`) |

#### Fetch

| Field   | Value                                  |
| ------- | -------------------------------------- |
| Purpose | Retrieve full document text + metadata |
| Input   | `file-xxx` id (from Search)            |
| Output  | Complete document content              |

### Vector store integration

The default vector store is `vs_682552f3ab90819185d4b99adcae7a07`, containing for example **Palantir 10‑Q** reports. Only OpenAI Vector Store APIs are used — there’s **no local fallback**.

---

## Customisation

### Use your own vector store

1. Change `VECTOR_STORE_ID` in `main.py`.
2. Upload docs via the OpenAI API.
3. Recommended JSON structure:

```json
{
  "id": "unique_identifier",
  "title": "Document Title",
  "text": "Short description",
  "content": "Full document content",
  "url": "https://optional-source.com",
  "metadata": {
    "category": "document_category",
    "author": "Author Name",
    "date": "2024-01-01",
    "tags": ["tag1", "tag2"]
  }
}
```

4. Restart the server.

### Tweak search logic

- Query multiple stores
- Custom ranking / filters
- Different snippet length or formatting

---

## Deployment

### Local dev

```bash
python main.py   # runs on http://localhost:8000/sse/
```

### Production (Render example)

1. Push the repo with `requirements.txt`.
2. **Start command**: `python main.py` (reads `$PORT`).
3. Set `OPENAI_API_KEY` and `VECTOR_STORE_ID` env vars.

Render gives HTTPS and logs out‑of‑the‑box.

### Tunnelling for local tests

```bash
ngrok http 8000         # or
cloudflared tunnel --url http://localhost:8000
```

---

## Architecture

- **FastMCP** — MCP implementation
- **Uvicorn** — ASGI server
- **OpenAI Vector Store** — search & retrieval backend

## Troubleshooting

| Problem               | Checklist                                      |
| --------------------- | ---------------------------------------------- |
| Server won’t start    | Port busy? `$OPENAI_API_KEY` set?              |
| ChatGPT can’t connect | Is the URL public / HTTPS?                     |
| No search results     | Correct `VECTOR_STORE_ID`? Documents uploaded? |
| Vector store errors   | Store exists & contains files?                 |
| Tools missing         | Check startup logs for tool registration       |

### Quick debug commands

```bash
# Test SSE endpoint
curl http://localhost:8000/sse/

# List OpenAI models
python - <<'PY'
from openai import OpenAI
print(OpenAI().models.list())
PY
```

---

