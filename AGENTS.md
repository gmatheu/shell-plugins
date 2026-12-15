# Repository Guidelines

## Project Overview

`shell-plugins` is a collection of independent zsh/bash plugin directories (aws, fzf, git, gcloud, ssh-agent, tmux, …). Each directory is sourced into an interactive shell by a plugin manager (the root README documents antigen: `antigen bundle gmatheu/zsh-plugins *plugin-name*`). Plugins add short aliases and helper functions that wrap external CLIs (`gcloud`, `pass`, `tmux`, `docker`, `fzf`, `gum`).

There is no build artifact, package manifest, or runtime dependency of the repo itself. The only tooling is a shellcheck lint driver vendored as the `build/` git submodule.

## Architecture & Data Flow

- **One directory = one plugin = one entry file.** Plugins never source each other; there is no shared library.
- **Entry file naming is not uniform.** The filename depends on the plugin and exists to satisfy different plugin-manager conventions:

  | Pattern | Count | Examples |
  |---|---|---|
  | `init.sh` | 18 | `fzf/init.sh`, `gcloud/init.sh`, `ssh-agent/init.sh` |
  | `init.zsh` | 6 | `git/init.zsh`, `svn/init.zsh`, `profile-secrets/init.zsh` |
  | `<name>.sh` | 5 | `docker/docker.sh`, `dirrc/dirrc.sh`, `notify/notify.sh` |
  | duplicated for two managers | 2 | `vim/init.bash` + `vim/init.zsh`; `explain-shell/zsh-explain-shell.zsh` + `zsh-explain-shell.plugin.zsh` |

  When editing a plugin that has two entry files, change both.

- **Load model is eager.** Sourcing the entry file defines all functions and aliases. Nothing is autoloaded. The exceptions are:
  - Self-removing stub functions in `version-managers/init.sh` and `fzf/init.sh`.
  - `dirrc/dirrc.sh`, which registers `load_dirrc` on zsh's `chpwd_functions`.

- **Flow:** plugin manager sources `<plugin>/<entry>` → the file defines an alias → the alias points to a long function → the function pipes an external CLI through `fzf` → optional `print -s "…"` pushes the command into zsh history.

- **Documentation is generated from source comments.** `create_markdown.sh <plugin-dir> [entry-file]` (entry defaults to `init.sh`) rewrites `<plugin-dir>/README.md` from three things in the entry file:
  - Lines starting with `##` become the title, description, and `Requires:` list.
  - A `  ###` comment placed as the first line inside a function becomes a `## Functions` entry. The comment must be indented two spaces.
  - Lines starting with `alias` become the `## Aliases` section.

  Generated READMEs are committed. The script overwrites the whole file, so do not hand-edit one.

## Key Directories

- `<plugin>/` — 27 plugin directories at the root. Eleven have a README.
- `build/` — git submodule of `caarlos0/shell-ci-build` (`.gitmodules`). It holds the shellcheck driver, its CI templates, and its fixtures. Do not edit it here.
- `build/tests/` — lint fixtures for the submodule. They are not tests for this repo's plugins.

## Development Commands

```sh
# Lint exactly what CI lints (requires shellcheck on PATH; run from repo root)
./build/build.sh
DEBUG=1 ./build/build.sh          # same, with set -x

# CI's installer: Linux writes /usr/bin/shellcheck with sudo (pinned v0.4.5); macOS uses brew.
# Prefer a distro/brew shellcheck instead of running this.
./build/install.sh

# Regenerate a plugin README from its entry-file comments
./create_markdown.sh gcloud            # uses gcloud/init.sh
./create_markdown.sh git git/init.zsh  # non-default entry file
```

- `build/build.sh` lints files from `git ls-tree -r HEAD`. A new or renamed file is **not linted until it is committed**.
- Candidate files are those with mode `1007*` or a dotted name ending in `sh` (`.sh`, `.zsh`, `.bash`).
- Only files whose first line contains the word `sh`, `bash`, or `ksh` are linted. `#!/usr/bin/zsh` files are skipped.
- The first failing file exits 1.
- `create_markdown.sh` calls `gum format` at the end. The README is already written by then, so a missing `gum` only affects the preview.

## Code Conventions & Common Patterns

- **No formatter or style config exists** (no `.editorconfig`, `.shellcheckrc`, shfmt). Indentation is tabs or two spaces, varying by file. Match the file you are editing.
- **Shebangs are unreliable.** Several `#!/bin/sh` or `#!/bin/bash` files use zsh-only features (`print -s`, `bindkey`, `chpwd_functions`) or bashisms (`[[ ]]`, `&>`, `function`). Check the body, not the shebang, and keep the shell target of the file you edit.
- **Long function plus short alias.** Functions carry the descriptive name; a short alias is defined at the bottom of the file in the form `alias name=target` with no spaces around `=`.

  ```sh
  npm-run-scripts-show () {
    ### Find script and show its content
    echo $(_npm-scripts-inline | fzf) | cut -d '|' -f 2
  }

  alias npmss=npm-run-scripts-show
  ```

- **Function naming varies by plugin.** Some use hyphens (`npm-run-scripts`, `gcloud-configs`, `pass-search`); others use underscores (`ssh_agent_create`, `tmux_popup`). Private helpers start with `_` (`_npm-scripts-inline`, `_bkt`, `_verify_gpg_id_env_var`). Follow the plugin's existing style.
- **Document each function in source**, because the README is generated from it. Put a two-space-indented `###` comment on the first line of the function body. Put multi-line `###` comments in sequence, and list dependencies under `## Requires:` in the header:

  ```sh
  ## # tmux plugins
  ##
  ## Several functions to help with tmux integration
  ##
  ## Requires:
  ##    * tmux (and a tmux session)
  ##    * fzf to provide fuzzy search
  ```

- **Environment variables** are uppercase, often prefixed by the plugin, and overridable with a default: `GCLOUD_CMD=${GCLOUD_CMD:-'gcloud'}`, `TMUX_POPUP_SESSION=${TMUX_POPUP_SESSION:-popup}`. `*_HOME` names a root directory; `*_CMD` names an overridable binary.
- **Error handling is ad hoc.** There is no `set -e`. Functions check preconditions inline and return early:

  ```sh
  stat package.json &> /dev/null || { echo "package.json not found" }
  _verify_gpg_id_env_var || return 1
  ```

  User-facing errors are plain `echo`. Follow this; do not introduce logging frameworks.
- **Optional dependencies** are probed at call time with `which`/`type`/`where` redirected to `/dev/null`. Expensive setup goes into a stub that unsets itself and then sources the real tool:

  ```sh
  function nvm(){
    echo "Lazy loading nvm..."
    unset -f nvm
    source "$NVM_DIR/nvm.sh"
    nvm "$@"
  }
  ```

- **Fuzzy picker pipeline.** The dominant interaction is `list | fzf | cut | xargs`:

  ```sh
  gcloud sql instances list | tac | fzf | tr -s ' ' | cut -d ' ' -f 1 | xargs -I{} gcloud sql connect {}
  ```

- **Completions** are registered inline with `compdef` only in `git/init.zsh`. This assumes the plugin manager has already run `compinit`.
- **State** lives in files under `$HOME` (for example `$SSH_AGENT_MUTEX`), not in shell variables.

## Important Files

- `create_markdown.sh` — README generator. See "Architecture & Data Flow".
- `README.md` — hand-maintained root README. It lists plugins and is incomplete. It also has drift to be aware of:
  - The antigen line says `gmatheu/zsh-plugins`; the badge says `gmatheu/shell-plugins`.
  - `git/README.md` is empty scaffolding because the generator was run on the default `init.sh` instead of `init.zsh`.
- `.travis.yml` — the whole CI definition: `install: ./build/install.sh`, `script: ./build/build.sh`, Linux only.
- `.gitmodules` — the `build` submodule. After cloning, run `git submodule update --init`.
- `.gitignore` — contains only `*.zwc*`, zsh compiled-cache files.
- `LICENSE` — LGPL-3.0.

## Runtime/Tooling Preferences

- No Node, Python, or package manager is needed to work on the repo. Plugins are plain shell.
- Plugin runtime dependencies (not needed to edit or lint): `fzf` is the most common. `gum`, `bkt`, `pass`, `xclip`, `jq`-style `json` (used by `npm-scripts` via `npx json`), and `tmux` are used by individual plugins.
- Keep `build/` at its pinned submodule commit. Update it only deliberately, with `git submodule update --remote --merge` followed by a commit of the gitlink.
- `fast-server/init.sh` is Python 2 only and macOS-oriented (`SimpleHTTPServer`, `open`).

## Testing & QA

- **There is no test suite for the plugins.** No bats, shfmt, coverage, or unit-test runner exists. `build/tests/*` belongs to the submodule and is never run by this repo's CI.
- **The only automated check is shellcheck lint** through `./build/build.sh`. CI is Travis, Linux only.
- **Verify changes by hand in a real shell.** Source the entry file and exercise the function or alias:

  ```sh
  zsh -f
  source ./npm-scripts/init.sh
  npmss
  ```

  Run this in an interactive zsh when the function uses `print -s`, `bindkey`, or `compdef`.
- Before committing, run `shellcheck <file>` directly on any file that `build.sh` skips, such as `init.zsh` files. Optionally pass `-s zsh` or `-s bash` to match the real target shell.
- After changing functions, aliases, or `##`/`###` comments in a plugin that has a generated README, regenerate it with `create_markdown.sh` and commit both.
