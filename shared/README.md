# Shared Components

Common code, contracts, and schemas used across all project components.

## Structure

- `contracts/` - API contracts and OpenAPI specifications
- `models/` - Shared data models and types
- `utils/` - Common utility functions
- `schemas/` - JSON schema definitions

## Usage

This directory contains code that is referenced by multiple components:
- Mobile app imports shared models
- MCP server uses shared contracts
- Content packs validate against shared schemas

## Development

Include this directory in all workspace configurations to maintain consistency across components.
