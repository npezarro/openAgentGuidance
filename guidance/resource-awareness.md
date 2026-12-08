<!-- Load when: server resource checks -->
# Resource Awareness

Shared infrastructure has limits. Discover them before you hit them; don't memorize numbers that change.

## Principle: Discover, Don't Memorize

Server specs change (VMs get resized, processes get added, disk fills up). Never hardcode thresholds in your mental model. Instead, **check before every heavy operation**.

## Before Heavy Work

Run these checks before starting builds, installs, large file operations, or anything CPU/memory-intensive:

```bash
# Memory: is there enough for a build?
free -m

# Disk: is there room for node_modules, build output, logs?
df -h

# What's already running? How many processes, how much memory?
# (example for PM2; substitute your process manager's equivalent)
pm2 jlist 2>/dev/null | python3 -c "
import sys, json
procs = json.load(sys.stdin)
for p in procs:
    print(f\"{p['name']:20s} {p['pm2_env']['status']:8s} {p['monit']['memory']//1024//1024}MB\")
" 2>/dev/null || pm2 list

# CPU load
uptime
```

If memory is tight (< 500MB free) or disk is low (< 1GB), flag it before proceeding. Don't silently start a build that will OOM-kill something else.

## Output Size Awareness

Large responses create problems downstream:
- Chat notification embeds often truncate (some at ~4,000 characters); anything beyond is lost
- Long posts to a blog or knowledge base become walls of text that nobody reads
- Terminal output floods the user's scrollback

**Keep responses focused.** If you need to output large content (full file listings, extensive logs, audit results), write it to a file and reference the path. Don't dump it into your response.

## Concurrent Job Awareness

On shared infrastructure, you're probably not the only process running:
- **Check before starting resource-intensive work.** Your process manager's list (e.g. `pm2 list`) shows what else is running. If three other agent sessions are active, an `npm install` might push the server over.
- **Check your notification channel** (if you log running jobs there) to see whether other agent sessions are active on the same server.
- **Don't spawn parallel builds** on a constrained VM. Sequential is slower but won't OOM.

## Disk-Heavy Searches on a Production Host

A small production VM has one slow disk shared by every app on it. A filesystem-wide `find /` or `grep -r ~` can saturate it for minutes: CPU sits at ~90% iowait, and an app blocked on a disk read stops accepting connections while its neighbours keep answering. Two unscoped searches running for 10 minutes are enough to push a public app into 20s timeouts. Searching is fine; unbounded searching on a production host is the problem.

1. **Scope the path first.** Most targets have a known home (process manager state lives in its own directory, e.g. `~/.pm2/`; app code in the app's own directory). A scoped search answers in seconds.
2. **If a wide sweep is genuinely needed, cap it and time-box it:**
   ```bash
   sudo systemd-run --scope -q -p IOReadBandwidthMax="/dev/sda 20M" timeout 120 find / -xdev -name <file>
   ```
   Check the device name with `lsblk` first.
3. **Don't reach for `ionice -c3`.** It only works with an I/O scheduler that honours priorities (BFQ/CFQ). Cloud VMs commonly run `none` or `mq-deadline` (`cat /sys/block/<dev>/queue/scheduler`), where idle priority does nothing. The cgroup `io.max` cap above is enforced regardless of scheduler; verify the configured rate with a `dd` read.
4. **Diagnosing a stall:** `vmstat 1 3` (high `wa`, non-zero `b`) plus `ps -eo pid,stat,etime,args | awk '$2 ~ /D/'` lists the processes stuck in or causing disk wait.

## Root-Owned Paths Are Invisible to an Unprivileged `du`

A disk sweep run as a normal user can silently undercount a root-owned subtree (Docker/containerd overlay dirs under `/var/lib/docker`, `/var/lib/containerd`): `du` prints no permission-denied error for most of it, it just reports a much smaller total than reality. This is the same "absence reads as absence of data" trap as a truncated scan. An unprivileged `du -sh /var/lib` can report a few hundred MB while `docker system df` shows over 10GB actually in use (images, build cache, volumes). Before concluding a root-owned path is small, check for `Permission denied` lines on that specific subtree, not just its parent, and cross-check with the owning tool (`docker system df`).

Before attempting any sudo-gated cleanup on an unfamiliar host, check your private context repo for a documented passwordless-sudo pattern for that specific host; it varies between hosts. If `sudo` prompts for a password the automation doesn't have, disk escalation past that point needs either the owner running the cleanup directly or a scoped NOPASSWD sudoers rule for specific commands (`docker image prune`, `journalctl --vacuum`). Don't assume parity across hosts.

## Environment Variable Awareness

Before starting work on any deployed project:
- **Check if env vars are loaded:** `echo $NODE_ENV`, check `.env` exists
- **Understand the build/restart distinction:** Static site generators (Next.js, Vite) bake env vars at build time. Changing `.env` requires a full rebuild, not just a process restart
- **Check `MAX_CONCURRENT_JOBS`** or equivalent throttle settings in the environment before spawning background processes
