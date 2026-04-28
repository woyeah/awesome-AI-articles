# Repository Guidelines

## Project Structure & Module Organization

This repository is currently a clean Git project with no committed source tree. As code is added, keep the layout predictable:

- `src/` for application or library source code.
- `tests/` for integration and end-to-end tests; small unit tests may be colocated with source files as `*.test.*` or `*.spec.*`.
- `assets/` for static files such as images, fixtures, or sample content.
- `docs/` for design notes, architecture decisions, and contributor-facing documentation.

Avoid committing generated output, dependency folders, build artifacts, or local editor state.

## Build, Test, and Development Commands

No build or test toolchain is configured yet. When one is introduced, document the canonical commands here and keep them stable for contributors. Expected examples:

- `npm install`, `bun install`, or equivalent: install project dependencies.
- `npm run dev` or equivalent: start a local development server.
- `npm test` or equivalent: run the test suite.
- `npm run build` or equivalent: create production artifacts.

Until scripts exist, use `git status --short --branch` before and after changes to verify the working tree.

## Coding Style & Naming Conventions

Use UTF-8 without BOM for all text files. Prefer clear, descriptive names over abbreviations. Use language-standard formatting once a stack is chosen, and commit the formatter/linter configuration with the first implementation. Keep modules small and organized by feature or domain rather than by miscellaneous utility buckets.

For automation in this repository, run commands with PowerShell 7 (`pwsh.exe`), not Windows PowerShell 5.1 (`powershell.exe`).

## Testing Guidelines

Add tests with any new behavior. Name tests after the behavior under verification, for example `article-parser.test.ts` or `test_article_parser.py`. Keep fixtures small and place larger shared samples under `tests/fixtures/`. If a change cannot be tested automatically yet, document the manual verification steps in the pull request.

## Commit & Pull Request Guidelines

There is no existing commit history to infer a project convention from. Use concise, imperative commit subjects until a convention is adopted, for example `Add article parser scaffold`. For larger work, prefer Conventional Commits such as `feat: add import pipeline` or `fix: handle empty article bodies`.

Pull requests should include a short summary, rationale for non-obvious decisions, test results, and linked issues when applicable. Include screenshots or recordings for UI changes.

