# Enterprise IT Support Agentic RAG Copilot

An AI-powered enterprise IT support assistant built using **LangGraph, LangChain, Groq, Pinecone, Hugging Face, Tavily, and FastAPI**.

The application answers employee IT support questions using private company documents first. When internal knowledge is insufficient, it searches the web for relevant external information.

## Project Overview

### Business Problem

NovaRetail is a fictional enterprise with employees who frequently need assistance with:

- VPN connectivity
- Password resets and account access
- Multi-factor authentication (MFA)
- Software installation
- Laptop troubleshooting
- IT service desk procedures

Traditional keyword-based search can make it difficult to find relevant information. Generic chatbots can also generate answers that are not supported by company policies.

### Solution

The Enterprise IT Support Agentic RAG Copilot uses an agentic workflow to:

1. Understand and route incoming questions.
2. Retrieve relevant information from the private company knowledge base.
3. Evaluate whether the retrieved evidence is sufficient.
4. Search the external web when internal evidence is insufficient.
5. Rewrite queries and retry retrieval when necessary.
6. Generate answers grounded in the available evidence.

## Key Features

- **Agentic RAG Workflow:** Uses LangGraph for conditional routing and decision-making.
- **Private Knowledge Retrieval:** Uses Pinecone for semantic search over company documents.
- **Document Upload:** Supports PDF, TXT, Markdown, and DOCX files.
- **Evidence Grading:** Evaluates whether retrieved information is sufficient.
- **Web Search Fallback:** Uses Tavily when private knowledge is insufficient.
- **Query Rewriting:** Improves search queries and retries when evidence is weak.
- **Direct Responses:** Handles greetings and simple conversations without unnecessary retrieval.
- **Source Attribution:** Identifies whether an answer comes from private knowledge or external web search.
- **Audit Logging:** Records application activity using SQLite.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Agent Workflow | LangGraph |
| LLM | Groq |
| LLM Integration | LangChain |
| Embeddings | Hugging Face |
| Embedding Model | sentence-transformers/all-MiniLM-L6-v2 |
| Vector Database | Pinecone |
| External Search | Tavily |
| Backend | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Document Processing | PyPDF, python-docx |
| Database | SQLite |
| Deployment Packaging | Docker |

## System Architecture

```text
                  User
                   |
                   v
             Web Interface
                   |
                   v
                FastAPI
                   |
                   v
              LangGraph
                   |
                   v
             Route Question
                   |
          +--------+--------+
          |                 |
          v                 v
     Private KB         Direct Answer
      Retrieval
          |
          v
     Grade Evidence
          |
     +----+----+
     |         |
    Good      Weak
     |         |
     v         v
 Generate   Tavily Web
  from KB     Search
     |         |
     |         v
     |     Grade Web
     |     Evidence
     |         |
     |    +----+----+
     |    |         |
     |   Good      Weak
     |    |         |
     |    v         v
     | Generate  Rewrite Query
     |  from Web     |
     |               v
     |          Retry Retrieval
     |               |
     +-------+-------+
             |
             v
       Final Response
```

## Agentic RAG Workflow

The application uses a conditional workflow rather than a simple retrieve-and-generate approach.

### Workflow Steps

1. **Route Question:** Determines whether the user needs an IT knowledge-base answer or a direct response.
2. **Retrieve Private KB:** Searches Pinecone for relevant document chunks.
3. **Grade Evidence:** Uses the LLM to evaluate the retrieved information.
4. **Web Fallback:** Calls Tavily when private knowledge is insufficient.
5. **Query Rewriting:** Rewrites the original query and retries when the available evidence remains weak.
6. **Generate Answer:** Produces a response using the selected evidence or returns an insufficient-evidence message.

## Project Structure

```text
Enterprise-IT-Support-Agentic-RAG-Copilot/
|
|-- app/
|   |-- api/
|   |   |-- routes.py
|   |
|   |-- core/
|   |   |-- config.py
|   |   |-- logging.py
|   |
|   |-- rag/
|   |   |-- state.py
|   |   |-- vectorstore.py
|   |   |-- workflow.py
|   |
|   |-- services/
|   |   |-- audit.py
|   |   |-- ingestion.py
|   |
|   |-- main.py
|
|-- data/
|   |-- sample_kb/
|       |-- company_it_handbook.md
|       |-- service_desk_runbook.md
|
|-- static/
|   |-- css/
|   |-- js/
|
|-- templates/
|   |-- index.html
|
|-- Agentic-RAG-demo/
|   |-- Agentic_RAG.ipynb
|
|-- uploads/
|
|-- ingest_sample_kb.py
|-- requirements.txt
|-- run.py
|-- Dockerfile
|-- .env.example
|-- .gitignore
|-- README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Enterprise-IT-Support-Agentic-RAG-Copilot
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root using `.env.example` as a template.

Configure the following variables:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b

TAVILY_API_KEY=your_tavily_api_key

PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=fde-it-support-rag
PINECONE_NAMESPACE=company-it-kb

EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2

ADMIN_API_KEY=change-this-to-a-secure-key

APP_ENV=development
```

**Note:** The `openai/` prefix in the Groq model identifier is part of the Groq model name. The application uses Groq for LLM inference and does not require an OpenAI API key.

The Hugging Face embedding model runs locally.

### 5. Index sample knowledge-base documents

```bash
python ingest_sample_kb.py
```

This loads the sample company IT documents, splits them into smaller chunks, generates embeddings, and stores them in Pinecone.

### 6. Start the application

```bash
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8080
```

Open the application:

```text
http://127.0.0.1:8080
```

FastAPI documentation:

```text
http://127.0.0.1:8080/docs
```

## Document Upload

The application includes an **Add Company Document** feature.

Supported formats:

- PDF
- TXT
- Markdown
- DOCX

Uploaded documents are processed through the following pipeline:

```text
Document Upload
      |
      v
Document Loading
      |
      v
Text Chunking
      |
      v
Hugging Face Embeddings
      |
      v
Pinecone Vector Database
      |
      v
Available for Retrieval
```

Document uploads require the configured admin API key.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Application health check |
| POST | `/api/chat` | Submit an IT support question |
| POST | `/api/ingest` | Upload and index a document |

The document ingestion endpoint is protected using an admin API key.

## Example Questions

### Private Knowledge-Base Retrieval

**Question:** How do I connect to the company VPN?

Expected behaviour: Retrieve the relevant VPN instructions from the private company knowledge base.

### External Web Search

**Question:** What is the latest Microsoft Teams outage guidance?

Expected behaviour: Search for current external information when internal evidence is insufficient.

### Direct Response

**Question:** Hi, how are you?

Expected behaviour: Respond directly without unnecessary document retrieval.

### Document Upload

Upload a PDF containing information not present in the sample company knowledge base, then ask questions about its contents.

Expected behaviour: Retrieve relevant information from the newly indexed document.

## Security Considerations

- API keys are stored in environment variables.
- The `.env` file should never be committed to GitHub.
- Document ingestion is protected by an admin API key.
- Uploaded documents and local databases should not be committed to the public repository.
- A production deployment should use a strong admin key and appropriate access controls.

## Future Improvements

- User authentication and role-based access control.
- More advanced document management.
- Improved retrieval evaluation and testing.
- Conversation history.
- Production deployment and monitoring.

## Project Status

**Working prototype:** Core agent workflow, private knowledge retrieval, external web fallback, document ingestion, and source attribution have been tested locally.

## License

See the [LICENSE](LICENSE) file for licensing information.