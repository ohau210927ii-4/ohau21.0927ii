# Architecture

## Purpose

The project documentation assumes a future `codebase-memory-mcp` service that helps agents and developers retain structured knowledge about a repository across analysis sessions.

## Conceptual components

```text
Developer / Agent
       |
       v
MCP client integration
       |
       v
codebase-memory-mcp server
       |
       +--> Repository index
       +--> Memory store
       +--> Retrieval policies
       +--> Maintenance jobs
```

## Responsibilities

### MCP client integration

- Sends repository context and user intent to the MCP server.
- Requests relevant memories before planning or editing.
- Writes validated findings back after analysis.

### Repository index

- Tracks files, symbols, modules, and documentation entry points.
- Prioritizes stable project facts over transient command output.
- Supports incremental refreshes after commits.

### Memory store

- Stores durable facts, decisions, workflows, and caveats.
- Keeps source references so memories can be verified later.
- Avoids storing secrets, credentials, or sensitive local-only data.

### Retrieval policies

- Rank memories by repository path, task type, recency, and confidence.
- Prefer source-backed memories over unsourced summaries.
- Surface conflicts when newer repository state disagrees with older memory.

### Maintenance jobs

- Re-index changed files.
- Detect stale memories.
- Archive obsolete notes after major refactors.

## Design principles

- **Source-backed:** Every durable memory should point to the file, issue, commit, or decision that supports it.
- **Small and composable:** Memories should capture one fact or decision at a time.
- **Reviewable:** Memory updates should be inspectable in pull requests or issue comments.
- **Safe by default:** The system should redact or reject secrets and private runtime data.
