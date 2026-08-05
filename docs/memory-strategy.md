# Memory Strategy

## Goals

The memory layer should help future contributors quickly understand the repository without replacing direct source inspection.

## What to remember

Store information that is stable, useful, and hard to rediscover:

- Architectural boundaries.
- Non-obvious setup or release steps.
- Decisions and their rationale.
- Known risks and migration constraints.
- Glossary terms used throughout the project.

## What not to remember

Avoid storing:

- Secrets, tokens, credentials, or personal data.
- Unverified guesses.
- Temporary command output.
- Facts that are already obvious from a single nearby source file.
- Large copied sections of source or documentation.

## Memory lifecycle

1. **Capture:** Add a concise memory with a source reference.
2. **Validate:** Confirm the memory against repository files or issue discussion.
3. **Retrieve:** Use task intent and path scope to find relevant memories.
4. **Refresh:** Update memories when source files or decisions change.
5. **Retire:** Archive memories that are obsolete or contradicted by current code.

## Quality checklist

Before saving a memory, verify that it is:

- Accurate.
- Source-backed.
- Concise.
- Non-sensitive.
- Useful for future work.

## Conflict handling

When memory conflicts with the current repository state, prefer the repository state and open a follow-up issue to refresh or delete the stale memory.
