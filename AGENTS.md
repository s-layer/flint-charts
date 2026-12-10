# Guidance for AI Agents

This document provides context for AI assistants (like Claude Code) working on this project.

## Project Structure

- **Source**: `src/s_layer_flint_charts/` - All package code
- **Tests**: `tests/` - Pytest test suite with fixtures in conftest.py
- **Build**: uv + pyproject.toml, uv_build backend
- **Python**: >=3.11, strict type checking enabled
- **TypeScript package**: `ts/` holds `@s-layer/flint-charts` (pnpm, TypeScript, Biome, Vitest, Playwright), released apart from the Python package with `ts-vX.Y.Z` tags

## Quality Gates (Mandatory)

All code must pass these checks before committing. We use [prek](https://prek.j178.dev/) — a fast, Rust-based runner for `.pre-commit-config.yaml` hooks:

```bash
prek run --all-files  # Runs the hooks: typecheck, lint, format. Not the tests.
uv run pytest         # The tests, which no prek hook runs
```

Or run individually:
```bash
uv run basedpyright  # Type checking (strict mode)
uv run ruff check    # Linting
uv run ruff format --check  # Format validation
uv run pytest        # Test suite
```

Apply formatting: `uv run ruff format`

### TypeScript gates (`ts/`)

```bash
cd ts
pnpm install
pnpm lint       # Biome lint + format check
pnpm typecheck  # tsc --noEmit
pnpm test       # Vitest
pnpm build      # tsc to dist/
pnpm test:browser  # Playwright: draws real charts in Chromium
```

Apply formatting: `pnpm format`

## Code Conventions

- **Line length**: 100 characters maximum
- **Docstrings**: Multi-line docstrings use D213 format (summary on second line after opening quotes)
- **Type annotations**: Strict mode enabled, avoid `# type: ignore`, prefer pyproject.toml-level exemptions
- **Import sorting**: Automated via ruff isort (I rules)

## Development Workflow

1. Make changes to source code
2. Run quality gates (typecheck, lint, format, test)
3. Commit with conventional commit format: `<type>(<scope>): <message>`
   - Types: feat, fix, docs, chore, test, refactor, perf, style
4. CI runs automatically on push (if GitHub Actions enabled)

## Type Checking Notes

- `reportPrivateUsage = false` in basedpyright config - tests may access private members
- Use `from __future__ import annotations` only when necessary for forward references
- Use `TYPE_CHECKING` blocks to avoid circular imports

## Testing Patterns

- Fixtures in `tests/conftest.py` (centralized)
- Test classes group related behaviors
- Test naming: `test_<specific_behavior>`
- Coverage reported but not enforced (visibility only)

## Package Structure

- Public API defined in `src/s_layer_flint_charts/__init__.py` via `__all__`
- Version managed in pyproject.toml only (no __version__ in __init__.py)
- Type information available (py.typed marker present)

## Build and Release

- Build: `uv build` (creates wheel + sdist)
- Validate: Test installation in isolated venv before publishing
- Release: Push semver tag (v1.2.3) to trigger automated PyPI publish (if GitHub Actions enabled)

## Common Commands

```bash
# Development setup
uv sync --dev

# Run all quality checks (prek runs no tests, so pytest is separate)
prek run --all-files && uv run pytest

# Run quality checks individually
uv run basedpyright && uv run ruff check && uv run ruff format --check && uv run pytest

# Auto-fix formatting and linting
uv run ruff format && uv run ruff check --fix

# Run tests with coverage
uv run pytest --cov=src/s_layer_flint_charts --cov-report=term

# Build package
uv build
```

## Notes for Agents

- Always run quality gates before committing
- Follow conventional commit format for commit messages
- Add new dev dependencies to `[dependency-groups]` dev section in pyproject.toml
- Update __all__ in __init__.py when adding public APIs
- Write tests for new features (prefer TDD when appropriate)

## GitHub Actions lockfile

`.github/workflows/actions.lock` pins every action the workflows use, including the actions those actions use, to an exact commit. After adding a workflow or changing any `uses:` line, run `gh actions-lock --no-interactive` and commit the lockfile with the workflow change, or the "Verify lockfile" check fails. Install the extension with `gh extension install github/gh-actions-lock --pin v0.4.1`. Never edit the lockfile by hand. Dependabot updates it in its own PRs.

The lockfile doesn't cover the reusable workflows claude-review and claude-fix call from another repository (`anentropic/github-reviewbot/...@main`): they run at whatever `main` points to, and changing that ref needs no lockfile update.

## Opening pull requests

When you open a pull request, ask the user whether it needs a review. If they say yes:

1. Mark the PR ready for review, since the review bot skips drafts.
2. Request a review from `anentropic-reviewbot`. Claude then posts inline comments and a summary on the PR.
3. Watch the PR and address the review comments and any CI failures as they come in, until CI is green and no blocking comments are left open.

To get another review after pushing fixes, request one from `anentropic-reviewbot` again.
