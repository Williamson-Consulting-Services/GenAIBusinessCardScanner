# Task: Mise-en-place Migration

## Clear Objective

Migrate the root project's task management from `package.json` scripts to `mise-en-place` by creating a `mise.toml` file, removing the `scripts` section from `package.json`, and establishing `mise.toml` files in sub-repositories for their specific tasks. The root `mise.toml` will focus on global tools and orchestration, delegating sub-repository specific tasks.

## Acceptance Criteria

- A `mise.toml` file exists at the project root with global tools and orchestration tasks.
- `mise.toml` files exist in `data_orchestrator.py/dagster_project` and `validation_tool.ts` with their respective tasks.
- The `scripts` section is removed from `package.json`.
- The `init-python` and `build-dagster` tasks are removed from the root `mise.toml`.
- All original `package.json` scripts (except `test`, `init-python`, and `build-dagster`, which are now handled by sub-repository `mise.toml` files or `install-all`) can be executed successfully via `mise run <task-name>` or `mise run <task-name> -C <path>`.
- Global tasks like `install-all`, `clean-all`, `up`, and `down` function correctly.

## Requirements Traceability

This task supports the overall goal of unifying task management and improving developer experience across the entire project.

## Test Strategy

1. Verify the existence and content of all `mise.toml` files.
2. Verify the removal of the `scripts` section from `package.json`.
3. Verify the removal of `init-python` and `build-dagster` tasks from the root `mise.toml`.
4. Run each migrated root task using `mise run <task-name>` and ensure they execute correctly.
    - `mise run markdown-format`
5. Run global orchestration tasks:
    - `mise install`
    - `mise run install-all`
    - `mise run clean-all`
    - `mise run up`
    - `mise run down`
6. Run sub-repository specific tasks (e.g., `mise run test -C validation_tool.ts`, `mise run install -C data_orchestrator.py/dagster_project`).
