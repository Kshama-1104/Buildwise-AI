<h1 align="center">BuildWise AI</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=24&duration=2800&pause=800&color=14B8A6&center=true&vCenter=true&width=900&lines=Authority-Aware+RAG+for+Building+Compliance;FastAPI+%2B+Supabase+pgvector+%2B+LLM+Grounding;Enterprise+Knowledge+Assistant+for+Permit+Research" alt="Animated typing summary for BuildWise AI" />
</p>

<p align="center">
  A production-oriented AI knowledge assistant for construction permits, zoning, building approvals, FAR/FSI, setbacks, occupancy requirements, and authority-specific compliance research.
</p>

<p align="center">
  <a href="https://buildwise-ai-two.vercel.app"><strong>Live Frontend</strong></a>
  |
  <a href="https://buildwise-ai-75no.onrender.com/docs"><strong>Backend API Docs</strong></a>
  |
  <a href="https://buildwise-ai-75no.onrender.com/health"><strong>Health Check</strong></a>
  |
  <a href="https://github.com/gagandeepsingh76/buildwise-ai"><strong>Repository</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=nextdotjs" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19-20232a?style=for-the-badge&logo=react" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178c6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/FastAPI-0.124-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Python-3.11+-3776ab?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Supabase-pgvector-3ecf8e?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase pgvector" />
  <img src="https://img.shields.io/badge/OpenAI-ready-111827?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI ready" />
  <img src="https://img.shields.io/badge/Gemini-ready-4285f4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini ready" />
</p>

<p align="center">
  <img src="./public/readme/social-preview.png" alt="BuildWise AI social preview" width="920" />
</p>

> [!IMPORTANT]
> BuildWise AI is designed for compliance research and document-grounded decision support. It is not a substitute for licensed architectural, legal, structural, or municipal review. The system intentionally asks for jurisdiction context and surfaces uncertainty when official source text is missing.

## Project Highlights

| Area | What this repository implements |
| --- | --- |
| AI pattern | Retrieval-Augmented Generation with authority-aware retrieval and source-grounded answers |
| Domain | Building permissions, zoning, permits, FAR/FSI, setbacks, occupancy, inspections, required documents |
| Retrieval | Supabase PostgreSQL with `pgvector`, semantic similarity, metadata filters, and lexical fallback |
| Documents | Admin PDF upload, text extraction, chunking, embeddings, storage, preview, delete, and reindex flows |
| LLMs | Local extractive generation plus Gemini, Groq, OpenRouter, and OpenAI-compatible chat providers |
| Backend | FastAPI service with typed Pydantic schemas, ORJSON responses, structured logging, and OpenAPI docs |
| Frontend | Next.js App Router UI with assistant workflow, authority comparison, reports, history, bookmarks, and admin screens |
| Deployment | Vercel frontend, Render Docker backend, Supabase migrations, and Docker Compose local development |

## Why This Project Matters

Construction compliance work is fragmented across PDFs, circulars, local authority portals, bylaws, approval workflows, and jurisdiction-specific interpretations. Generic chatbots are risky in this domain because the same question can have different answers depending on city, state, authority, project type, road width, plot size, occupancy, and document version.

BuildWise AI tackles this as an AI engineering problem:

- Detect jurisdiction before retrieval.
- Search uploaded official authority documents, with configured authority profiles used only as low-confidence fallback context.
- Return structured answers with approvals, documents, restrictions, inspections, risks, next steps, citations, confidence, and uncertainty notes.
- Let administrators improve the knowledge base by uploading and reindexing authority PDFs.
- Keep the LLM provider replaceable so teams can run local/extractive mode or use hosted providers such as Gemini or OpenAI.

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Solution Overview](#solution-overview)
- [Engineering Signal](#engineering-signal)
- [Architecture](#architecture)
- [End-to-End RAG Pipeline](#end-to-end-rag-pipeline)
- [AI Workflow](#ai-workflow)
- [User Workflow](#user-workflow)
- [Admin Workflow](#admin-workflow)
- [Tech Stack](#tech-stack)
- [Folder Structure](#folder-structure)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Running Locally](#running-locally)
- [Deployment](#deployment)
- [API Endpoints](#api-endpoints)
- [Screenshots](#screenshots)
- [Demo GIF](#demo-gif)
- [Sample Queries](#sample-queries)
- [RAG Pipeline Explanation](#rag-pipeline-explanation)
- [Embedding Pipeline](#embedding-pipeline)
- [Chunking Strategy](#chunking-strategy)
- [Vector Database](#vector-database)
- [LLM Integration](#llm-integration)
- [Authentication Flow](#authentication-flow)
- [Performance Optimizations](#performance-optimizations)
- [Design Decisions](#design-decisions)
- [Challenges Faced](#challenges-faced)
- [Learnings](#learnings)
- [Future Roadmap](#future-roadmap)
- [License](#license)
- [Contact](#contact)

## Engineering Signal

| Recruiter / ATS Keyword | Evidence in this repository |
| --- | --- |
| Retrieval-Augmented Generation | Authority-scoped retrieval before answer generation |
| Vector Search / Semantic Search | `pgvector` embeddings searched through `match_document_chunks` |
| LLM Integration | Local, Gemini, Groq, OpenRouter, and OpenAI-compatible providers |
| AI Backend Engineering | FastAPI, Pydantic schemas, dependency-injected services, structured responses |
| Knowledge Ingestion | PDF upload, text extraction, chunking, embeddings, reindexing |
| Production Architecture | Vercel frontend, Render Docker backend, Supabase database/storage, CORS, admin guard |
| Full-Stack AI Product | Next.js assistant UI, admin console, source cards, history, bookmarks, report export |

## Project Overview

BuildWise AI is a full-stack AI system for authority-specific construction compliance research. A user can ask a question like "Can I build a roof garden in Kanpur?", provide optional project context, and receive a structured answer scoped to the detected authority.

The application is built as a deployable monorepo:

- `frontend`: Next.js 16, React 19, TypeScript, Tailwind CSS 4, Framer Motion, Lucide React, Radix UI primitives, English/Hindi UX toggles, report export, and admin document workflows.
- `backend`: FastAPI, Pydantic schemas, PDF ingestion, authority detection, query understanding, embeddings, retrieval, LLM orchestration, and protected admin APIs.
- `supabase`: PostgreSQL schema, `pgvector`, private PDF storage bucket, RLS policies, retrieval RPC, authority seed data, and document chunk count triggers.
- `shared`: authority catalog and API contract types used across the system.

## Problem Statement

Building approval research is slow and error-prone because critical information is scattered across:

- local development authority websites
- municipal approval portals
- uploaded PDFs and bylaws
- document revisions and circulars
- location-specific terminology
- informal approval workflows
- project-specific constraints such as plot size, floors, road width, occupancy, and property type

For a construction team, the real question is rarely "what does the model know?" It is "which authority applies, which official source supports the answer, and what remains uncertain?"

## Solution Overview

BuildWise AI combines domain-specific query understanding with source-grounded RAG:

1. Detect the city, state, authority, project type, property type, occupancy, plot size, floors, and road width where possible.
2. Refuse to answer generically when city or authority context is missing.
3. Retrieve uploaded authority document chunks using authority, city, state, document type, semantic similarity, and lexical fallback.
4. Generate a structured compliance response from retrieved context.
5. Return citations, official authority links, confidence, uncertainty notes, and suggested follow-up questions.
6. Let admins upload official PDFs so future answers are grounded in better evidence.

## Architecture

<p align="center">
  <img src="./public/readme/architecture.png" alt="BuildWise AI system architecture" width="100%" />
</p>

```mermaid
flowchart TD
    user[User] --> frontend[Next.js Frontend]
    admin[Admin] --> frontend

    frontend --> api[FastAPI API]

    api --> understanding[Query Understanding]
    understanding --> authority[Authority Detection]
    authority --> retrieval[RAG Retrieval Service]

    retrieval --> embeddings[Embedding Service]
    embeddings --> pgvector[(Supabase PostgreSQL + pgvector)]

    api --> generation[Grounded Generation Service]
    retrieval --> generation
    generation --> response[Structured Compliance Response]
    response --> frontend

    frontend --> reports[PDF Report / Bookmarks / History]

    frontend --> upload[Admin PDF Upload Endpoint]
    upload --> parser[pypdf Text Extraction]
    parser --> chunking[Chunking Pipeline]
    chunking --> embeddings
    upload --> storage[(Supabase Private Storage)]

    pgvector --> documents[(Documents + Chunks + Authorities)]
```

## End-to-End RAG Pipeline

<p align="center">
  <img src="./public/readme/pipeline.png" alt="BuildWise AI end-to-end RAG pipeline" width="100%" />
</p>

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Next.js UI
    participant API as FastAPI
    participant Q as Query Understanding
    participant R as Retrieval Service
    participant V as Supabase pgvector
    participant L as LLM Provider

    U->>UI: Ask compliance question
    UI->>API: POST /ask
    API->>Q: Detect jurisdiction and project context
    Q-->>API: DetectionResult

    alt Missing jurisdiction
        API-->>UI: Clarification question
        UI-->>U: Ask for city or authority
    else Jurisdiction identified
        API->>R: Retrieve authority-scoped sources
        R->>V: match_document_chunks RPC
        V-->>R: Ranked document chunks
        R-->>API: SourceReference list
        API->>L: Generate JSON answer from retrieved context
        L-->>API: GroundedAnswer
        API-->>UI: AskResponse with citations
        UI-->>U: Answer, sources, confidence, uncertainty
    end
```

## AI Workflow

```mermaid
flowchart LR
    A[Question + Wizard Context] --> B[Normalize Query]
    B --> C[Detect Authority]
    C --> D{City and Authority Found?}
    D -- No --> E[Return Clarification Question]
    D -- Yes --> F[Build Retrieval Filters]
    F --> G[Embed Query]
    G --> H[pgvector Search]
    H --> I{Vector Coverage Strong?}
    I -- Yes --> K[Rank Uploaded Sources]
    I -- No or Thin --> J[Lexical Fallback]
    J --> K
    K --> L{Uploaded Sources Found?}
    L -- Yes --> M[Generate Grounded JSON Answer]
    L -- No --> S[Authority Profile Fallback + Low Confidence]
    S --> M
    M --> N[Sanitize Provider Output]
    N --> O[Return Citations + Confidence]
```

## User Workflow

The user workflow is built around guided context capture and source-grounded review.

```mermaid
flowchart TD
    A[Open App] --> B[Select Language]
    B --> C[Choose Authority or Auto Detect]
    C --> D[Enter Project Context]
    D --> E[Ask Compliance Question]
    E --> F[Review Structured Answer]
    F --> G[Inspect Official Sources]
    G --> H[Bookmark, Share, or Export PDF Report]
```

## Admin Workflow

Admins improve retrieval quality by indexing official documents.

<p align="center">
  <img src="./public/readme/workflow.png" alt="BuildWise AI user and admin workflow" width="100%" />
</p>

```mermaid
flowchart TD
    A[Admin Enters API Key] --> B[Upload Official PDF]
    B --> C[Add Metadata]
    C --> D[Extract Text]
    D --> E[Chunk With Overlap]
    E --> F[Generate Embeddings]
    F --> G[Index In document_chunks]
    G --> H[Preview, Reindex, Delete, or Search]
```

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript 5, Tailwind CSS 4 |
| UI | Radix UI primitives, shadcn-style local components, Lucide React, Framer Motion, next-themes |
| Forms and validation | React Hook Form, Zod, Pydantic |
| Backend | FastAPI, Uvicorn, Pydantic Settings, ORJSONResponse |
| AI orchestration | Authority detection, RAG retrieval, provider-pluggable grounded generation |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2`, 384 dimensions, hash fallback for local resilience |
| Vector database | Supabase PostgreSQL, `pgvector`, `ivfflat`, `match_document_chunks` RPC |
| PDF processing | `pypdf`, FastAPI multipart uploads, Supabase private storage |
| LLM providers | `local`, Gemini, Groq, OpenRouter, OpenAI-compatible chat completions |
| Deployment | Vercel, Render Docker web service, Supabase, Docker Compose |
| Testing | Pytest backend tests, ESLint and Next.js build checks |

<table>
  <tr>
    <td><strong>Frontend</strong><br />SaaS-style assistant, authority comparison, reports, bookmarks, source cards, admin console.</td>
    <td><strong>Backend</strong><br />FastAPI service with explicit schemas, dependency-injected services, admin guard, and OpenAPI docs.</td>
  </tr>
  <tr>
    <td><strong>RAG Core</strong><br />Semantic retrieval, jurisdiction filters, lexical fallback, source references, confidence and uncertainty handling.</td>
    <td><strong>Knowledge Base</strong><br />Supabase tables for authorities, documents, chunks, sessions, favorites, feedback, and private PDFs.</td>
  </tr>
</table>

## Folder Structure

```text
buildwise-ai/
|-- backend/
|   |-- app/
|   |   |-- api/routes/          # FastAPI route modules
|   |   |-- core/                # settings and logging
|   |   |-- db/                  # Supabase repository
|   |   |-- models/              # Pydantic request/response schemas
|   |   |-- services/            # assistant, retrieval, LLM, embeddings, documents
|   |   |-- utils/               # PDF and text utilities
|   |   `-- main.py              # FastAPI app entrypoint
|   |-- scripts/                 # ingestion helper scripts
|   |-- tests/                   # backend tests
|   |-- Dockerfile
|   `-- requirements.txt
|-- frontend/
|   |-- src/app/                 # Next.js App Router
|   |-- src/components/app/      # BuildWise application UI
|   |-- src/components/ui/       # local UI primitives
|   |-- src/lib/                 # API client, types, i18n, utilities
|   `-- public/assets/           # app assets
|-- public/readme/               # README visuals generated for this repository
|-- supabase/
|   |-- migrations/              # schema, seed data, storage, chunk-count trigger
|   `-- seed/
|-- shared/                      # authority catalog and TypeScript contracts
|-- docs/                        # architecture, deployment, operations, security notes
|-- docker-compose.yml
|-- render.yaml
|-- package.json
`-- README.md
```

## Installation

### Prerequisites

| Requirement | Version |
| --- | --- |
| Node.js | `>=20.9.0` |
| npm | `>=10.0.0` |
| Python | `>=3.11` |
| Supabase | Required for persistent `pgvector` storage |
| Docker | Optional, for Compose-based local development |

Clone the repository:

```bash
git clone https://github.com/gagandeepsingh76/buildwise-ai.git
cd buildwise-ai
```

Install frontend dependencies:

```bash
npm --prefix frontend install
```

Install backend dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r backend/requirements.txt
```

On macOS/Linux, activate the virtual environment with:

```bash
source .venv/bin/activate
```

## Environment Variables

The repository includes `.env.example` at the project root and `backend/.env.example` for backend-focused configuration.

<details>
<summary><strong>Frontend variables</strong></summary>

Create `frontend/.env.local` for local frontend development:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_API_BASE_URL` | Base URL for the FastAPI backend |
| `NEXT_PUBLIC_API_URL` | Optional alternate backend URL supported by the frontend client |
| `NEXT_PUBLIC_SUPABASE_URL` | Optional Supabase project URL for frontend-facing features |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Optional Supabase anon key for frontend-facing features |

</details>

<details>
<summary><strong>Backend variables</strong></summary>

Create `.env` from `.env.example` or `backend/.env` from `backend/.env.example`:

```env
APP_ENV=development
APP_NAME=BuildWise AI
API_BASE_URL=http://localhost:8000
FRONTEND_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
ADMIN_API_KEY=change-this-before-production

SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_ANON_KEY=
SUPABASE_STORAGE_BUCKET=authority-documents

EMBEDDING_PROVIDER=sentence-transformers
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
EMBEDDING_DIMENSIONS=384

LLM_PROVIDER=local
LLM_MODEL=
GEMINI_API_KEY=
GROQ_API_KEY=
OPENROUTER_API_KEY=
OPENAI_API_KEY=

RAG_TOP_K=8
RAG_MIN_SIMILARITY=0.18
MAX_UPLOAD_MB=25
```

| Variable | Purpose |
| --- | --- |
| `APP_ENV` | Runtime environment. Production disables unsafe admin placeholder keys |
| `FRONTEND_ORIGINS` | Comma-separated CORS allowlist |
| `ADMIN_API_KEY` | Required for upload, delete, preview, and reindex admin endpoints |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Backend-only Supabase service role key |
| `SUPABASE_STORAGE_BUCKET` | Private PDF storage bucket, default `authority-documents` |
| `EMBEDDING_MODEL` | Sentence-transformers model used for chunk/query vectors |
| `LLM_PROVIDER` | `local`, `gemini`, `groq`, `openrouter`, or `openai` |
| `RAG_TOP_K` | Maximum chunks requested during retrieval |
| `RAG_MIN_SIMILARITY` | Minimum score threshold for vector and lexical retrieval |
| `MAX_UPLOAD_MB` | PDF upload size limit |

</details>

> [!WARNING]
> Keep `SUPABASE_SERVICE_ROLE_KEY`, `ADMIN_API_KEY`, and provider API keys on the backend only. Do not expose service-role credentials through `NEXT_PUBLIC_*` variables.

## Running Locally

### Option 1: Run services separately

Start the backend:

```bash
python -m uvicorn app.main:app --app-dir backend --reload --host 0.0.0.0 --port 8000
```

Start the frontend:

```bash
npm --prefix frontend run dev -- --hostname 127.0.0.1 --port 3000
```

Open:

```text
http://127.0.0.1:3000
```

Useful local URLs:

| URL | Purpose |
| --- | --- |
| `http://localhost:8000/health` | Backend health check |
| `http://localhost:8000/docs` | FastAPI Swagger UI |
| `http://localhost:8000/redoc` | FastAPI ReDoc |
| `http://127.0.0.1:3000` | Next.js frontend |

### Option 2: Docker Compose

```bash
docker compose up --build
```

Stop services:

```bash
docker compose down
```

## Deployment

<p align="center">
  <img src="./public/readme/system-design.png" alt="BuildWise AI system design layers" width="100%" />
</p>

### Supabase

Run migrations in order:

```text
supabase/migrations/0001_init.sql
supabase/migrations/0002_seed_authorities.sql
supabase/migrations/0003_storage.sql
supabase/migrations/0004_document_chunk_count.sql
```

These migrations create:

- `authorities`
- `documents`
- `document_chunks`
- `query_sessions`
- `queries`
- `favorites`
- `feedback`
- private `authority-documents` storage bucket
- `match_document_chunks` retrieval RPC
- `pgvector` cosine index
- read policies for active authorities and indexed documents

### Render Backend

The repository includes `render.yaml` for a Docker web service:

| Setting | Value |
| --- | --- |
| Runtime | Docker |
| Root directory | `backend` |
| Health check | `/health` |
| Default plan | free |
| Default LLM provider | `local` |

Render free-tier services can sleep, so the first request after inactivity may be slow.

### Vercel Frontend

Configure the Vercel project root as:

```text
frontend
```

Set:

```env
NEXT_PUBLIC_API_BASE_URL=https://<render-service>.onrender.com
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

## API Endpoints

FastAPI exposes OpenAPI documentation at `/docs` and `/redoc`.

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/health` | Public | Service, database, embedding, and LLM provider health |
| `GET` | `/authorities` | Public | Supported authorities and jurisdiction metadata |
| `POST` | `/ask` | Public | Ask a compliance question and receive a grounded answer |
| `POST` | `/search` | Public | Search indexed document chunks |
| `GET` | `/documents` | Public | List indexed or external-reference documents |
| `GET` | `/documents/{document_id}` | Public | Fetch document metadata |
| `POST` | `/documents` | Admin key | Upload and index a PDF |
| `POST` | `/ingest` | Admin key | Upload and index a PDF through ingest alias |
| `DELETE` | `/documents/{document_id}` | Admin key | Soft-delete a document through the public document route |
| `GET` | `/admin/documents` | Admin key | Filter admin document records |
| `GET` | `/admin/documents/{document_id}` | Admin key | Fetch document plus indexed chunks |
| `GET` | `/admin/documents/{document_id}/file` | Admin key | Preview/download original PDF |
| `DELETE` | `/admin/documents/{document_id}` | Admin key | Hard-delete document, chunks, and stored PDF |
| `POST` | `/admin/documents/{document_id}/reindex` | Admin key | Rebuild chunks and embeddings from stored PDF |
| `GET` | `/history` | Public | List recent query history |
| `GET` | `/favorites` | Public | List saved favorites |
| `POST` | `/favorites` | Public | Save a favorite answer reference |
| `DELETE` | `/favorites/{favorite_id}` | Public | Delete a favorite |
| `POST` | `/feedback` | Public | Submit answer feedback |

### Example `/ask`

```bash
curl -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Can I build a roof garden in Kanpur?",
    "language": "en",
    "context": {
      "city": "Kanpur",
      "state": "Uttar Pradesh",
      "authority_id": "kda-kanpur",
      "project_type": "roof-garden",
      "property_type": "residential"
    }
  }'
```

The response includes:

```text
query_id
session_id
needs_clarification
jurisdiction
detected
answer.quick_summary
answer.required_approvals
answer.required_documents
answer.relevant_restrictions
answer.far_height_setback_notes
answer.inspection_requirements
answer.risks_common_mistakes
answer.suggested_next_steps
answer.official_authority_links
answer.confidence_indicator
answer.assumptions_uncertainty_notes
sources[]
suggested_questions[]
```

### Example Admin Upload

```bash
curl -X POST http://localhost:8000/documents \
  -H "X-Admin-Api-Key: <ADMIN_API_KEY>" \
  -F "file=@kda-bylaws.pdf" \
  -F "authority_id=kda-kanpur" \
  -F "title=KDA Building Bylaws" \
  -F "document_type=bylaws" \
  -F "city=Kanpur" \
  -F "state=Uttar Pradesh" \
  -F "country=India" \
  -F "official_url=https://www.kdaindia.co.in/" \
  -F "tags=building-plan,setback,approval"
```

## Screenshots

The repository includes an existing product preview asset plus generated README placeholders for diagrams and social preview.

<p align="center">
  <img src="./docs/screenshots/buildwise-product-preview.svg" alt="BuildWise AI product preview" width="100%" />
</p>

## Demo GIF

The animated README demo below is a documentation placeholder that illustrates the RAG flow. Run the app locally or open the deployed frontend for the interactive product.

<p align="center">
  <img src="./public/readme/demo.gif" alt="BuildWise AI demo GIF placeholder" width="100%" />
</p>

Generated README assets:

```text
public/readme/architecture.png
public/readme/workflow.png
public/readme/pipeline.png
public/readme/system-design.png
public/readme/social-preview.png
public/readme/demo.gif
```

## Sample Queries

Try questions that include a city or authority:

- Can I build a roof garden in Kanpur?
- What approvals are needed for a G+2 residential building in Lucknow?
- What documents are required for building plan approval in Delhi?
- Can I convert a residential property into commercial use in Delhi?
- What setbacks are required for a residential plot in Noida?
- Which authority applies to my city?
- What inspections are required before occupancy?
- Generate a permit checklist for my plot details.

If the city or authority is missing, the backend returns a clarification question instead of producing a generic answer.

## RAG Pipeline Explanation

BuildWise AI uses Retrieval-Augmented Generation to make answers depend on official source context.

| Stage | Implementation |
| --- | --- |
| Query normalization | `AskRequest` trims and normalizes user input |
| Query understanding | Regex and context-driven detection for authority, project type, occupancy, plot size, floors, road width |
| Jurisdiction guard | Missing city or authority triggers clarification |
| Retrieval filters | `authority_id`, city, state, document type, top-k, similarity threshold |
| Semantic retrieval | Query embedding searched against uploaded `document_chunks.embedding` values |
| Lexical fallback | Keyword/phrase scoring supplements weak vector results |
| Grounded generation | Provider prompt requires strict JSON and source-only answers |
| Response shaping | Pydantic models return structured answer sections and source cards |
| Persistence | Queries, history, favorites, feedback, and documents are stored when Supabase is configured |

## Embedding Pipeline

The embedding service uses:

```text
sentence-transformers/all-MiniLM-L6-v2
```

Key properties:

- 384-dimensional vectors
- normalized embeddings from sentence-transformers when the model is available
- deterministic hash embedding fallback if the model cannot load in a local/dev environment
- same embedding service used for uploaded chunks and user queries
- retrieval threshold controlled by `RAG_MIN_SIMILARITY`

## Chunking Strategy

PDF ingestion follows this path:

1. Read uploaded PDF bytes from FastAPI `UploadFile`.
2. Validate content type and `MAX_UPLOAD_MB`.
3. Extract page text with `pypdf`.
4. Normalize whitespace and remove null bytes.
5. Chunk pages with:

```text
max_words = 850
overlap_words = 120
```

6. Preserve page start, page end, token estimate, document metadata, authority slug, document type, and tags.
7. Embed each chunk.
8. Store chunk rows in `document_chunks`.

The overlap keeps context available across chunk boundaries, which matters for long bylaws and permit manuals.

## Vector Database

Supabase PostgreSQL is used as the system of record and vector database.

Important database pieces:

- `vector(384)` column on `document_chunks.embedding`
- `ivfflat` index with cosine distance
- generated `search_vector` for text search support
- metadata columns for authority, city, state, document type, official URL, tags, status, page ranges, and source kind
- `match_document_chunks` RPC for filtered vector retrieval

The retrieval RPC applies filters before ranking:

```sql
filter_authority_id
filter_city
filter_state
filter_document_type
min_similarity
match_count
```

When vector search returns weak coverage, the backend can supplement with lexical scoring over indexed chunk candidates.

## LLM Integration

The generation service supports multiple providers through `LLM_PROVIDER`:

| Provider | Notes |
| --- | --- |
| `local` | Default mode. Extractive and conservative. Does not require an external API key |
| `gemini` | Uses Google Gemini generate content API when `GEMINI_API_KEY` is present |
| `groq` | Uses OpenAI-compatible chat completions with Groq models |
| `openrouter` | Uses OpenRouter chat completions |
| `openai` | Uses OpenAI chat completions when `OPENAI_API_KEY` is present |

Provider prompts require strict JSON with these answer keys:

```text
quick_summary
is_allowed
applicable_authority
required_approvals
required_documents
relevant_restrictions
far_height_setback_notes
inspection_requirements
risks_common_mistakes
suggested_next_steps
official_authority_links
confidence_indicator
assumptions_uncertainty_notes
```

The backend sanitizes provider output to avoid leaking internal chunk IDs, document IDs, vector scores, metadata, or retrieval implementation details.

## Authentication Flow

BuildWise AI currently uses a simple admin-key model for protected document operations.

```mermaid
sequenceDiagram
    participant Admin
    participant UI as Frontend Admin UI
    participant API as FastAPI
    participant Guard as require_admin
    participant Docs as Document Service

    Admin->>UI: Enter admin key
    UI->>API: Upload/Reindex/Delete with X-Admin-Api-Key
    API->>Guard: Validate key with constant-time compare
    alt Invalid key
        Guard-->>API: 401 Unauthorized
        API-->>UI: Error
    else Valid key
        Guard-->>API: Continue
        API->>Docs: Perform document operation
        Docs-->>API: Result
        API-->>UI: Success response
    end
```

Notes:

- End-user assistant flows are guest-first in the current implementation.
- The Supabase schema includes `users`, but full role-based user authentication is not wired as the primary frontend flow.
- In production, admin uploads are disabled when `ADMIN_API_KEY` is empty, too short, or left as `change-this-before-production`.
- The frontend stores the admin key in session storage for the current browser session.

## Performance Optimizations

This repository includes several practical performance choices:

- CPU-friendly 384-dimensional embeddings.
- `pgvector` `ivfflat` index for cosine search.
- Authority/city/state/document-type filtering before ranking.
- Configurable `RAG_TOP_K` and `RAG_MIN_SIMILARITY`.
- Lexical fallback for thin vector coverage.
- ORJSON responses in FastAPI.
- Query/document services composed through cached dependency injection.
- Frontend request timeout handling and loading states.
- In-memory development fallback when Supabase is not configured.

No benchmark numbers are claimed in this README because the repository does not include a formal evaluation report yet.

## Design Decisions

| Decision | Reason |
| --- | --- |
| Authority-first answers | Building compliance depends heavily on jurisdiction |
| Clarify instead of guessing | Missing location makes generic advice unsafe |
| Source-grounded schema | Recruiters, engineers, and domain users can inspect answer quality |
| Provider-pluggable LLMs | Allows local/default mode and hosted models without rewriting business logic |
| Supabase + pgvector | Keeps metadata, documents, and vector search in one managed system |
| Admin upload workflow | Lets teams improve the knowledge base without changing code |
| Shared authority catalog | Keeps frontend/backend authority metadata aligned |
| Explicit uncertainty notes | Makes missing evidence visible instead of hidden |

## Challenges Faced

- Regulatory documents are often fragmented across authority websites and portals.
- A question can require different rules depending on plot, road width, occupancy, authority, and document version.
- Scanned PDFs need OCR before high-quality text extraction.
- Vector search alone can miss exact compliance terms, so lexical fallback is useful.
- LLMs must be prevented from inventing numeric FAR/FSI, height, setback, fee, or procedure details.
- Render free-tier deployments can cold start.
- Admin security is intentionally simple today and should evolve toward role-based access.

## Learnings

- RAG quality depends as much on metadata discipline as on embedding quality.
- In compliance workflows, uncertainty is a product feature, not a weakness.
- Jurisdiction detection should happen before retrieval.
- Source cards make AI answers reviewable by architects, consultants, and engineers.
- A conservative local fallback is valuable during development and provider outages.
- Provider prompts need strict schemas and output sanitization.

## Future Roadmap

- OCR preprocessing for scanned building bylaws and legacy circulars.
- Page-level citation viewer for uploaded PDFs.
- Role-based authentication and admin permissions.
- Retrieval evaluation harness with precision/recall and groundedness checks.
- Background ingestion jobs for large PDFs.
- More Indian authorities and updated official document collections.
- GIS/map-assisted authority detection.
- Saved projects and account-based compliance workspaces.
- Audit logs for admin ingestion and reindexing.
- Rate limiting, abuse controls, and observability dashboards.
- Automated authority document refresh from official portals where legally and technically appropriate.

## License

This checkout does not currently include a standalone `LICENSE` file. Add an explicit license before distribution, commercial reuse, or open-source consumption. If MIT is intended, add a root-level `LICENSE` containing the MIT terms.

## Contact

**Gagandeep Singh**

- GitHub: [@gagandeepsingh76](https://github.com/gagandeepsingh76)
- Project: [BuildWise AI](https://github.com/gagandeepsingh76/buildwise-ai)

---

<p align="center">
  Built as an AI engineering case study for authority-aware retrieval, semantic search, and source-grounded compliance assistance.
</p>
