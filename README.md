# Legal AI Platform

A production-grade, AI-powered legal document analysis platform with an integrated Dutch Legal AI Pipeline, hybrid legal search engine, and evidence-grade citation system.

![Legal AI](https://img.shields.io/badge/Legal%20AI-Platform-blue)
![Next.js](https://img.shields.io/badge/Next.js-14-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)
![Python](https://img.shields.io/badge/Python-3.11-yellow)

---

## 📋 Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
- [Pipeline Setup](#pipeline-setup)
- [Database Setup](#database-setup)
- [Environment Variables](#environment-variables)
- [Development Guide](#development-guide)
- [Production Deployment](#production-deployment)
- [API Documentation](#api-documentation)
- [Troubleshooting](#troubleshooting)

---

## ✨ Features

### Core Platform
- **Document Analysis**: AI-powered contract review, clause extraction, risk detection
- **Document Q&A**: Natural language queries with citations
- **Version Comparison**: Semantic diff with change highlighting
- **Compliance Mapping**: GDPR, AI Act framework alignment
- **Review Workflows**: Human-in-the-loop approval with audit trails

### Dutch Legal AI Pipeline
- **LlamaCloud Extraction**: One-time PDF extraction with retry logic
- **PageIndex Integration**: Hierarchical document indexing
- **OpenAI Enrichment**: Post-indexing summaries (no double cost)
- **Portable Master JSON**: Offline-first, reproducible results
- **Query Caching**: Fast repeated queries per matter

### Legal Search Engine
- **Hybrid Search**: Keyword (PostgreSQL tsvector) + Semantic (pgvector) + Structural
- **Dutch Legal Intelligence**: NL↔EN term normalization
- **Clause Type Detection**: Termination, indemnity, liability, etc.
- **Citation System**: Every answer traceable with exact quotes
- **Reviewer Workflow**: Approve/reject/comment on citations

### UI/UX
- **Atlassian-Grade Design**: Modern glassmorphism, gradients, animations
- **Document Reader**: Page navigation, highlighting, side panels
- **Pipeline Dashboard**: Real-time progress, logs, artifacts
- **Citation Review**: Evidence-grade validation workflow

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              LEGAL AI PLATFORM                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐              │
│  │   Next.js    │    │   Pipeline   │    │   Search     │              │
│  │   Frontend   │◄──►│   Worker     │◄──►│   Engine     │              │
│  │              │    │   (Python)   │    │   (Hybrid)   │              │
│  └──────────────┘    └──────────────┘    └──────────────┘              │
│         │                   │                   │                       │
│         │                   │                   │                       │
│         ▼                   ▼                   ▼                       │
│  ┌──────────────────────────────────────────────────────────────┐     │
│  │              POSTGRESQL + PGVECTOR DATABASE                   │     │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐         │     │
│  │  │Documents│  │Pipeline │  │ Search  │  │Citation │         │     │
│  │  │         │  │  Jobs   │  │ Chunks  │  │ Records │         │     │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘         │     │
│  └──────────────────────────────────────────────────────────────┘     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** 20+ 
- **Python** 3.11+
- **PostgreSQL** 15+ (with pgvector extension)
- **npm** or **pnpm**

### 1. Clone and Install

```bash
# Clone repository
git clone <repo-url>
cd legal-ai

# Install Node.js dependencies
npm install

# Install Python dependencies for pipeline worker
cd services/pipeline_worker
python -m venv venv
source venv/bin/activate  # On Windows: .\venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd ../..
```

### 2. Environment Setup

```bash
# Copy environment template
cp .env.example .env

# Edit .env with your configuration
# See "Environment Variables" section below
```

### 3. Database Setup

```bash
# Start PostgreSQL (Docker recommended)
docker-compose up -d db

# Run migrations
npx prisma migrate dev

# Generate Prisma client
npx prisma generate

# (Optional) Seed database
npx prisma db seed
```

### 4. Start Development Servers

**Terminal 1 - Pipeline Worker:**
```bash
cd services/pipeline_worker
source venv/bin/activate  # Windows: .\venv\Scripts\Activate.ps1
uvicorn worker_server:app --reload --port 8001
```

**Terminal 2 - Next.js App:**
```bash
npm run dev
```

**Terminal 3 - (Optional) Prisma Studio:**
```bash
npx prisma studio
```

### 5. Access Application

- **Web App**: http://localhost:3000
- **Pipeline Worker**: http://localhost:8001
- **Prisma Studio**: http://localhost:5555

---

## 🔧 Pipeline Setup

### Pipeline Architecture

```
PDF Upload → Extract (LlamaCloud) → Index (PageIndex) → Enrich (OpenAI) → Merge → Query
```

### Pipeline Worker Configuration

The pipeline worker runs as a separate FastAPI service on port 8001.

**File Structure:**
```
services/pipeline_worker/
├── worker_server.py      # FastAPI endpoints
├── pipeline_core.py      # Core pipeline logic
├── chunking.py           # Chunk extraction for search
├── jobs.py               # Job runner & progress
├── paths.py              # Matter-scoped storage
├── settings.py           # Configuration
├── logging_utils.py      # Structured logging
└── requirements.txt      # Python dependencies
```

### Pipeline Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/jobs/ingest` | POST | Start document ingestion |
| `/jobs/{id}` | GET | Get job status |
| `/jobs/{id}/logs` | GET | Get job logs |
| `/query` | POST | Query documents |
| `/artifacts` | GET | List artifacts |
| `/artifacts/download` | GET | Download artifact |

### Running Pipeline (First Time)

1. **Upload Documents**: Go to `/app/documents/upload`
2. **Create Matter**: Go to `/app/matters` and create a matter
3. **Assign Documents**: Add documents to the matter
4. **Run Pipeline**: Go to matter → Pipeline tab → "Build Offline Index"
5. **Monitor Progress**: Watch real-time progress and logs
6. **Query**: Go to Search or Q&A to query the indexed documents

---

## 🗄 Database Setup

### Required Extensions

```sql
-- Enable pgvector for semantic search
CREATE EXTENSION IF NOT EXISTS vector;
```

### Key Tables

| Table | Purpose |
|-------|---------|
| `Document` | File metadata and storage |
| `Matter` | Cases and projects |
| `PipelineJob` | Background job tracking |
| `SearchChunk` | Normalized document segments |
| `CitationRecord` | AI-generated citations |
| `SearchQuery` | Query history and analytics |

### pgvector Indexes

```sql
-- Vector similarity search index
CREATE INDEX "search_chunks_embedding_idx" 
ON "search_chunks" USING ivfflat (embedding vector_cosine_ops);

-- Full-text search index
CREATE INDEX "search_chunks_text_vector_idx"
ON "search_chunks" USING GIN (text_vector);
```

---

## 🔐 Environment Variables

### Required Variables

```env
# Database
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/legal_ai?schema=public"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key-change-in-production"

# Pipeline Worker
PIPELINE_WORKER_URL="http://localhost:8001"
```

### AI Provider Keys (Production)

```env
# OpenAI - Required for enrichment and querying
OPENAI_API_KEY="sk-..."

# LlamaCloud - Required for document extraction
LLAMA_CLOUD_API_KEY="..."
```

### Development Mode

```env
# Use mock AI responses (no API keys needed)
AI_MOCK_MODE="true"

# Enable demo data
DEMO_MODE="true"
```

### Full Example (.env)

```env
# ============================================
# DATABASE
# ============================================
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/legal_ai?schema=public"

# ============================================
# NEXTAUTH
# ============================================
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-super-secret-key-here"

# ============================================
# OAUTH (Optional)
# ============================================
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""

# ============================================
# AI PROVIDERS
# ============================================
OPENAI_API_KEY=""
LLAMA_CLOUD_API_KEY=""

# ============================================
# PIPELINE
# ============================================
PIPELINE_WORKER_URL="http://localhost:8001"
AI_MOCK_MODE="true"
MAX_CONCURRENT="4"
LLM_MODEL="gpt-4o-mini"

# ============================================
# APP
# ============================================
DEMO_MODE="true"
APP_NAME="Legal AI"
APP_URL="http://localhost:3000"
```

---

## 💻 Development Guide

### Windows Development

**PowerShell Setup:**
```powershell
# 1. Start database
docker-compose up -d db

# 2. Run migrations
npx prisma migrate dev

# 3. Start pipeline worker (new PowerShell window)
cd services/pipeline_worker
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:AI_MOCK_MODE="true"
uvicorn worker_server:app --reload --port 8001

# 4. Start web app (new PowerShell window)
npm run dev
```

### Project Structure

```
legal-ai/
├── app/                          # Next.js App Router
│   ├── (marketing)/              # Public marketing pages
│   │   ├── page.tsx              # Landing page
│   │   ├── pricing/
│   │   ├── product/
│   │   └── ...
│   ├── (app)/                    # Authenticated app
│   │   └── app/
│   │       ├── page.tsx          # Dashboard
│   │       ├── search/           # Legal search
│   │       ├── citations/        # Citation review
│   │       ├── matters/
│   │       ├── documents/
│   │       └── ...
│   ├── api/                      # API routes
│   │   ├── pipeline/             # Pipeline proxy
│   │   ├── search/               # Search API
│   │   └── citations/            # Citation API
│   └── layout.tsx
├── components/
│   ├── ui/                       # shadcn/ui components
│   ├── marketing/                # Marketing components
│   ├── app/                      # App components
│   └── legal/                    # Legal-specific components
├── lib/
│   ├── search/                   # Search service
│   ├── auth.ts                   # NextAuth config
│   └── prisma.ts                 # Prisma client
├── services/
│   └── pipeline_worker/          # Python pipeline
├── prisma/
│   └── schema.prisma             # Database schema
├── public/                       # Static assets
└── ...
```

### Key Commands

```bash
# Development
npm run dev                 # Start Next.js dev server
npm run build              # Build for production
npm run start              # Start production server

# Database
npx prisma migrate dev     # Create and apply migration
npx prisma migrate deploy  # Apply migrations (production)
npx prisma generate        # Generate Prisma client
npx prisma studio          # Open Prisma Studio
npx prisma db seed         # Seed database

# Linting
npm run lint               # Run ESLint
```

---

## 🚢 Production Deployment

### Docker Deployment

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f app
docker-compose logs -f pipeline_worker

# Stop services
docker-compose down
```

### Environment Variables (Production)

```env
# Production settings
NODE_ENV="production"
AI_MOCK_MODE="false"
DEMO_MODE="false"

# Set actual API keys
OPENAI_API_KEY="sk-..."
LLAMA_CLOUD_API_KEY="..."
```

### Database Migration (Production)

```bash
# Apply migrations
npx prisma migrate deploy

# Verify connection
npx prisma db execute --stdin <<< "SELECT 1"
```

---

## 📚 API Documentation

### Search API

**POST /api/search**

Request:
```json
{
  "query": "limitation of liability",
  "matterId": "...",
  "clauseType": "liability",
  "queryType": "hybrid",
  "topK": 10,
  "mode": "search"
}
```

Response:
```json
{
  "query": "limitation of liability",
  "queryId": "...",
  "results": [
    {
      "chunkId": "...",
      "documentId": "...",
      "documentTitle": "Contract.pdf",
      "page": 12,
      "sectionPath": "2.1 Liability → Limitation",
      "snippet": "The liability of either party...",
      "matchType": "hybrid",
      "score": 0.92,
      "citation": {
        "chunkId": "...",
        "quote": "...",
        "startOffset": 123,
        "endOffset": 245
      }
    }
  ]
}
```

### Pipeline API

**POST /api/pipeline/ingest**

Request:
```json
{
  "orgId": "org-123",
  "matterId": "matter-456",
  "documentIds": ["doc-1", "doc-2"],
  "options": {
    "maxConcurrent": 4,
    "model": "gpt-4o-mini"
  }
}
```

Response:
```json
{
  "jobId": "job-789",
  "status": "PENDING",
  "message": "Pipeline ingest started"
}
```

### Citation API

**PATCH /api/citations**

Request:
```json
{
  "citationId": "cite-123",
  "reviewStatus": "approved",
  "comment": "Verified against source"
}
```

---

## 🔍 Troubleshooting

### Common Issues

**Pipeline Worker Connection Refused**
```
Error: connect ECONNREFUSED 127.0.0.1:8001
```
**Solution**: Ensure pipeline worker is running on port 8001

**Prisma Migration Fails**
```
Error: P3005: The database schema is not empty
```
**Solution**: Run `npx prisma migrate reset` (WARNING: clears data)

**pgvector Extension Missing**
```
Error: type "vector" does not exist
```
**Solution**: Enable extension: `CREATE EXTENSION vector;`

**Module Not Found**
```
Error: Cannot find module '@/components/ui/button'
```
**Solution**: Check tsconfig.json paths or reinstall: `npm install`

### Checklist

- [ ] PostgreSQL running with pgvector extension
- [ ] `.env` file configured correctly
- [ ] Prisma migrations applied
- [ ] Pipeline worker running on port 8001
- [ ] Node.js 20+ installed
- [ ] Python 3.11+ installed with dependencies

---

## 🧪 Smoke Test Checklist

After setup, verify everything works:

**Database:**
- [ ] Can connect to PostgreSQL
- [ ] pgvector extension enabled
- [ ] Tables created (check Prisma Studio)

**Pipeline:**
- [ ] Worker health check returns 200
- [ ] Can upload documents
- [ ] Can start pipeline job
- [ ] Progress updates in real-time
- [ ] Master index generated

**Search:**
- [ ] Can perform keyword search
- [ ] Results include citations
- [ ] Q&A mode works
- [ ] Citation review workflow functional

**UI:**
- [ ] Marketing pages load
- [ ] Can log in
- [ ] Dashboard displays stats
- [ ] Document reader works
- [ ] Responsive on mobile

---

## 📄 License

This project is proprietary software. All rights reserved.

---

## 🆘 Support

For issues or questions:
1. Check the [Troubleshooting](#troubleshooting) section
2. Review [API Documentation](#api-documentation)
3. Check logs: `docker-compose logs -f`

---

**Last Updated**: 2026-02-01  
**Version**: 1.0.0
