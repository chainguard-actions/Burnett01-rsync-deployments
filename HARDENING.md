<!-- markdownlint-disable -->

# Hardening Report: Burnett01--rsync-deployments/v8

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Burnett01--rsync-deployments/v8** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): the Docker action's entrypoint script puts workflow-controlled inputs into a string and runs it with sh -c, so a second shell parses them: `sh -c "rsync $INPUT_SWITCHES -e '$RSH' $LOCAL_PATH $DSN:$INPUT_REMOTE_PATH"`. INPUT_SWITCHES, INPUT_PATH, INPUT_REMOTE_USER, INPUT_REMOTE_HOST, INPUT_REMOTE_PATH, INPUT_REMOTE_PORT and INPUT_RSH (inside $RSH) are pasted in unquoted, or inside single quotes that a value can break out of. Shell metacharacters in any of them (;, |, $(...), backticks, ') will run as commands in the container. Fix: build the command as an argument list instead of a sh -c string. For example, run rsync directly with each value double-quoted ("$LOCAL_PATH" "$DSN:$INPUT_REMOTE_PATH" -e "$RSH"). Split INPUT_SWITCHES deliberately (for example, with set -f and an unquoted word split) rather than through a shell re-parse.

Locations:

- `entrypoint.sh:51`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index d7dceec..d103224 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -46,7 +46,18 @@ LOCAL_PATH="$GITHUB_WORKSPACE/$INPUT_PATH"
 DSN="$INPUT_REMOTE_USER@$INPUT_REMOTE_HOST"
 
 # Deploy.
-sh -c "rsync $INPUT_SWITCHES -e '$RSH' $LOCAL_PATH $DSN:$INPUT_REMOTE_PATH"
+# switches are tokenized quote-aware by xargs (as the former 'sh -c' did, so
+# --exclude='.git/' keeps working) but never evaluated by a shell. The other
+# values are passed as data via the environment, not pasted into a script.
+export RSH LOCAL_PATH DSN INPUT_REMOTE_PATH
+# Fail early on an unmatched quote in switches.
+printf '%s' "$INPUT_SWITCHES" | xargs -r true >/dev/null
+# shellcheck disable=SC2016
+printf '%s' "$INPUT_SWITCHES" | xargs sh -c '
+    # LOCAL_PATH is left unquoted as upstream had it (word split/glob only, no evaluation).
+    # shellcheck disable=SC2086
+    exec rsync "$@" -e "$RSH" $LOCAL_PATH "$DSN:$INPUT_REMOTE_PATH"
+' sh
 
 # Clean up.
 source agent-stop "$GITHUB_ACTION"

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

I fixed the script injection in entrypoint.sh by putting the previous harden's patch back. I haven't run the action or its tests to check it.

The old line built one string from the inputs and ran it with `sh -c`, so a second shell parsed the values. Now xargs splits INPUT_SWITCHES into separate arguments. It honours quotes, as the old shell did, so `--exclude='.git/'` still works, but nothing in the value is run as a command. A separate `xargs -r true` check runs first and stops the step if the switches contain an unmatched quote.

RSH, LOCAL_PATH, DSN and INPUT_REMOTE_PATH are now passed to rsync through environment variables instead of being pasted into the command string. RSH (which carries INPUT_RSH) and the remote target are double-quoted, so each reaches rsync as one argument.

Two behaviour notes:
- LOCAL_PATH is still unquoted, as upstream had it, so a local path with spaces or wildcards splits and expands into several paths the same way. Nothing in it is run as a command.
- The remote target is now always one argument. Before, a remote path with spaces was split into several.

The script stays POSIX sh (`#!/bin/sh`, no bash-only syntax).

