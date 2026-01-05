# AGENTS.md

This file is for AI coding assistants. It lists practical, agent-specific rules for working in this repo.
For project overview, setup, and workflows, see README.md, CONTRIBUTING.md, and ARCHITECTURE.md.

## Non-negotiables

- Logging: never use `console.log`; use the Logger (stderr) for all output.
- Errors: never swallow errors; log context and rethrow or wrap. MCP tool errors must return `{ isError: true, content: [...] }`.
- Selectors: always use 3+ fallback selectors; prepend new selectors and keep old ones; prefer `data-testid` > `aria-label` > text > class. Add a date comment when updating.
- Fixtures: if selectors or parsing change, re-capture fixtures and run fixture-based tests.
- Testing: no warnings allowed. If you run tests, fix deprecation/unused warnings.
- CHANGELOG: update `[Unreleased]` for user-facing changes (features, fixes, breaking changes, security).
- Git: never commit directly to `main`; do not amend commits unless asked.
- ADRs: do not edit existing ADR content; create a new ADR to supersede.
- Script imports: after moving files, fix relative imports (`scripts/` -> `../src/`, `scripts/debug|test/` -> `../../src/`).
- Scope: implement only what was requested; avoid over-engineering.
- Fragility: warn before implementing high-risk UI automation (modals, generated classes, multi-step flows).

## Where to look

- `README.md` for overview, setup, tools, session behavior, selectors, debug scripts, and test commands.
- `CONTRIBUTING.md` for project-specific workflows, checklists, and testing expectations.
- `ARCHITECTURE.md` for system internals and component relationships.
- `docs/best-practices/` for logging, testing, and TypeScript standards.
- `docs/adr/` for design history (do not edit old ADRs).

## Development Conventions

See `docs/best-practices/LOGGING.md`, `docs/best-practices/TESTING.md`, and `docs/best-practices/TYPESCRIPT.md`.

## Testing Strategy

See `CONTRIBUTING.md#testing-this-project`.

## Debugging Workflow

See `README.md#medium-ui-changes---debugging-selector-issues`.

## Current Selectors

See `README.md#selector-reference-v13`.

## Architecture

See `ARCHITECTURE.md`.
