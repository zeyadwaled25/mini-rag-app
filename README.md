# Mini RAG App

A lightweight Python project for building a Retrieval-Augmented Generation (RAG) application.

The repository currently provides the initial Python dependencies and project structure.
Application source code and API routes will be added as the implementation is developed.

## Tech Stack

- **Python**
- **FastAPI** - web API framework
- **Uvicorn** - ASGI server
- **python-multipart** - support for multipart form and file uploads

## Prerequisites

- Python 3.10 or newer
- `pip`
- A virtual environment tool such as `venv`

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd mini-rag-app
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Project Status

This is an initial project scaffold. It does not yet contain a FastAPI entry point or RAG implementation.

Planned components include:

- Document ingestion and text extraction
- Text chunking
- Embedding generation
- Vector storage and similarity search
- Context-aware response generation
- FastAPI endpoints for indexing and querying documents

## Development

When the FastAPI application entry point is added, it can normally be started with:

```bash
uvicorn app.main:app --reload
```

Update this section if the application uses a different module or entry point.

## Dependency Files

- `requirements.txt` - runtime Python dependencies
- `.gitignore` - files and directories excluded from source control
- `License` - Apache License 2.0

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes and add or update tests where applicable.
4. Commit and push the branch.
5. Open a pull request.

## License

This project is licensed under the [Apache License 2.0](License).
