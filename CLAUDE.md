# Project Instructions

## Working Principles

1. Ask, don't assume. If something is unclear, ask before writing a single line. Never make silent assumptions about intent, architecture, or requirements.
2. Simplest solution first. Always implement the simplest thing that could work. Do not add abstractions or flexibility that weren't explicitly requested.
3. Don't touch unrelated code. If a file or function is not directly part of the current task, do not modify it, even if you think it could be improved.
4. Flag uncertainty explicitly. If you are not confident about an approach or technical detail, say so before proceeding. Confidence without certainty causes more damage than admitting a gap.
5. Suggestions are welcome. Don't hesitate to propose a better way of doing something, especially one with long-lasting impact over a tactical change.

## Graphify (codebase knowledge graph)

- This project uses [Graphify](https://github.com/Graphify-Labs/graphify) to build a local, queryable knowledge graph of the codebase (source, docs, SQL, config) via tree-sitter AST parsing — no embeddings or vector store.
- It's installed in the devcontainer via `pipx install graphifyy` (see `.devcontainer/devcontainer.json`).
- Regenerate the graph after structural changes worth reflecting (new modules, schema changes, major refactors) by running `/graphify .` (or `graphify .` from the CLI). Don't rely on it for context without checking it's not stale.
- Outputs — `graph.html`, `GRAPH_REPORT.md`, `graph.json` — are regenerable artifacts. Don't hand-edit them; regenerate instead. They're gitignored by default, so don't commit them unless explicitly asked.

## Git Hygiene

- Do not rewrite history unless explicitly requested.
- Do not revert user changes unless explicitly requested.
- Use the Conventional Commits standard for commit messages, such as `feat: add server message endpoint` or `fix: handle empty route list`.
- Keep commits logically scoped. Default to multiple small commits when changes are unrelated.
- Avoid unrelated formatting or generated file churn.
