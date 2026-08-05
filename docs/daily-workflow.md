# Daily Workflow

## Start of day

1. Pull the latest branch state.
2. Review open roadmap issues for `codebase-memory-mcp`.
3. Read the memory strategy before adding new persistent notes.
4. Identify the smallest useful analysis task for the day.

## During analysis

- Record assumptions explicitly.
- Link each finding to a file path, issue, or commit when possible.
- Separate observed facts from recommendations.
- Prefer incremental documentation updates over large end-of-week summaries.

## Before committing

1. Re-read changed documentation for accuracy and broken links.
2. Run available tests or documentation checks.
3. Confirm that no secrets, local credentials, or private data were added.
4. Commit with a message that describes the user-visible documentation change.

## End of day

Use `README-DAILY.md` to capture:

- Main focus.
- Important findings.
- Decisions made.
- Follow-up tasks that should become issues or checklist items.

## Issue hygiene

Create or update GitHub Issues when a finding requires future work. A useful issue includes:

- Problem statement.
- Expected outcome.
- Suggested implementation steps.
- Validation criteria.
