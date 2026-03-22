# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

- **Repository:** `tonyjianchina/jensenclaude_code`
- **Status:** Initialized — content to be added

> Update this section as the project evolves with a description of what the project does, its goals, and target audience.

## Project Structure

```
jensenclaude_code/
├── CLAUDE.md          # This file — AI assistant guidance
└── ...                # Add structure here as the project grows
```

> Update this tree whenever significant directories or files are added.

## Technology Stack

> Document the languages, frameworks, and key libraries used once the stack is decided.

## Development Workflow

### Branching Convention

- Feature branches follow the pattern: `claude/<description>-<session-id>`
- Never push directly to `main` or `master`
- Always develop on the designated feature branch for a task

### Git Commit Style

- Use clear, descriptive commit messages in the imperative mood
- Example: `Add authentication middleware` not `Added auth`
- Reference issue numbers where applicable: `Fix login bug (#42)`

### Typical Development Cycle

1. Check out the feature branch
2. Make changes
3. Run tests (see [Testing](#testing) below)
4. Commit with a descriptive message
5. Push to the feature branch: `git push -u origin <branch-name>`
6. Open a pull request targeting `main`

## Testing

> Document the test runner, how to run tests, and any required environment setup once tests are configured.

```bash
# Example — update with actual commands
npm test
# or
pytest
# or
cargo test
```

## Build & Run

> Document how to build and run the project once source code is added.

```bash
# Example — update with actual commands
npm install && npm start
```

## Code Conventions

> Document language-specific style guides, linter configs, and formatter settings as they are established. Key things to capture:
>
> - Indentation (tabs vs spaces, width)
> - Naming conventions (camelCase, snake_case, etc.)
> - File/module organization patterns
> - Comment style and documentation requirements

## Environment Variables

> List required and optional environment variables, their purpose, and example values.

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| —        | —        | —           | —       |

> Update this table as environment variables are introduced.

## Key Files and Their Purpose

> Once source files exist, document the most important ones here so AI assistants know where to look.

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidance (this file) |

## CI/CD

> Document any continuous integration or deployment pipelines once configured.

## Important Constraints

- Do not commit secrets, API keys, or credentials
- Do not push to `main` directly — always use pull requests
- Keep this `CLAUDE.md` up to date as the project evolves

## Getting Help

- For Claude Code issues: https://github.com/anthropics/claude-code/issues
