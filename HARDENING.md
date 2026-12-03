<!-- markdownlint-disable -->

# Hardening Report: Burnett01--rsync-deployments/8.0.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Burnett01--rsync-deployments/8.0.4** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

The Docker action's entrypoint script (Dockerfile ENTRYPOINT ["/entrypoint.sh"]) passes workflow-controlled inputs to a shell through sh -c. Line 51 is: sh -c "rsync $INPUT_SWITCHES -e '$RSH' $LOCAL_PATH $DSN:$INPUT_REMOTE_PATH". This string is built from INPUT_SWITCHES, INPUT_RSH, INPUT_REMOTE_PORT, INPUT_PATH, INPUT_REMOTE_USER, INPUT_REMOTE_HOST and INPUT_REMOTE_PATH, and the second shell parses all of it. Characters like ';', '|', '&', backticks, $(...) or a single quote in any of these inputs therefore run as commands inside the container, which also holds the SSH key. Fix: build the command as an argv list and call rsync directly instead of through sh -c, e.g. rsync $INPUT_SWITCHES -e "$RSH" "$LOCAL_PATH" "$DSN:$INPUT_REMOTE_PATH", with switches split on whitespace on purpose and every other value double-quoted.

Locations:

- `entrypoint.sh:51`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Fixed the script-injection finding in entrypoint.sh. rsync is now called directly instead of through `sh -c`, so no input reaches a second shell. The values from `-e` onwards are each passed double-quoted: `-e "$RSH"`, `"$LOCAL_PATH"` and `"$DSN:$INPUT_REMOTE_PATH"`.

The image is Alpine with only busybox `sh` (no bash), so the script stays POSIX. `INPUT_SWITCHES` is still split respecting quotes, as the old `sh -c` did, so a switch like `--exclude=""` behaves the same. Each switch is re-quoted with single quotes (any `'` inside escaped) and then loaded with `eval "set -- ..."`. This cannot run anything: `;`, `|`, backticks and `$(...)` in a switch are passed to rsync as plain text. A `xargs -r true` check comes first, so an unmatched quote stops the step with an error.

Two behaviour changes from upstream, both because those values are now quoted:
- `path` no longer splits on spaces or expands wildcards. A setting like `path: dist/*` that used to work is now passed to rsync as literal text.
- `remote_path` no longer splits on spaces either.

I followed the finding's advice to quote these. If wildcard support in `path` needs to stay, `$LOCAL_PATH` could be left unquoted: that splits and expands wildcards but runs nothing, so it isn't injectable.

This hasn't been run; the change is untested.

