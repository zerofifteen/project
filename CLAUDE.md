# Project Instructions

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
