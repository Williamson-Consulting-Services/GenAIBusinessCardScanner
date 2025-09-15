# Task Step: Update Root mise.toml for Sub-repository Management and Global Tasks

## Clear Objective

Update the root `mise.toml` file to include a `[tools]` section for managing language versions, global tasks for installing and cleaning sub-repositories, and Docker compose commands. Ensure that sub-repository specific tasks like `init-python` and `build-dagster` are removed from the root `mise.toml` as they are now handled by their respective sub-repository `mise.toml` files.

## Acceptance Criteria

- The `mise.toml` file at the project root contains a `[tools]` section specifying `python`, `nodejs`, `pnpm`, and `uv` versions.
- The `mise.toml` file contains `markdown-format`, `install`, `install-all`, `clean`, `clean-all`, `up`, and `down` tasks.
- The `init-python` and `build-dagster` tasks are *not* present in the root `mise.toml`.
- The `install-all` task correctly uses `mise run install -C <path>` for `data_orchestrator.py/dagster_project` and `validation_tool.ts`.
- The `clean-all` task correctly uses `mise run clean -C <path>` for `data_orchestrator.py/dagster_project` and `validation_tool.ts`.
- The `up` and `down` tasks correctly execute `docker compose up -d` and `docker compose down` respectively.

## Requirements Traceability

This task further enhances the unified task management and developer experience by centralizing tool version management and providing convenient commands for sub-repository setup and Docker operations, aligning with the overall `mise-en-place` migration design.

## Test Strategy

1. Verify the content of the updated `mise.toml` file at the root.
2. Run `mise install` to ensure specified tools are installed.
3. Run `mise run install-all` and observe output to confirm it attempts to install dependencies in `data_orchestrator.py/dagster_project` and `validation_tool.ts`.
4. Run `mise run clean-all` and observe output to confirm it attempts to clean sub-repositories.
5. Run `mise run up` and `mise run down` to verify Docker compose commands execute without error.
6. Attempt to run `mise run init-python` and `mise run build-dagster` at the root and confirm they fail (as the tasks should no longer exist at the root).
