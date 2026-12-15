# Contributing to BRACODEV IA

Thank you for contributing to **BRACODEV IA** open-source tools and AI agent skills.

## Development Workflow

1. Fork the target repository and create a descriptive branch from `main`.
2. Use **pnpm** as the package manager (`pnpm install`).
3. Keep TypeScript strict, use descriptive variable and function names, and avoid redundant inline comments.
4. Run type checks and tests before pushing (`pnpm typecheck` and `pnpm test`).

## Commit Convention

Use Conventional Commits prefixed with a leading emoji:

* `✨ feat: add new detection rule or capability`
* `🐛 fix: resolve false positive or runtime bug`
* `♻️ refactor: improve internal code structure`
* `📝 docs: update README or usage instructions`
* `✅ test: add or update test cases`
* `🔧 chore: update dependencies or CI configuration`

## Pull Requests

* Keep pull requests focused on a single feature, rule, or bug fix.
* Provide clear before/after examples when modifying static analysis or detection logic.
