# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

**Repository**: Claude
**Owner**: XavierCugat
**Status**: Newly initialized project (no application code yet)

This repository is in its initial setup phase. It currently contains only a README.md placeholder. As the project develops, this document should be updated to reflect the evolving codebase structure, conventions, and workflows.

## Repository Structure

```
/
├── README.md        # Project description
└── CLAUDE.md        # AI assistant guidance (this file)
```

## Getting Started

This is a fresh repository. When adding code, follow these conventions:

- Choose a clear directory structure appropriate for the selected tech stack
- Add a `.gitignore` suited to the language/framework in use
- Include a `package.json`, `pyproject.toml`, or equivalent dependency manifest early
- Set up linting and formatting from the start
- Add CI/CD configuration as soon as there are tests to run

## Git Conventions

- **Default branch**: `main`
- **Commit messages**: Use clear, descriptive messages that explain the "why" not just the "what"
- **Branch naming**: Use prefixes like `feature/`, `fix/`, `docs/` for topic branches

## Development Workflow

_To be updated once the tech stack and tooling are established._

Typical commands to document here:
- How to install dependencies
- How to run the project locally
- How to run tests
- How to lint/format code
- How to build for production

## Testing

_No testing framework configured yet._

When tests are added, document:
- Test framework and runner
- How to run the full test suite
- How to run a single test file
- Any test naming conventions

## Code Style

_No linter or formatter configured yet._

When established, document:
- Linter and formatter tools
- Configuration file locations
- Auto-fix commands

## Architecture Notes

_To be documented as the project takes shape._

Key things to capture here as the project grows:
- High-level architecture and module boundaries
- Data flow and key abstractions
- External dependencies and integrations
- Environment variables and configuration

## AI Assistant Guidelines

When working in this repository:

1. **Read before writing** - Always read existing files before proposing changes
2. **Minimal changes** - Only modify what is necessary to complete the task
3. **No over-engineering** - Keep solutions simple; don't add unnecessary abstractions
4. **Update this file** - When adding significant structure, dependencies, or conventions, update CLAUDE.md to keep it current
5. **Respect existing patterns** - Follow conventions already established in the codebase
6. **Security first** - Never commit secrets, credentials, or sensitive data
