<!-- markdownlint-disable -->

# Hardening Report: Burnett01--rsync-deployments/v8

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Burnett01--rsync-deployments/v8** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

The Docker action's entrypoint script builds a command string from action inputs and runs it with sh -c: `sh -c "rsync $INPUT_SWITCHES -e '$RSH' $LOCAL_PATH $DSN:$INPUT_REMOTE_PATH"`. Several inputs are pasted straight into a string that a shell then parses: switches, rsh, remote_port, path, remote_user, remote_host and remote_path (rsh and remote_port arrive via RSH; path via LOCAL_PATH; remote_user and remote_host via DSN). A value containing `;`, `$(...)`, backticks or a quote that closes the single-quoted -e argument runs arbitrary commands in the container. This breaks rule (b): workflow-controlled data is expanded unquoted and evaluated by a shell. Fix: drop sh -c and call rsync directly with quoted arguments, e.g. `rsync $INPUT_SWITCHES -e "$RSH" "$LOCAL_PATH" "$DSN:$INPUT_REMOTE_PATH"`. If switches is meant to be split on whitespace, keep that expansion unquoted but never re-evaluate it through a shell.

Locations:

- `entrypoint.sh:49`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

entrypoint.sh no longer builds an `sh -c` command string from inputs. The `switches` input is split by xargs, which respects quotes, so documented values like --exclude='.git/' keep working as they did upstream. Nothing in it is evaluated. A pre-check (`xargs -r true`) fails early on an unmatched quote. rsync is exec'd through a fixed `sh -c` script that reads RSH, LOCAL_PATH, DSN and INPUT_REMOTE_PATH from exported environment variables. RSH is passed as a single -e argument, and DSN:remote_path is quoted. LOCAL_PATH is left unquoted as upstream had it, so it still word-splits and globs, but nothing in it is evaluated. The script stays POSIX sh, because the Alpine image has busybox but no bash.

