# AGENTS.md

Guidance for AI coding agents (Cursor Cloud Agents, Copilot, etc.) working in this repository.

> 中文提示：本文件用于约束/指导自动化编码代理在本仓库中的行为（如何安装依赖、如何运行测试、代码风格、提交规范等）。若后续补齐真实的构建/测试脚本，请同步更新本文件。

## Repository state

This repository is currently minimal (only `README.md` at time of writing). Until real project tooling is added, agents should:

- Treat the repo as **tooling-agnostic**.
- Prefer adding **small, well-documented scaffolding** only when necessary (e.g., a minimal `package.json`, `pyproject.toml`, `Makefile`, etc.).
- Keep changes focused and easy to review.

## Before you start

- **Read** `README.md` first.
- Discover project tooling (if present) by checking common files:
  - JavaScript/TypeScript: `package.json`, `pnpm-lock.yaml`, `yarn.lock`
  - Python: `pyproject.toml`, `requirements.txt`, `poetry.lock`
  - Go: `go.mod`
  - Rust: `Cargo.toml`
  - Java: `pom.xml`, `build.gradle`
- If no tooling exists, do not invent large frameworks. Add the **smallest** reasonable setup that satisfies the task.

## Development workflow (default)

- Create changes in small, reviewable steps.
- Prefer **tests and checks** that can run in CI.
- Update documentation when behavior or usage changes.

### Common commands (fill in once tooling exists)

If/when you add tooling, update this section with the canonical commands:

- **Install**: _(e.g., `npm ci`, `pnpm install`, `pip install -r requirements.txt`)_
- **Format**: _(e.g., `npm run format`, `ruff format .`)_
- **Lint**: _(e.g., `npm run lint`, `ruff check .`)_
- **Test**: _(e.g., `npm test`, `pytest`)_
- **Build**: _(e.g., `npm run build`)_

## Coding standards

- Keep code **readable** and **boring** (simple > clever).
- Prefer pure functions, small modules, and clear naming.
- Avoid introducing new dependencies unless they are clearly justified.
- Add/keep **inline comments** only where they clarify non-obvious decisions.
- Write user-facing text in consistent language (English by default unless the project states otherwise).

## Documentation

- If you add a new command, script, or requirement, document it in `README.md`.
- If you add new files/folders, keep naming conventional and explain purpose if not obvious.

## Security & secrets

- Do **not** commit secrets (tokens, private keys, passwords).
- If you must add configuration examples, use `.example` templates and clearly mark placeholders.

## Git & commits

- Make commits that are:
  - **Small** and **cohesive**
  - With **descriptive messages** (imperative mood)
- Do not rewrite history on shared branches unless explicitly required.

## When uncertain

If the task is underspecified and the repo provides no guidance:

- Implement the **minimum viable** change.
- Add brief documentation explaining assumptions and how to extend.

