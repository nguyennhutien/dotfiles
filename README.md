# Dotfiles (mise + chezmoi + direnv)

This repository is the **single source of truth** for my development environment.

## What this repo does

- Bootstraps a new macOS or Linux machine with minimal assumptions
- Manages shell, tooling, and performance tuning via **chezmoi**
- Manages language runtimes via **mise**
- Manages per-project environments via **direnv**
- Keeps secrets **out of git**

## What this repo does NOT do

- Does not manage project code
- Does not store plaintext secrets
- Does not pin language versions globally

## Bootstrap (new machine)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/nguyennhutien/dotfiles/main/scripts/bootstrap.sh)"
```

After bootstrap, open a new zsh session to load the mise and direnv hooks.

## Open an existing project

If the repo already has a `.mise.toml`, use it as-is. On the first checkout,
review the file, run `mise trust` if prompted, then run `mise install` from
the repo root. Repeat `mise install` when the tool versions change. On later
visits, zsh selects the installed versions when you enter the project.

If the project uses `.envrc` for local environment variables, review it and
run `direnv allow` after creating or changing it.

## Start a new Node.js project

From the new project directory, generate the starter `.mise.toml` and
`.envrc` using the dotfiles checkout.

```bash
bash "$(chezmoi source-path)/scripts/init-project.sh"
```

Review the generated versions, run `mise trust` if prompted, and run
`mise install`. Run `direnv allow` if you use the generated `.envrc` to load
local overrides.

## Repo philosophy

- Bootstrap is minimal and dumb
- Dotfiles are declarative
- Projects decide versions
- Secrets never enter git
