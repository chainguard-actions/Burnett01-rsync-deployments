<!-- markdownlint-disable -->

# Hardening Report: Burnett01--rsync-deployments/10.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Burnett01--rsync-deployments/10.0.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): the Docker action's entrypoint script builds one command string from workflow-controlled inputs and runs it through a shell: `sh -c "rsync $INPUT_SWITCHES -e '$RSH' $LOCAL_PATH $DSN:$INPUT_REMOTE_PATH"`. INPUT_SWITCHES, INPUT_PATH, INPUT_REMOTE_USER, INPUT_REMOTE_HOST, INPUT_REMOTE_PATH, INPUT_REMOTE_PORT and INPUT_RSH (inside RSH) are pasted in without quoting or escaping. If any of them contains shell metacharacters (;, |, &, backticks, $(...), or a single quote that closes the '$RSH' quoting), the shell runs them as extra commands inside the container. That container also holds the loaded SSH private key. Fix: drop sh -c and call rsync directly, passing each value as its own quoted argument.

Locations:

- `entrypoint.sh:79`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

entrypoint.sh no longer builds an rsync command string and runs it through `sh -c`. rsync is now called directly through `xargs sh -c` with a fixed script string. Every value reaches it as an environment variable, so nothing in an input is evaluated. Switches are split with xargs, which respects quotes the way the old shell string did. An unmatched quote now fails up front, before rsync runs. RSH is passed to -e as one argument, and the remote target is passed as "$DSN:$INPUT_REMOTE_PATH". LOCAL_PATH is still unquoted, so it splits on spaces and globs as before, but it is never evaluated. The script stays POSIX sh, because the Alpine image has only busybox sh. rsync's own exit code is saved in a temp file and used as the exit code, so callers still see rsync's real exit codes (e.g. 23, 24) rather than xargs's 123/124. Not tested.

