<!-- markdownlint-disable -->

# Hardening Report: Burnett01--rsync-deployments/8.0.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Burnett01--rsync-deployments/8.0.5** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): the Docker action's entrypoint script puts workflow-controlled inputs into a string and runs it with sh -c: `sh -c "rsync $INPUT_SWITCHES -e '$RSH' $LOCAL_PATH $DSN:$INPUT_REMOTE_PATH"`. $RSH contains INPUT_RSH and INPUT_REMOTE_PORT, $LOCAL_PATH contains INPUT_PATH, and $DSN contains INPUT_REMOTE_USER and INPUT_REMOTE_HOST. All of these inputs come from the calling workflow, and the second shell reads them as code. A value containing ;, |, &, backticks, $(...) or a single quote (which can break out of the '-e' quoting) runs arbitrary commands inside the container, where the SSH key and agent are available. Fix: build the rsync command as an argument list, with quoted paths, user and host, and call rsync directly without sh -c. If switches must stay a whitespace-separated list, expand only $INPUT_SWITCHES unquoted.

Locations:

- `entrypoint.sh:51`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

entrypoint.sh no longer builds an rsync command string and runs it with `sh -c`. It now calls rsync directly and passes each argument separately: `-e "$RSH"` is one argument, as upstream's single quotes made it, and the local path and the user@host:remote_path destination are each one quoted argument. The values reach the shell through exported environment variables, and the script given to `sh -c` is fixed text, so nothing from the inputs is run as code.

The switches input is split the way upstream's shell split it, honouring quotes, so documented values like `--exclude='.git/'` keep working. The split uses xargs, which reads quotes but never evaluates anything. A separate `xargs -r true` check runs first, so an unmatched quote fails the step instead of silently dropping arguments. Empty or whitespace-only switches skip xargs and run rsync without them.

The script stays POSIX sh, since the image is Alpine with only busybox sh. Nothing was run to test this.

Two behaviour changes:
- The local path is now one quoted argument. A `path:` value with a glob (for example `build/*`) or spaces will no longer be split and expanded as it was upstream.
- If rsync fails, the step still fails, but the exit code comes from xargs (123 for most failures) rather than rsync's own code.

