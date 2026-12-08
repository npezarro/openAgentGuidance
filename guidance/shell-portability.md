<!-- Load when: writing or debugging a shell script that has to run on both Linux and macOS -->
# Shell Portability Across Linux and macOS

Shared scripts often run on Linux/WSL (bash 5) *and* on a Mac, where
`/bin/bash` is still **bash 3.2.57**. Apple froze it at the last GPLv2 release.
A `#!/usr/bin/env bash` script does not get Homebrew's newer bash when a
LaunchAgent, a cron job or a `bash script.sh` call picks up the system one.

A bash-5-only construct does not degrade gracefully on the Mac. The script fails to **parse**,
so nothing in it runs, and that includes the parts that would have reported the failure.

## Check it, do not assume it

The whole test is `bash -n script.sh` under `/bin/bash`, and it costs nothing. Sweep the
directory before shipping:

```sh
for f in scripts/*.sh; do out=$(/bin/bash -n "$f" 2>&1); [ -n "$out" ] && echo "FAIL $f: $out"; done
```

A clean sweep proves nothing until you have seen it fail once. Write the broken
construct into a scratch file and confirm the sweep catches it.

## Known traps

- **A bare `case` pattern inside `$( )` breaks bash 3.2.** Its command-substitution
  parser counts parentheses, so it reads the `)` that closes a case pattern as the one
  that closes the `$(`. The script dies with `syntax error near unexpected token ;;`
  before running anything. bash 5 parses it either way, which is why it ships unnoticed.
  Balance it with the POSIX-legal leading `(`:
  `case "$x" in (*foo*) ...;; esac`. This is valid everywhere and required on the Mac.
- **`readlink -f`, `sed -i`, `date -d` and `stat -c`** are GNU spellings, and the BSD
  userland differs. Use `sed -i.bak` or `python3`, or test for `gsed`/`gdate`.
- **`${var,,}` / `${var^^}`** (case conversion) need bash 4+. Use `tr`.
- **Associative arrays (`declare -A`)** need bash 4+. No 3.2 fallback is worth
  writing, so restructure or use python3.
- **`/proc`** does not exist on darwin. Use `ps`.
- **`timeout N command grep ...` does not skip a shadowed `grep` function. It fails outright.**
  `command` is a shell builtin, not a binary on `$PATH`. `timeout`, `xargs` and `env` exec a program
  instead of interpreting shell syntax, so they find no `command` executable and the call
  exits 127. Piped through `2>/dev/null`, this looks exactly like a clean zero-match sweep. Call
  the real binary by absolute path (`/usr/bin/grep`), and always run a positive control
  before you trust an empty result.

## Related non-portable gotchas

### `python3 - <<PY` reads its program from stdin, so data piped into it is silently ignored
`python3 - <<'PY' ... PY` takes its *program* from stdin. Anything piped into the same
command (`build_patch | python3 - "$file" <<'PY'`) never reaches `sys.stdin.read()` or
`json.load(sys.stdin)` inside the heredoc. The failure looks like success: exit 0, no error,
and the intended write never happens. Fix: pass the data as an argument
(`python3 - "$file" "$patch" <<'PY'`, read through `sys.argv`), or write the program to a temp
file so stdin stays free.

### rclone filters are first-match-wins, and a slashless `--include` matches a basename at any depth
An age-based prune (`rclone delete --min-age 45d --include '*.db.gz'`) will delete a
same-extension file in a subdirectory you did not mean to touch, and it does so silently. A slashless `--include` matches the
basename at any depth (`archive/foo.db.gz` matches `*.db.gz` just as a top-level file does).
rclone evaluates filters in order and the first match wins, so an `--exclude` written *after*
the matching `--include` never runs. Fix: put the directory-scoped `--exclude 'subdir/**'`
*before* the `--include`, and give any directory that needs a different retention window its
own prune call. Recheck this whenever a new file type lands in a directory that an existing
age-based prune already sweeps.

### An inline rclone remote override (`remote,param=X:`) does not do a server-side copy unless you tell it to
`rclone copy` between an override remote (e.g. `drive,root_folder_id=<id>:`) and the base
remote (`drive:`) sends every byte through the local machine. It does not use the provider's
server-side copy. The log says `Copied (new)` where it should say `Copied (server-side copy)`, and a large move
that should run at API speed instead crawls at local bandwidth (an order of magnitude slower
is typical). The cause: rclone treats an inline override as a different config from the plain
remote. It only copies server-side across two distinct configs when `--server-side-across-configs`
is passed or the destination remote has `server_side_across_configs = true` set.
- Pass `--server-side-across-configs`, then run a one-file test and confirm the literal string
  `server-side copy` shows up in a `-v` (INFO-level) log line. Only then trust it for a large transfer.
- To change a long-running job without restarting it, add the key to `rclone.conf` directly
  (new rclone processes read it on launch). Do not use `rclone config update <remote> ...`, which
  writes the key and then starts an interactive OAuth flow that hangs when run non-interactively.
