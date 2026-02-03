# Mem0

Mem0 is a memory layer for AI agents, designed to enable personalized AI interactions by retaining user, session, and agent states. It helps AI assistants remember preferences and history, adapting to individual needs over time.

## Project Overview

*   **Core Function**: Provides an intelligent memory layer for LLMs to store and retrieve context (User, Session, Agent).
*   **Architecture**:
    *   **Core Library**: Python-based logic for memory management (`mem0/`).
    *   **API Server**: FastAPI-based REST API (`server/`).
    *   **Client SDK**: TypeScript/JavaScript client (`mem0-ts/`).
    *   **Storage**: Supports various vector stores (Qdrant, Chroma, etc.) and graph databases (Neo4j).

## Tech Stack

*   **Languages**: Python (3.9+), TypeScript.
*   **Python Build/Env**: `hatch` (primary), `poetry` (legacy/lockfile present).
*   **JS/TS Build**: `pnpm`, `tsup`.
*   **Server**: FastAPI, Docker.
*   **Documentation**: MDX-based docs (`docs/`).

## Directory Structure

*   `mem0/`: Core Python library source code.
*   `mem0-ts/`: TypeScript/JavaScript SDK source code.
*   `server/`: REST API server implementation (FastAPI).
*   `docs/`: Documentation files.
*   `cookbooks/`: Jupyter notebooks demonstrating usage patterns.
*   `evaluation/`: Scripts and tools for evaluating memory performance.
*   `tests/`: Python tests (run with `pytest`).

## Getting Started & Development

### Python Core (`mem0/`)

The project uses `hatch` for environment management.

1.  **Install Hatch**: Ensure `hatch` is installed.
2.  **Enter Environment**:
    ```bash
    hatch shell dev_py_3_11  # or dev_py_3_9, dev_py_3_10, dev_py_3_12
    ```
3.  **Run Tests**:
    ```bash
    make test
    ```
    Or for a specific version:
    ```bash
    make test-py-3.11
    ```

### TypeScript SDK (`mem0-ts/`)

1.  **Navigate**: `cd mem0-ts`
2.  **Install**: `pnpm install`
3.  **Build**: `pnpm build`
4.  **Test**: `pnpm test`

### API Server (`server/`)

The server is containerized with Docker.

1.  **Navigate**: `cd server`
2.  **Build Image**:
    ```bash
    make build
    ```
3.  **Run Container**:
    ```bash
    make run_local
    ```
    This runs the server on port 8000.

## Conventions

*   **Pre-commit**: The project uses pre-commit hooks. Run `pre-commit install` to set them up.
*   **Testing**: All code changes must include tests. Use `pytest` for Python and `jest` for TypeScript.
*   **Code Style**: Adheres to `ruff` for Python linting/formatting and `prettier` for TypeScript.
