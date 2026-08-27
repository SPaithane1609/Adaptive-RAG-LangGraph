# 🤖 Adaptive RAG with LangGraph

An adaptive Retrieval-Augmented Generation (RAG) system that intelligently **routes user queries** between a domain-specific vector store and live Wikipedia search — instead of always retrieving from a single fixed source.

Built with **LangGraph** for the routing/orchestration logic, **Astra DB (Cassandra)** as the vector store, **Groq** for fast LLM inference, and a **Gradio** UI for interaction.

## How it works

```
                        ┌─────────────────┐
                        │   User Question  │
                        └────────┬─────────┘
                                 │
                        ┌────────▼─────────┐
                        │   Router (LLM)    │
                        │  Classifies topic  │
                        └────┬─────────┬────┘
                             │         │
              ┌──────────────┘         └──────────────┐
              ▼                                        ▼
     ┌─────────────────┐                    ┌─────────────────────┐
     │  Vectorstore      │                    │   Wikipedia Search   │
     │  (Astra DB)        │                    │                       │
     │  agents, prompt    │                    │  general knowledge    │
     │  engineering,       │                    │  queries               │
     │  adversarial attacks│                    │                       │
     └────────┬─────────┘                    └──────────┬──────────┘
              │                                          │
              └──────────────────┬───────────────────────┘
                                  ▼
                        ┌──────────────────┐
                        │  Generate Answer   │
                        │      (LLM)          │
                        └──────────────────┘
```

A `RouteQuery` structured-output classifier decides, per question, whether the query is likely answered by the indexed knowledge base (topics: AI agents, prompt engineering, adversarial attacks on LLMs) or should fall back to a live Wikipedia lookup. The chosen source's documents are then passed to the LLM to generate a grounded answer.
<img width="1892" height="857" alt="MultiAIRAG screenshot" src="https://github.com/user-attachments/assets/e60cf25f-de4f-4dd4-97c3-c5474d4fce56" />


## Features

- **Adaptive routing** — a lightweight LLM classifier picks the retrieval source per query, instead of hardcoding one.
- **Vector search** — documents are chunked, embedded with `all-MiniLM-L6-v2`, and stored in Astra DB (Cassandra-backed vector store).
- **Live fallback** — out-of-domain questions are answered via a Wikipedia search tool.
- **LangGraph orchestration** — the routing → retrieval → generation flow is modeled as an explicit state graph.
- **Gradio front end** — a simple web UI to ask questions and inspect the retrieved sources behind each answer.

## Tech stack

| Component        | Tool                                   |
| ----------------- | --------------------------------------- |
| Orchestration      | LangGraph                               |
| LLM                | Groq (`openai/gpt-oss-20b`)             |
| Embeddings         | HuggingFace `all-MiniLM-L6-v2`          |
| Vector store       | Astra DB (Cassandra, via `cassio`)      |
| Fallback retrieval | Wikipedia API                           |
| UI                 | Gradio                                  |

## Getting started

### 1. Clone the repo

```bash
git clone https://github.com/<your-username>/adaptive-rag-langgraph.git
cd adaptive-rag-langgraph
```

### 2. Set up a virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy the example file and fill in your own credentials:

```bash
cp .env.example .env
```

You'll need:
- An [Astra DB](https://www.datastax.com/products/datastax-astra) database (free tier works) — grab your **Application Token** and **Database ID**.
- A [Groq API key](https://console.groq.com/keys) for LLM inference.

### 5. Run the notebook

Open `Adaptive_RAG_LangGraph.ipynb` in Jupyter/VS Code and run the cells top to bottom. The final cell launches a Gradio app locally (and optionally via a public `share=True` link).

> **Note:** this notebook was originally developed in Google Colab. It has been adapted to also run locally via `python-dotenv` — if you're running it in Colab, you can still use `google.colab.userdata` instead of a `.env` file.

## Example queries

- *"What is an LLM agent?"* → routed to the vector store (indexed content)
- *"Who is Lewis Hamilton?"* → routed to Wikipedia (general knowledge)

## Project structure

```
.
├── Adaptive_RAG_LangGraph.ipynb   # Main notebook: indexing, routing, graph, Gradio app
├── requirements.txt               # Python dependencies
├── .env.example                   # Template for required environment variables
├── .gitignore
└── README.md
```

## Future improvements

- Add automated relevance grading / self-correction (full Adaptive RAG / Corrective RAG loop with re-retrieval)
- Swap Gradio `share=True` for a proper deployment (Hugging Face Spaces, Render, etc.)
- Add unit tests for the routing logic
- Expand the indexed corpus beyond the three seed articles

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
