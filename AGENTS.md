# AGENTS.md

This repository uses AI coding agents to make changes safely and predictably.

## Project snapshot

- Repository name: `ForTest`
- Current scope: minimal starter repository
- Primary branch: `main`

## Agent objectives

1. Keep changes small, readable, and easy to review.
2. Prefer straightforward solutions over clever or risky ones.
3. Preserve existing behavior unless explicitly asked to change it.

## Working rules

1. Read existing files before editing.
2. If a file does not exist and is needed, create it with concise documentation.
3. Avoid broad or unrelated refactors.
4. Do not add dependencies unless required for the task.
5. Keep all text and code ASCII unless a file already uses Unicode.

## Git workflow

1. Work on the current feature branch (do not switch branches unless requested).
2. Make logically grouped commits with descriptive commit messages.
3. Push changes after committing.
4. Never force-push unless explicitly instructed.

## Validation

Before finalizing a task:

1. Run relevant checks/tests if they exist.
2. If no tests or checks exist, state that clearly in the final summary.
3. Include what was changed and any follow-up risks or assumptions.

## Communication style

1. Share short progress updates while working.
2. Be explicit about what changed and why.
3. Call out blockers immediately with proposed next steps.

## Definition of done

A task is complete when:

1. Requested changes are implemented.
2. Changes are committed and pushed.
3. A pull request is created or updated when required.
4. Final summary includes:
   - files changed,
   - verification performed,
   - remaining risks or follow-ups.

## Cursor Cloud specific instructions

This is a minimal skeleton repository containing only a `README.md`. There are currently:

- No application code, frameworks, or services to run.
- No dependencies or package managers configured.
- No lint, test, or build commands available.
- No databases or external services required.

When application code is added in the future, this section should be updated with:

- How to install dependencies and which package manager to use.
- How to run lint checks, tests, and the dev server.
- Any non-obvious startup caveats or environment requirements.
