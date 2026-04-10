# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**literate-tribble** is a freshly initialized repository. As of now it contains only a minimal README. The project language, framework, and purpose have not yet been established.

**Current state:**
- Single branch history (`main`) with one "Initial commit"
- No source code, dependencies, build system, or tests
- Feature branch `claude/add-claude-documentation-c0s7L` exists for adding this documentation

## Repository Structure

```
literate-tribble/
├── README.md        # Project title only — update as the project takes shape
└── CLAUDE.md        # This file
```

As files and directories are added, update the tree above to reflect the actual layout.

## Git Workflow

- **Default branch:** `main`
- **Feature branches:** use descriptive names such as `feat/<short-description>` or `fix/<short-description>`
- **Commit style:** short imperative subject line (≤72 chars), e.g. `Add authentication middleware`
- **Do not force-push** to `main` or any shared branch without explicit user approval
- **Do not open a pull request** unless the user explicitly asks for one

Development branches created by Claude Code follow the pattern `claude/<description>-<id>`.

## Development Conventions (to be defined)

This section should be updated once the project's language and tooling are decided. Until then, follow these defaults:

- Prefer editing existing files over creating new ones
- Do not add files (docs, helpers, abstractions) beyond what the task requires
- Remove dead code rather than commenting it out
- Keep changes focused and minimal — do not refactor surrounding code while fixing a bug

## Testing (to be defined)

No test suite exists yet. When one is added, document here:
- How to run the full test suite
- How to run a single test file
- Required environment variables or setup steps

## Build & Run (to be defined)

No build system exists yet. When one is added, document here:
- Install dependencies
- Start the development server
- Create a production build

## Environment Setup (to be defined)

No environment variables or external services are configured. When they are, list them here (never commit real secrets).

## What AI Assistants Should Know

- **Check this file first** before making assumptions about conventions
- **Read files before editing them** — do not modify code you have not read
- **Do not create speculative files** (extra docs, utility helpers, config stubs) unless explicitly asked
- **Update this file** whenever significant new conventions, tooling, or project structure is established
- **Keep commits small and purposeful** — one logical change per commit
- **Ask before taking irreversible actions** (deleting branches, force-pushing, dropping data)
