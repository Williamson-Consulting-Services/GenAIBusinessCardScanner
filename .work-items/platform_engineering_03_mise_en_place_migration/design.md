# Design: Mise-en-place Migration

## 1. Objective

To migrate the project's root package manager from `pnpm` (via `package.json` scripts) to `mise-en-place` for unified task management and improved developer experience, extending to sub-repositories.

## 2. Technical Design

The migration involves replacing the `scripts` section in `package.json` with equivalent tasks defined in a new `mise.toml` file at the project root. `mise-en-place` will then be used to execute these tasks. Additionally, `mise.toml` files are introduced in sub-repositories (`data_orchestrator.py/dagster_project` and `validation_tool.ts`) to manage their specific tasks. The root `mise.toml` will define global tools and orchestrate `install-all` and `clean-all` tasks for sub-repositories, delegating sub-repository specific build and initialization tasks to their respective `mise.toml` files. This aligns with the project's goal of consolidating tooling and simplifying the development environment setup.

## 3. Key Changes

### 3.1. API Contracts

N/A

### 3.2. Data Models

N/A

### 3.3. Component Responsibilities

- **`package.json`**: Will no longer contain top-level scripts. It will retain `devDependencies` and `packageManager` information.
- **Root `mise.toml`**: A new file introduced at the project root to define and manage project-level tools and global orchestration tasks (e.g., `install-all`, `clean-all`, `up`, `down`). It will *not* contain sub-repository specific build or initialization tasks.
- **Sub-repository `mise.toml` files**: New files in `data_orchestrator.py/dagster_project` and `validation_tool.ts` to define and manage tasks specific to those sub-projects, including their build and initialization processes.

## 4. Alternatives Considered

- **Keeping `package.json` scripts**: Rejected because it fragments task management across different tools and doesn't align with the goal of a unified development environment.
- **Only root `mise.toml`**: Rejected as it would make sub-repository specific tasks less discoverable and harder to manage independently.

## 5. Out of Scope

- Migration of `pnpm` specific features beyond script execution.
