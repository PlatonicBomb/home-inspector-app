# MCP Server

Model Context Protocol server handling business logic and integrations.

## Setup

1. Create virtual environment: `python -m venv venv`
2. Activate: `source venv/bin/activate` (macOS/Linux)
3. Install dependencies: `pip install -r requirements.txt`
4. Run server: `python main.py`

## Architecture

Single MCP server with three modules:
- **Contracts**: API schema validation, client generation
- **Content**: Keyword matching, photo metadata processing
- **Integrations**: Weather APIs, recall databases, compliance checks

## Key Features

- Contract-first API development
- Keyword-based defect classification
- State compliance validation
- External service integrations
- Audit logging and telemetry

## Development

Use the `server.code-workspace` file in Windsurf for optimal development experience.
