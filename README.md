# ChangeLens AI

A universal codebase intelligence, dependency-mapping, change-impact analysis, and AI-assisted QA planning tool.

## Why ChangeLens AI

In growing codebases, changing one function, shared helper, or API contract can silently break another module, workflow, or UI component elsewhere. **ChangeLens AI** analyzes repository structure, maps module dependencies, evaluates Git diffs with concrete code evidence, and generates targeted regression QA checklists before changes ship.

## Current Status

- **Stage:** Early development (v1 architecture finalized; core implementation starting)
- **v1 Target Repositories:** JavaScript & TypeScript first (behind an extensible multi-language parser boundary)

## Planned Core Capabilities

- **Safe Repository Ingestion:** Local repository scanning with `.gitignore` support and strict secret/binary exclusions.
- **Structural Code Parsing:** Deterministic extraction of files, functions, classes, components, imports/exports, and routes via Tree-sitter.
- **Grounded Codebase Q&A:** Code-aware chunking and RAG retrieval returning answers backed by verified file paths and line ranges.
- **Dependency Graph:** File and symbol relationship mapping with cycle-safe traversal and interactive graph visualization.
- **Change-Impact Analysis:** Git diff mapping to blast radius and risk analysis, clearly separating confirmed dependencies from inferred risks.
- **AI QA Planning:** Read-only regression scenario and edge-case checklist generation grounded in actual repository evidence.

## Planned Architecture & Stack

- **Core & Backend:** Python, FastAPI, Pydantic, SQLAlchemy
- **Parsing & Graph:** Tree-sitter (JS/TS first), relational adjacency tables + in-memory Python traversal
- **Storage (v1 → Production):** SQLite + local embedded vector store in v1, evolving to PostgreSQL + `pgvector` + Docker
- **AI Layer:** Swappable `LLMClient` and `EmbeddingClient` adapters (cloud APIs first, local models supported later)
- **Frontend:** Next.js (TypeScript), React, Tailwind CSS, React Flow
- **Testing:** `pytest`
