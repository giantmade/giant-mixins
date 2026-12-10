# Giant Mixins

Provides commonly used functionality in a neat package to help keep our codebases DRY.

## Installation

To install the standard app with no extras simply run

    $ uv add giant-mixins

However if your project has django-cms installed then you can make use of the full range of mixins in this app. For this, install the package with the extra dependencies,

    $ uv add "giant-mixins[cms]"

You should then add `"mixins"` to the `INSTALLED_APPS` in your settings file.

## Pre-commit Hooks
---

This project uses [prek](https://github.com/j178/prek) (a Rust-based pre-commit framework) to automatically check and format code before commits. The hooks are configured in `.pre-commit-config.yaml`.

### Setup
If you have `uv` installed (recommended) you can install `prek` with:

    $ uv tool install prek

Install the pre-commit hooks locally with:

    $ prek install

This will set up the git pre-commit hook that runs automatically when you commit.

### What Gets Checked

On every commit, the following checks run automatically:
- **ruff-check**: Lints Python code and auto-fixes issues where possible
- **ruff-format**: Formats Python code according to project standards

### Working with Pre-commit

When you run `git commit`, the hooks will:
1. Check all staged Python files for linting issues
2. Automatically format code according to project standards

If files are reformatted, the commit will be aborted and you'll need to:
1. Review the changes made by the formatter
2. Stage the formatted files: `git add`
3. Commit again

### Manual Formatting

To manually run the hooks on every file without committing:

    $ prek run --all-files

Or run Ruff directly:

    $ uv run ruff check --fix
    $ uv run ruff format
