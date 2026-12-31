# Credit Risk Intelligence Copilot

**Status: Blueprint / planned implementation — not yet represented as a completed software project.**

## Problem
Credit-risk analysts spend time locating definitions, reviewing portfolio movements and turning metrics into consistent commentary. This demo explores how a grounded AI assistant could help analysts investigate synthetic portfolio data and retrieve supporting policy documentation.

## Demo objectives
- Ask natural-language questions about a synthetic credit portfolio
- Retrieve policy/metric definitions with citations
- Summarize movements across synthetic LTV, arrears/MIA and exposure bands
- Explain which data points support a generated commentary
- Refuse to invent metrics or answer without evidence

## Proposed stack
Python · FastAPI · PostgreSQL/pgvector · LLM API (provider-swappable) · RAG pipeline · Docker · pytest · tracing/evaluation

## Architecture
1. Synthetic CSV/JSON data and synthetic policy documents
2. Data validation and ingestion
3. SQL metrics layer with deterministic calculations
4. Document retrieval with source metadata
5. Bounded agent that can call read-only query/retrieval tools
6. Citation-backed response and evaluation harness

## Safety boundaries
- Never use employer, customer or confidential production data.
- Do not provide real credit decisions or automate lending actions.
- Keep calculations deterministic and independently testable.
- Treat retrieved documents as untrusted content.
- Add access control and audit logging before any multi-user deployment.

## Milestones
- [ ] Define synthetic schema and sample data
- [ ] Build deterministic metric API
- [ ] Build document ingestion and retrieval
- [ ] Add cited Q&A endpoint
- [ ] Add agent tool selection with allowlist
- [ ] Create 30–50 evaluation cases
- [ ] Add tracing, security tests and Docker setup
- [ ] Record demo and document limitations
