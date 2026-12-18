<!-- Load when: finding past conversations and prior work -->
# Prior Work Lookup: Where to Search for Past Conversations

When a user says "we did this before" or "our previous work on X", search these sources in order.

## 0. Session Recall Index (fastest for conversational content, if you have one)
If you keep a local full-text or semantic index of past Claude Code sessions, check it first when the prior work was a *conversation* (a decision, a debugging arc, an exact command) rather than a committed file.

Typical usage pattern for such a tool:
```bash
recall "token refresh 401"                          # keyword: error strings, commands, names
recall "static asset drift" --project <repo> --since 2026-06-01
recall --semantic "why did we abandon the local worker bridge"   # meaning-based questions
recall show <session-id>:<line>                     # expand a hit with surrounding context
```
- Scrub index output before pasting it anywhere external; session bodies can contain secrets and personal data.
- Reindex if results look stale. An index only covers the host it was built on; for sessions that ran elsewhere, use sources 1 to 6.

If you have no index, raw session logs live as JSONL under `~/.claude/projects/<project>/`; `grep -rl '<keyword>' ~/.claude/projects --include=*.jsonl` is a crude but effective fallback.

## 1. Git History (fastest, most reliable)
- `git log --all --oneline --grep="<keyword>"` in the relevant repo
- `git log --all --oneline -- <file>` for specific file changes
- Check all branches, including stale and WIP ones
- Check `git stash list` for uncommitted work

## 2. Closeout Reports
- Per-session closeout markdown files in your private context repo (for example `deliverables/closeouts/`)
- Any blog or knowledge base where session summaries are published; search it by keyword
- Closeouts contain detailed summaries of what was done, decisions made, and what is left

## 3. Notification Channel History
If sessions post to a chat channel, search its history through the platform API. Keep the bot token and channel IDs in your private context repo, never inline. Generic pattern for a REST API that returns a message list:
```bash
curl -s -H "Authorization: Bot $BOT_TOKEN" \
  "https://<chat-api>/channels/<CHANNEL_ID>/messages?limit=100" | \
  python3 -c "
import json, sys
msgs = json.load(sys.stdin)
for m in msgs:
    if '<keyword>' in m.get('content','').lower():
        print(f'{m[\"timestamp\"][:16]} | {m[\"content\"][:300]}')
"
```
Paginate backward (for example a `before=<message_id>` parameter) to reach older history.

## 4. GitHub PRs and Issues
```bash
gh search prs "<keyword>" --owner <your-user-or-org> --limit 20
gh search issues "<keyword>" --owner <your-user-or-org> --limit 20
gh search commits "<keyword>" --owner <your-user-or-org> --limit 20
```

## 5. Context/Progress Files
- `context.md` and `progress.md` in each repo: handoff notes between sessions
- Deliverables folders in your private context repo

## 6. Memory
- `~/.claude/projects/<project>/memory/`: the auto-memory system
- Check existing memory files for project context

## 7. Usage Mining: "is this file/rule/tool actually being used?"

Session logs answer *whether a reference file has ever been loaded*, which is the only honest basis for pruning an always-loaded index (a core rules file, `MEMORY.md`, a skill roster). Count real tool invocations, not text matches:

```bash
cd ~/.claude/projects
grep -rhoE '"file_path":"[^"]*guidance/[a-z0-9-]*\.md"' . --include=*.jsonl \
  | grep -oE '[a-z0-9-]*\.md' | sort | uniq -c | sort -rn
```

Two traps, both of which produce a confident wrong answer:

- **The index contaminates its own measurement.** A bare `grep -rl "guidance/foo.md"` matches the SessionStart injection of the file that *lists* `foo.md`, so every entry scores about one hit per session and the data looks uniformly hot. Anchor on `"file_path"` (the Read tool) and check bash reads separately (`cat`/`head`/`sed`/`grep` inside `"command"`), or you are measuring the index, not usage.
- **Read count is confounded by age.** A file added last week cannot have thousands of sessions of history. Check when it was added before reading a low count as "cold".

A zero-read file is not automatically dead weight. Distinguish:
- (a) *superseded*: a skill or CLAUDE.md rule now owns the function, so the pointer is redundant;
- (b) *failed pointer*: the "load when" description never matches real tasks, so fix the description rather than delete the file;
- (c) genuinely cold.

Cross-check against skill references (`grep -rho 'guidance/[a-z0-9-]*\.md' <your-skills-dir>`) before cutting: a file that skills route to is reachable even with no index entry.

Prefer demoting to deleting. If your index is generated, keep a "cold" list that drops a file out of the always-loaded index (so it stops consuming SessionStart context) while leaving it on disk and listed in a full manifest. That is reversible in one line; deletion is not.

## Gaps
- A local recall index captures conversation history verbatim even when a session produced no commit, closeout, or channel post, but only for sessions on the host where it was built, and only as fresh as its last reindex (run it on a cron).
- Sessions that ran only on another machine are not in a local index. A channel that logs turns is the cross-machine backstop, but only for logged turns. For the rest, rely on closeouts, commits, and channel posts.
- Closeouts remain valuable for substantive work: they add human-readable synthesis the raw index lacks, and they cover the cross-machine gap.

## Lessons

### Research full of personal identifiers belongs in your private context repo, not a repo scanned as public
A subagent told to write job, interview, or people research into a repo that can go public will have its commit blocked by the secret-scan pre-commit hook every time, because that content inherently carries what the hook exists to catch: personal emails, social handles, resume header blocks, recruiter and hiring-manager names, applicant-tracking req IDs. The failure surfaces at the worst moment, after the deliverable is written, when `--no-verify` looks like the only fast option.

**How to apply:** When spawning a subagent for this kind of research, name the output path in the private repo (for example `deliverables/<topic>/<YYYY-MM-DD>-<slug>.md`) in the prompt itself. If a file is already stranded in the wrong repo, `git mv` it. Never use `--no-verify` to clear this gate: the gate is correct and the routing is wrong.

### "Like we did for X" means X's actual file set
When a request cites a prior deliverable, `ls` that deliverable's folder and diff your planned output against it before writing. Reproducing only the headings of X's hub document while X shipped eight supporting docs is a silent miss that a fact-check review will not catch.
- Read the verb carefully: "summarized" applied to reading resources means summarize the resources (fetch each, quote the key figures, one take-away line each), never a bare link list.
- Every review pass starts with a completeness diff against the best prior instance, not just verify-and-patch.
- A skill's "typical deliverable set" lags the best prior output until someone writes it back. When you beat the skill's floor, update the skill.

### "Take over my Codex work": search every host's Codex rollouts, then ask for a handoff
A Claude session index does not cover Codex CLI work. Codex rollouts live as JSONL under `~/.codex/sessions/YYYY/MM/DD/` on whichever host ran them, so search each reachable host:
```bash
command grep -rliE '<project>|<site>' ~/.codex/sessions
```
- Automated `codex exec` jobs dominate those folders: print each file's `session_meta` cwd and first user prompt before concluding nothing matches.
- The desktop Codex app may keep no rollouts in that folder at all, and `codex cloud list` covers only cloud tasks.
- If the work ran on a machine with no inbound shell, corroborate which machine from outside signals (sign-in notice emails, VPN or tailnet activity), label that a guess, and offer two handoffs: enable remote login on that machine and authorize the agent's key, or have Codex push the project plus a `HANDOFF.md` (what is done, the failing step, the exact error) to a private repo.
