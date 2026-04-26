# localwp-cli-wrapper

`localwp-cli-wrapper` provides the `localwp` shell command for running `php`, `wp`, `composer`, `mysql`, and related commands inside a LocalWP site's generated shell environment without opening the Local GUI shell manually.

It is a small Bash wrapper around Local's generated `ssh-entry` script. The wrapper does not replace LocalWP; it loads the same runtime environment that Local's site shell uses and then runs your command non-interactively.

## Why It Exists

- Reuses Local's generated `ssh-entry` script instead of hardcoding PHP/MySQL versions.
- Loads the same environment variables that make Local's GUI shell work.
- Lets terminal users, scripts, and agents run commands in the correct Local site runtime.
- Supports running commands from the WordPress root or a one-off working directory with `--cwd`.

## Requirements

- Linux shell environment with Bash.
- LocalWP installed with at least one site created.
- A readable Local `ssh-entry` script for the target site.

Typical Linux ssh-entry location:

```bash
$HOME/.config/Local/ssh-entry/<site-id>.sh
```

## Installation

Clone the repository:

```bash
git clone git@github.com:allwelldotdev/localwp-cli-wrapper.git ~/Code/wp/localwp-cli-wrapper
```

Create a directory for user-level executables if needed:

```bash
mkdir -p ~/.local/bin
```

Symlink the wrapper into your PATH:

```bash
ln -sf ~/Code/wp/localwp-cli-wrapper/bin/localwp ~/.local/bin/localwp
```

Ensure `~/.local/bin` is on your PATH. For Bash or Zsh, add this to your shell profile if it is not already present:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Reload your shell:

```bash
exec "$SHELL" -l
```

Confirm installation:

```bash
localwp --help
```

## Usage

Run a command by passing the Local site `ssh-entry` path explicitly:

```bash
localwp --ssh-entry "$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh" wp plugin list
localwp --ssh-entry "$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh" composer --version
localwp --ssh-entry "$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh" php -v
```

Or export the target site once:

```bash
export LOCALWP_SSH_ENTRY="$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh"
localwp wp plugin list
```

Run a command from a directory below the WordPress root:

```bash
LOCALWP_SSH_ENTRY="$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh" \
localwp --cwd wp-content/plugins/job-aggregator composer test
```

Open an interactive shell in the WordPress root:

```bash
localwp --ssh-entry "$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh"
```

Print resolved paths and environment values for debugging:

```bash
localwp --ssh-entry "$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh" --print-root
localwp --ssh-entry "$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh" --print-env
```

## Options

- `--ssh-entry <path>` - Local-generated site shell script to load.
- `--cwd <path>` - Run from this working directory for the invocation. Relative paths are resolved from the Local site's WordPress root.
- `--print-root` - Print the WordPress root parsed from the `ssh-entry` script.
- `--print-env` - Print key environment values after loading the Local runtime.
- `-h`, `--help` - Show command help.

## Notes

- The `ssh-entry` filename may change if Local regenerates site internals.
- Prefer `LOCALWP_SSH_ENTRY` for repeated work in one site.
- Use `--cwd` for plugin-local Composer commands so Composer resolves the correct `composer.json`.
- The wrapper is intended for Debian/Ubuntu Linux for now.
- It is especially useful when system PHP and Local PHP differ.
