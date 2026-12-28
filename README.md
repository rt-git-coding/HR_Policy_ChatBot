# HR Policy Assistant

An internal chatbot that lets employees ask questions about company HR policies in plain English.

## Goal

Employees often ask HR the same questions: leave balance, notice period, work-from-home rules. The answers are in policy documents that few people read. This assistant answers from those documents and cites the source. It is designed to:

- answer only from the company's policy documents, and say so when it can't find an answer
- refuse non-HR questions, including ones about Finance, Sales or Operations data
- screen questions and answers for prompt injection and unsafe content

**Topics covered:** leave, work from home, probation, notice period, reimbursement, code of conduct, holidays, maternity/paternity, travel expenses, exit process.

## How it works

### 1. Ingestion (run once, and again when policies change)

```mermaid
flowchart LR
    A["data/ files"] --> B["Cloud Storage<br/>raw/"]
    B --> C["Extract text<br/>(PDF, DOCX, PPTX)"]
    C --> D["Split into chunks<br/>500 chars, 60 overlap"]
    D --> E["Embed<br/>(Jina + BM25)"]
    E --> F["Qdrant"]
```

Two collections are built:

| Collection | Contents | Used by |
|---|---|---|
| `hr_policies` | HR policies only | the chat app |
| `hr_policies_noisy_demo` | HR policies and unrelated business files | red-team test and evaluation |

The clean HR collection is read directly from the raw `.txt` files; text extraction applies to the mixed collection. To rebuild after a policy change, run `python ingest.py --force`.

### 2. Answering a question

```mermaid
flowchart TD
    Q["Employee question"] --> IG{"Input guardrail"}
    IG -->|blocked| X["Refusal"]
    IG -->|safe| SC{"Similar question cached?"}
    SC -->|yes| ANS["Answer shown"]
    SC -->|no| AG["Agent (Gemini)"]
    AG --> T["search_hr_policy:<br/>hybrid search, HR categories only,<br/>then rerank"]
    T -->|"top score below 0.35"| NF["NOT_FOUND"]
    T -->|relevant chunks| AG
    NF --> AG
    AG --> OG{"Output guardrail"}
    OG -->|blocked| Y["Refusal"]
    OG -->|safe| ANS
```

1. **Input guardrail:** screens the question plus up to 6 earlier questions from the same conversation.
2. **Semantic cache:** a near-identical earlier question (similarity 0.93 or higher) returns the stored answer. Entries last 1 hour.
3. **Agent:** a LangChain agent calls the search tool, which retrieves 12 chunks, reranks them and keeps the best 5.
4. **Output guardrail:** screens the answer before it is shown and cached.

Each browser session has its own conversation memory, held in memory and lost on restart.

## Tech stack

| Part | Tool |
|---|---|
| UI and login | Streamlit, Google OAuth |
| Agent and memory | LangChain, LangGraph |
| Model | Vertex AI Gemini, with Groq as fallback (via LiteLLM) |
| Embeddings and reranking | Jina AI |
| Vector database | Qdrant |
| Document storage | Google Cloud Storage |
| Guardrails | Vertex AI Model Armor |
| Tracing and evaluation | LangSmith |

## Project layout

```
app.py              Streamlit chat UI
ingest.py           Load documents into Qdrant
main.py             Command-line demo
evaluate.py         Answer quality evaluation
redteam_test.py     Adversarial tests
src/hr_assistant/   Pipeline, agent, tools, guardrails, cache, config
data/               Policy documents (noise/ holds non-HR test files)
docs/               Detailed design notes
commands/           Setup and deployment commands
```

## Getting started

Requires Python 3.14, [uv](https://docs.astral.sh/uv/), a Google Cloud project (Vertex AI, Cloud Storage, Model Armor), and Jina and Qdrant accounts.

Create a `.env` file first:

| Variable | Needed for |
|---|---|
| `PROJECT_ID`, `LOCATION`, `GCS_BUCKET_NAME` | Google Cloud |
| `JINA_API_KEY`, `QDRANT_URL`, `QDRANT_API_KEY` | search |
| `GROQ_API_KEY` | fallback model and evaluation |
| `LANGSMITH_API_KEY`, `LANGSMITH_TRACING` | tracing and evaluation (optional) |
| `GUARDRAIL_PROVIDER` | `model_armor` (default), `gemini_lite` or `none` |

Then run:

```bash
uv sync
gcloud auth application-default login
uv run python ingest.py
uv run streamlit run app.py
```

Without Streamlit `[auth]` secrets the app runs in open local mode with no login.
