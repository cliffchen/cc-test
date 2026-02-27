# CLAUDE.md — AI Assistant Guide for cc-test

## Repository Overview

This is the `cc-test` repository owned by **cliffchen**. It is currently in its initial setup phase with no application code yet.

## Project Structure

```
cc-test/
├── CLAUDE.md          # This file — guidance for AI assistants
└── .git/              # Git repository metadata
```

As the project grows, update this section to reflect the directory layout and module organization.

## Development Setup

### Prerequisites

- Git

### Getting Started

```sh
git clone <repository-url>
cd cc-test
```

## Git Workflow

### Branch Naming

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- AI-assisted branches: `claude/<description>-<session-id>`

### Commit Messages

- Use clear, descriptive commit messages
- Start with an imperative verb (e.g., "Add", "Fix", "Update", "Remove")
- Keep the subject line under 72 characters
- Add a blank line and body for complex changes

### Pull Requests

- Keep PRs focused on a single concern
- Include a summary of changes and motivation
- Reference related issues when applicable

## Code Conventions

As the codebase develops, document conventions here:

- **Language/framework**: TBD
- **Formatting/linting**: TBD
- **Testing framework**: TBD

## Commands Reference

| Task | Command |
|------|---------|
| Check status | `git status` |
| Run tests | TBD |
| Lint | TBD |
| Build | TBD |

## Key Guidelines for AI Assistants

1. **Read before editing** — Always read a file before modifying it.
2. **Minimal changes** — Only change what is necessary to fulfil the request. Avoid unrelated refactors.
3. **No secrets** — Never commit `.env` files, API keys, credentials, or other sensitive data.
4. **Test your work** — Run tests and linters (when available) before considering a task complete.
5. **Respect existing patterns** — Follow the conventions already established in the codebase.
6. **Commit atomically** — Each commit should represent a single logical change.
