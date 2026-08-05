# Customization Guide

## Repository-specific settings

A `codebase-memory-mcp` setup should allow each repository to define:

- Paths that should always be indexed.
- Paths that should be ignored.
- Memory categories that match the team's workflow.
- Retention rules for stale or superseded memories.

## Suggested memory categories

| Category | Use |
| --- | --- |
| Architecture | Durable structure, boundaries, and system responsibilities. |
| Workflow | Repeatable development, release, and review steps. |
| Decisions | Accepted trade-offs and rationale. |
| Risks | Known fragile areas, migration hazards, and security concerns. |
| Glossary | Project-specific names, abbreviations, and domain concepts. |

## Ignore rules

Do not index or store memory from:

- Secret files such as `.env`, private keys, and credentials.
- Generated dependency folders.
- Build outputs and caches.
- Large binary assets unless they have explicit documentation value.

## Prompt customization

Teams can improve retrieval quality by adding prompts that define:

- Preferred citation style.
- Required validation steps before writing a memory.
- Naming conventions for modules and packages.
- When to ask for human review.

## Review cadence

Review customization settings after:

- Major refactors.
- Repository layout changes.
- New compliance or security requirements.
- Repeated retrieval failures or stale-memory incidents.
