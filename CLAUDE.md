# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

`notify` is a single-file CLI tool (zsh + AppleScript) that wraps terminal commands and sends an email via macOS Mail.app when they finish. No SMTP credentials or external dependencies — uses the already-authenticated Mail.app account.

## Architecture

**One executable file: `notify`**

The script is a zsh shell script that sends email via `osascript` (AppleScript) through Mail.app.

### Script structure (top to bottom)
1. **Constants & helpers** — config paths, duration formatting
2. **`_load_config`** — reads `~/.config/notify/config` for email addresses (just `NOTIFY_TO` and `NOTIFY_FROM`)
3. **Subcommands** — `--setup` (configure email), `--test` (send test email), `--install` (symlink to `/usr/local/bin`)
4. **`_send_email`** — calls `osascript` with AppleScript to compose and send via Mail.app
5. **`_run_and_notify`** — the core: runs `"$@"`, traps INT/TERM, measures duration, sends email in background, returns original exit code
6. **Entry point** — `case` dispatch on first arg

### Config
- `~/.config/notify/config` — just two values: `NOTIFY_TO` and `NOTIFY_FROM` (email addresses)
- No passwords stored anywhere — Mail.app handles authentication

## Testing

No test suite. Verify manually:

```bash
./notify --test                    # sends a test email via Mail.app
./notify sleep 2                   # success notification
./notify false                     # failure notification (exit code 1)
./notify zsh -c "sleep 2 && echo done"   # compound command
```

## Key Design Constraints

- Mail.app must be open and configured with the sender's email account
- `_send_email` runs in a background subshell so the user's shell isn't blocked
- The script must never use `set -e` — command failure is captured, not propagated
- Exit code of the wrapped command must always be preserved as the script's exit code
- Email failures are silenced (`2>/dev/null` in background) so they never interfere with command output
- Signal traps (INT/TERM) allow notification even when user Ctrl-C's a running command
- `$SCRIPT_PATH` is captured at the top level because `$0` inside zsh functions resolves to the function name
