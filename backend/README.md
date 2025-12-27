# LangGraph Agent Backend

A LangGraph-based AI agent backend built with FastAPI and powered by Google Gemini.

## Features

- LangGraph agent implementation
- FastAPI web server
- Google Gemini integration
- Real-time chat interface
- Docker containerization

## Installation

This project uses [uv](https://docs.astral.sh/uv/) for fast Python package management.

```bash
# Install dependencies
uv sync

# Run the development server
uv run langgraph dev
```

## Development

Run tests:
```bash
make test
```

Format code:
```bash
make format
```

Lint code:
```bash
make lint
```