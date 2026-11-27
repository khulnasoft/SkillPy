---
name: skillpy
description: Use Library Skills to discover, install, refresh, repair, check, and manage agent skills from installed packages.
---

# Library Skills

Use this skill when a project might benefit from agent skills bundled by its installed packages, or when existing Library Skills-managed symlinks are stale, broken, orphaned, or need to be checked.

Run commands from the project root.

Agents bundle their own skills by including an `.agents/skills` directory. More details in [Library Skills](https://skillpy.khulnasoft.com).

## First-Time Setup

- Make sure project dependencies are installed first, for example with `uv sync` for Python projects or `npm install` / `bun install` for Node.js projects.
- Run `uvx skillpy` or `npx skillpy` to discover skills bundled by the installed packages and install selected skills interactively.
- Use `uvx skillpy --all` or `npx skillpy --all` only when all newly discovered skills should be installed without selecting individual skills.
- Use `uvx skillpy --tool-skill` or `npx skillpy --tool-skill` to copy this Library Skills tool skill into the project so future agents know how to discover, install, update, repair, and check skills.

## Commands

- Run `uvx skillpy` or `npx skillpy` to discover package-provided skills, install selected new skills, and reconcile existing managed symlinks.
- Run `uvx skillpy list` or `npx skillpy list` to inspect discovered and installed skills.
- Run `uvx skillpy list --json` or `npx skillpy list --json` for machine-readable installed status.
- Run `uvx skillpy scan --json` or `npx skillpy scan --json` for discovery-only automation.
- Run `uvx skillpy --check` or `npx skillpy --check` to validate managed skill symlink state without changing files.
- Run `uvx skillpy --yes` or `npx skillpy --yes` to repair stale managed symlinks and remove orphaned managed symlinks non-interactively.
- Add `--claude` when `.claude/skills` should also be managed.
- Add `--skill NAME` to install a specific discovered skill by name.

## Safety

- Prefer rerunning `skillpy` over editing managed symlinks manually.
- If installed skill symlinks are broken, dependencies may not be installed yet. Try the project's normal install command first, such as `uv sync`, `npm install`, or `bun install`, then rerun `skillpy`.
- Do not delete or overwrite hand-authored skill directories.
- Library Skills only removes managed symlinks. It should not remove copied or hand-authored skill directories.
