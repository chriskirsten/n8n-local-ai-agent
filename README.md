# n8n Local AI Agent

A fully local, private AI chat agent built with [n8n](https://n8n.io), [Ollama](https://ollama.com), and Docker. No API keys. No data leaving your machine. No per-token costs.

This is a foundational agentic workflow — a starting point for building more complex AI pipelines on top of local LLMs.

---

## What it does

Accepts a chat message, routes it through an AI Agent node backed by a locally running LLM (Llama 3.1 8B via Ollama), maintains conversation memory across turns within a session, and returns a response — all on-device.

```
User message
    ↓
Chat Trigger (n8n)
    ↓
AI Agent node
    ├── Ollama Chat Model (llama3.1:8b) ← reasoning engine
    └── Simple Memory ← conversation context
    ↓
Response
```

---

## Stack

| Component | Role |
|---|---|
| [n8n](https://n8n.io) | Workflow orchestration and agent canvas |
| [Ollama](https://ollama.com) | Local LLM runtime with GPU acceleration |
| [Llama 3.1 8B](https://ollama.com/library/llama3.1) | Language model (Meta, runs fully local) |
| [nomic-embed-text](https://ollama.com/library/nomic-embed-text) | Embedding model for future RAG workflows |
| Docker | Container runtime for n8n |

---

## Prerequisites

- Windows 10/11, macOS, or Linux
- [Docker Desktop](https://docs.docker.com/desktop/)
- [Ollama](https://ollama.com/download)
- GPU recommended (NVIDIA with 8GB+ VRAM, or Apple Silicon M-series)
- 10GB+ free disk space

---

## Setup

### 1. Install Ollama and pull models

```bash
ollama pull llama3.1:8b
ollama pull nomic-embed-text
```

Verify Ollama is running:

```bash
curl http://localhost:11434
# Expected: Ollama is running
```

### 2. Clone this repo

```bash
git clone https://github.com/chriskirsten/n8n-local-ai-agent.git
cd n8n-local-ai-agent
```

### 3. Start n8n

```bash
docker compose up -d
```

n8n will be available at `http://localhost:5678`

### 4. Create your owner account

Open `http://localhost:5678` in your browser and complete the one-time account setup. This is local only.

### 5. Add Ollama credential

- Go to **Settings → Credentials → Add credential → Ollama**
- Set Base URL to:

```
http://host.docker.internal:11434
```

> **Note:** Use `host.docker.internal` — not `localhost`. This routes from inside the Docker container to your host machine where Ollama is running.

### 6. Import the workflow

- In n8n, go to **Workflows → Import from file**
- Select `workflows/n8n-local-ai-agent.json`
- Open the **Ollama Chat Model** sub-node and assign your Ollama credential
- Hit **Save**

### 7. Test it

Click **Chat** in the top right of the canvas, send a message, and confirm a response comes back from your local model.

---

## Hardware notes

| Hardware | Expected cold start | Warm response |
|---|---|---|
| RTX 3070 Ti (8GB VRAM) | ~60-90s first load | ~15-30s |
| Apple M4 (16GB unified) | ~20-30s first load | ~8-15s |
| Apple M4 Pro (24GB unified) | ~10-15s first load | ~5-10s |

The first response in a session is slower because Ollama loads model weights into GPU memory. Subsequent messages in the same session are significantly faster.

---

## Useful commands

```bash
# Start n8n
docker compose up -d

# Stop n8n
docker compose down

# View logs
docker compose logs -f n8n

# List installed Ollama models
ollama list

# Check which model is loaded in memory
ollama ps

# Pull a faster/smaller model for testing
ollama pull llama3.2:3b
```

---

## Swapping models

To use a different model, double-click the **Ollama Chat Model** node in the workflow and select a different model from the dropdown. Any model installed via `ollama pull` will appear there.

Recommended alternatives for 8GB VRAM:

- `llama3.2:3b` — faster, smaller, good for testing
- `mistral:7b` — strong instruction following
- `phi4-mini` — Microsoft's efficient small model

---

## Roadmap

- [ ] Add tool nodes (web search, calculator, code execution)
- [ ] RAG pipeline with nomic-embed-text and a vector store
- [ ] Swap local model for Claude or GPT-4o for quality comparison
- [ ] Persistent memory across sessions using PostgreSQL
- [ ] GitHub Actions workflow for automated testing

---

## License

MIT
