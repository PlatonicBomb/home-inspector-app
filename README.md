# Home Inspector App

A mobile-first inspection application that generates compliant PDF reports for home inspectors nationwide.

## Project Structure

- `mobile/` - Flutter mobile application
- `mcp-server/` - Model Context Protocol server for business logic
- `content-packs/` - JSON-based SOP packs and templates
- `shared/` - Common contracts and schemas
- `docs/` - Project documentation
- `.github/` - CI/CD workflows

## Development Workspaces

Use these Windsurf workspace files for focused development:

- `mobile.code-workspace` - Flutter app development
- `server.code-workspace` - MCP server development  
- `content.code-workspace` - Content pack management

## Quick Start

1. Clone this repository
2. Open the appropriate `.code-workspace` file in Windsurf
3. Follow setup instructions in each component's README

## Architecture

- **Photo-first workflow**: Inspector captures photos with voice/text captions
- **Keyword matching**: Automatic assignment to systems/components
- **Compliance validation**: State-specific SOP enforcement
- **Offline-first**: Works in basements and crawl spaces
- **Professional reports**: Customizable PDF generation

## Timeline

5-week MVP focusing on core functionality:
- Week 1-2: Flutter app + camera + local storage
- Week 3: MCP server + keyword matching
- Week 4: PDF generation + compliance validation
- Week 5: Testing and deployment

## Tech Stack

- **Frontend**: Flutter (Dart)
- **Backend**: Single MCP server (Python/Node.js)
- **Database**: Supabase (PostgreSQL)
- **Storage**: Local SQLite + Supabase sync
- **Reports**: HTML-to-PDF generation
