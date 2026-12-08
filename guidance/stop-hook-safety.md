<!-- Load when: tiered stop hook classification, guard library, Tier 3 recursion prevention -->
# Stop Hook Safety

Stop hooks fire on every Claude CLI session exit. That includes pipe-mode (`-p`) sessions started by autonomous scripts, subagents and other hooks. This makes them useful for enforcement, but it also means they can recurse.

## Tier Classification

Every stop hook belongs to one of three tiers, based on how risky it is.

### Tier 1: Observation (fire-and-forget)
- Covers token tracking, desktop or tray notifications and logging
- Never invokes Claude and never blocks
- Timeout: 5-15s
- Risk: effectively zero
- Examples: a token-usage tracker, a tray notifier

### Tier 2: Verification (can block, no Claude)
- Covers deploy health checks and gates for unpushed code
- Can return `{"decision":"block"}` to keep the session alive
- Never invokes Claude, so it cannot recurse
- Timeout: 15-30s
- Risk: it can delay session exit, but it cannot loop
- Examples:
  - a deploy verifier
  - an unpushed-commits gate
  - a context-docs gate that bounces once when the session's commits add functionality but do not update the project docs
  - an evidence audit that bounces a final message which points to output "shown above" that isn't there, or claims a passing suite without pasting the output
  - a "last action" enforcer that bounces once per turn when an interactive turn ran tools but skipped a required final step. It skips headless runs.

### Tier 3: Claude-invoking (DANGEROUS)
- Covers session scoring, analysis and any other LLM-powered post-processing
- **Can cause infinite recursion** if it isn't guarded properly
- Must use every mandatory safeguard listed below
- Timeout: 60s max for the Claude subprocess
- Must run in the background and never block session exit
- Example: a session scorer

## Mandatory Safeguards for Tier 3 Hooks

Put the first three safeguards in one shared guard library (for example `hooks/lib/stop-hook-guard.sh`) so every hook gets them the same way. Don't re-implement them inline in each hook.

```bash
#!/usr/bin/env bash
source "$(dirname "$0")/lib/stop-hook-guard.sh"
stop_hook_init "my-hook-name" --invokes-claude

# HOOK_INPUT, SESSION_ID, TRANSCRIPT are now available
# All guards have passed if execution reaches here
```

### What the guard library must provide

1. **Env var circuit breaker.** Export `CLAUDE_HOOK_<NAME>=1` before invoking Claude. Check for it on entry and exit if it is set. This stops the hook from firing on sessions it started itself.

2. **Lockfile.** Use a PID-based lockfile in `/tmp/claude-hook-locks/` so two copies of the same hook can't run at once. Clean it up with a trap.

3. **Rate limiter.** Keep a per-hook invocation counter in `/tmp/claude-hook-rates/`. Default: at most 5 invocations per hour. Prune old entries automatically.

### Additional safeguards the hook author must implement

4. **Content fingerprinting.** Grep the conversation for the hook's own prompt signature. This is the fallback for when the env var guard fails, for example when the shell doesn't inherit environment variables.

```bash
CONVERSATION=$(echo "$HOOK_INPUT" | jq -r '.last_assistant_message // empty')
if printf '%s' "$CONVERSATION" | grep -q 'my unique prompt marker'; then
  exit 0
fi
```

5. **Minimum conversation length, unless the reply makes a claim.** Skip trivial sessions such as a quick Q&A or an accidental exit. Don't skip a short reply that still claims something is done or working. A bare claim with no evidence ("done", "fixed", "works", "confirmed") is exactly what a verification-style hook exists to catch, so it is the riskiest reply to skip on length alone. Use a 200-character minimum, but only together with a claim-word check (regex: done, pushed, fixed, verified, confirmed, resolved, deployed, complete(d), working, works, online, live, passing). Lesson: a reply like "OK, relay works", with zero tool calls behind it, was skipped entirely by a length-only check.

6. **Background execution.** Run the Claude call in the background so the hook doesn't block session exit:

```bash
(
  timeout 60 claude -p --dangerously-skip-permissions --no-chrome \
    --model haiku "..." < "$TMPFILE" 2>/dev/null
  rm -f "$TMPFILE"
) &
exit 0
```

7. **Subprocess timeout.** Always wrap `claude -p` in `timeout 60` or similar. A hung Claude session must not run forever.

## Template: Tier 3 Hook

```bash
#!/usr/bin/env bash
source "$(dirname "$0")/lib/stop-hook-guard.sh"
stop_hook_init "my-analysis" --invokes-claude

# Content fingerprint fallback
LAST_MSG=$(echo "$HOOK_INPUT" | jq -r '.last_assistant_message // empty')
if printf '%s' "$LAST_MSG" | grep -q 'MY_UNIQUE_MARKER'; then
  exit 0
fi

# Skip trivial sessions, but never a short reply that still makes a completion/status claim
CLAIM_RE='\b(done|pushed|fixed|verified|confirmed|resolved|deployed|complete|completed|working|works|online|live|passing)\b'
if [ "${#LAST_MSG}" -lt 200 ] && ! printf '%s' "$LAST_MSG" | grep -qiE "$CLAIM_RE"; then
  exit 0
fi

# Prepare input
TMPFILE=$(mktemp /tmp/hook-analysis-XXXXXX.txt)
printf '%s' "$LAST_MSG" | tail -c 5000 > "$TMPFILE"

# Fire and forget
(
  timeout 60 claude -p --dangerously-skip-permissions --no-chrome \
    --model haiku "Analyze this session: ..." < "$TMPFILE" 2>/dev/null
  rm -f "$TMPFILE"
) &

exit 0
```

## Exemption: the /goal Evaluator Hook

`/goal` (Claude Code >= 2.1.139) registers its own Stop hook, scoped to the session and driven by a prompt. After each turn, a small evaluator model checks the goal condition and re-prompts the session if it isn't met yet. The harness manages this hook and it only exists while the goal is active. The tier rules and guard-library requirements above don't apply to it: don't flag it as an unregistered Tier 3 hook, and don't wrap it. It still counts as a Claude-invoking loop for budget purposes, so any runner that wraps a goal must sit behind a usage or budget gate.

## Rules for All Tiers

1. **Always `exit 0` at the end.** A non-zero exit from a stop hook can abort session teardown.
2. **Never retry on failure.** Log the failure and move on.
3. **Timeouts are mandatory.** Set the `timeout` field in settings.json, and also use the `timeout` command (or `curl --max-time`) for subprocesses. Stop hooks run in parallel and the session waits for all of them, so one hung curl or ssh stalls the end of the turn. Don't let the harness timeout be the only limit.
4. **Hook timeouts are in SECONDS.** The per-hook `timeout` field is in seconds, defaults to 600 for command hooks, and isn't enforced on `async: true` hooks. A value like `30000`, written as if it were milliseconds, means about 8.3 hours. Use small integers (5-30).
5. **No interactive prompts.** Stop hooks run without a TTY. Any `read` call or interactive Claude session will hang.
6. **Redact before transmitting.** A hook that sends conversation content anywhere external must strip credentials and tokens first.

## Debugging Hook Issues

Check these in order:
1. Rate log: `cat /tmp/claude-hook-rates/<hook-name>.log`
2. Lock state: `ls -la /tmp/claude-hook-locks/`
3. Env var: `env | grep CLAUDE_HOOK`
4. Token usage: look in your token tracker's log for bursts of sessions starting close together. A burst usually means recursion.

## Adding a New Stop Hook Checklist

Before you add a new Stop hook to settings.json:

- [ ] It is classified as Tier 1, 2 or 3
- [ ] A timeout is set in settings.json (the `"timeout"` field, in seconds)
- [ ] It ends with `exit 0`
- [ ] If Tier 3: it uses the shared guard library with `--invokes-claude`
- [ ] If Tier 3: it has a content fingerprint fallback
- [ ] If Tier 3: it runs Claude in the background with `timeout`
- [ ] If Tier 3: it has a minimum-length check that still catches short replies making claims
- [ ] If Tier 2 (blocking): the block reason is actionable and tells the agent what to fix
- [ ] It has been tested by hand: `echo '{"session_id":"test","transcript_path":""}' | bash hooks/my-hook.sh`
- [ ] Its log file actually gets created when it fires. Check this before you call the hook "enforcement".

## Lessons for Hook and Gate Authors

### A gate can detect correctly and still report the opposite
A hook can compute the right state and branch on it correctly, then print a hardcoded message further down that contradicts it. When a gate reports the wrong category, read the whole path that produces its messages before you debug the detection logic. A common root cause is duplication: several hooks each keep an inline copy of logic that a shared library already provides, and the copies drift apart. Fix it by deleting the copies, not by patching each one.

### Never cache the value that decides whether a gate runs without an expiry
If a gate blocks only in one state (for example, only for public repos), a cache entry that never expires and holds the other state turns the gate off for good, with no warning. Give that cache a TTL. If a lookup fails, fall back to the last known value rather than "unknown", and don't refresh the entry's timestamp. Otherwise one temporary failure marks a stale entry as fresh for another full TTL.

### Distribution is part of the fix
Git hooks are copied into each `.git/hooks`, and `init.templateDir` puts them into every new clone. Editing the source file changes nothing in existing repos. After you edit a hook, reinstall it everywhere it is used, including private repos and the global template. Then confirm by grepping the installed copies for a marker from the new code, not by reading the source.

### Tests for hooks can prove nothing
- Removing directories from `PATH` to simulate a missing binary fails if the binary lives in a directory you kept. Stub the external binary instead.
- Real network calls make the suite flaky. Stub them.
- Confirm that every new assertion fails against the code from before the fix. An assertion that passes on both versions proves nothing.

### Resolve the target repo from the command, not the hook's cwd
A PostToolUse hook that runs `git rev-parse` in its own working directory never sees commands like `cd X && git commit` or `git -C X ...`. The hook's cwd is the directory the session started in, and that is often not a repo. Work out the target from the command itself (any `cd` prefix plus `-C` arguments), and read only fields that the hook event actually provides.
