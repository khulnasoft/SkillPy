# SkillPy

[![npm](https://img.shields.io/npm/v/skillpy)](https://www.npmjs.com/package/skillpy)
[![PyPI](https://img.shields.io/pypi/v/skillpy)](https://pypi.org/project/skillpy/)
[![Python](https://img.shields.io/pypi/pyversions/skillpy)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/khulnasoft/skillpy/blob/main/LICENSE)
[![GitHub](https://img.shields.io/github/stars/khulnasoft/skillpy?style=social)](https://github.com/khulnasoft/skillpy)

**Library Skills for Agents** — scan your project dependencies and install official, always up-to-date agent skills for the libraries you use.

## Installation

In Python, you can install them with:

```bash
uvx skillpy
```

In JavaScript/TypeScript, you can install them with:

```bash
npx skillpy
```

This will scan the dependencies for the current project, find the installed libraries, and show the current skill installation status.

It can install new skills, repair managed symlinks that point to old skill locations, and remove managed symlinks for packages or skills that disappeared.

It will only remove managed symlinks, not hand-authored skill directories.

Then it will ask where to install new skills and add them as symbolic links, so when you update the libraries, the skills are updated too.

The symlinks are relative, so projects with stable repo-local installs can commit them to Git. They may be broken before dependencies are installed, then resolve after setup. On Windows, real symlink checkout can require Developer Mode or elevated permissions; use `--copy` if symlinks are not practical.

By default it selects `.agents/skills`, the agent-neutral target. If the project already has a `.claude/` directory, it selects `.claude/skills` too.

/// tip

If you are using Claude Code, select `.claude/skills` when asked for installation targets, as Claude Code doesn't support the standard `.agents` directory. For non-interactive installs, add the `--claude` CLI option to install the skills in `.claude/skills` too.

///

## Why Library Skills

<abbr title="Large Language Models">LLMs</abbr> are great at helping you code, but are trained on data that existed until a certain point in time, which in the end, is always **old data**.

Additionally, they are trained on a lot of code examples, that in many cases use **old patterns**.

When there are **new features** or changes in the libraries, agents normally don't know about them, don't know how to use them, and insist on using old, deprecated, and sometimes hallucinated patterns.

But library authors can help them, providing **official library *skills*** that are always up to date, included in each new version of the package, in sync with the version of the library installed.

And you can install and use these official **Library Skills for Agents** with one command.

## License

This project is licensed under the terms of the [MIT license](https://github.com/khulnasoft/skillpy/blob/main/LICENSE).
