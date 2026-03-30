# localwp-wrapper

`localwp-wrapper` is a small shell wrapper for running `php`, `wp`, `composer`, and related commands inside a LocalWP site's generated shell environment without opening the Local GUI shell manually.

## Why it exists
- Reuses Local's generated `ssh-entry` script instead of hardcoding PHP/MySQL versions.
- Loads the same environment variables that make Local's GUI shell work.
- Lets terminal users and agents run non-interactive commands in the correct Local site runtime.

## Usage
```bash
localwp --ssh-entry "$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh" wp plugin list
localwp --ssh-entry "$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh" composer --version
localwp --ssh-entry "$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh" php -v
```

Or export once:
```bash
export LOCALWP_SSH_ENTRY="$HOME/.config/Local/ssh-entry/rYLMOKnKH.sh"
localwp wp plugin list
```

## Notes
- The `ssh-entry` filename may change if Local regenerates site internals.
- The wrapper is intended for Debian/Ubuntu Linux for now.
- It is especially useful when system PHP and Local PHP differ.
