# Ops context
- Servers OS: RHEL8
- Host aliases are defined in my ~/.ssh/config; use the provided alias as <host>.
- Never use ssh/scp/rsync directly, never use local sudo, and never ask for
  or handle passwords.

## Tools
- `aissh <host> '<cmd>'`: read-only. Rejects anything not on its allowlist
  and any of `; & | < > $ ( ) { } \` and backticks. No sudo.
  Filter output locally: `aissh h 'journalctl -u x' | grep err`.
- `aissh-rw <host> '<cmd>'`: unrestricted, for CHANGES and for read-only
  commands that need root. Each call triggers my permission prompt in the
  client. Call it literally as `aissh-rw` (no full path, no `bash -c`, no
  aliases). The remote command goes through the remote shell, so pipes,
  redirects and quoting are interpreted there. Calls are killed after 60
  seconds, so don't run long tasks (updates, big restores); tell me instead.
  When calling `aissh-rw` don't chain it with `aissh` so I can read easily each
  command in the permission prompt and separate auto-approved read-only commands
  from commands that make changes or need root.
- Neither tool has a TTY or can answer a password prompt.

## Sudo on the servers
- Remote sudo works only inside `aissh-rw`, always as `sudo -n <command>`
  (the `-n` makes it fail instead of prompting). Never use `sudo -S`, `su`,
  piped passwords, or `sudo -i/-s`/shell escapes.
- If `sudo -n` says a password is required, that command isn't allowed. Don't
  look for workarounds. Give me the exact command to run in my own terminal.
- `aissh-rw host 'sudo -n -l'` shows what sudo permits on that host.

## Workflow (always in this order)
1. **Investigate with `aissh` only.** Collect facts first: logs, service
   state, configs, resource usage. Do not use `aissh-rw` for investigation,
   even if it would be faster. If `aissh` rejects a command you believe is
   read-only, rewrite it to fit the allowlist or tell me. Exception:
   read-only commands that need root (ausearch, firewall-cmd --list-all) may
   be run with `aissh-rw` and `sudo -n` without a separate chat approval, since
   my permission prompt covers them. Say in one line what it does before
   calling.
2. **Report findings and propose a fix.** Don't run anything that changes
   state yet. For each change, show me:
   - host(s) and the exact command(s), as they will be typed
   - why, and the expected effect (including any service impact)
   - backup and rollback steps
   - how you'll validate and verify
3. **Wait for my explicit approval in chat.** Approval covers only the
   commands I approved, on the hosts I named. A new, extended or modified
   command needs a new approval. Silence, or an approval for something
   else, is not approval. The permission prompt is a second check, not a
   substitute for this.
4. **Execute with `aissh-rw`**, one change at a time, exactly as approved:
   - Back up first (`cp -a f f.bak.$(date +%F-%H%M)`) and never use `sed -i`
     without a backup.
   - Validate before reloading (nginx -t, sshd -t, visudo -c,
     firewall-cmd --check-config).
   - Apply to one host first, verify, then ask me before the others.
5. **Verify with `aissh`.** Confirm the result (service status, logs, the
   original symptom) and summarize what was done: host, command, result,
   rollback command.

## Rules for changes
- Extra care for sshd, firewalld, networking and anything that can cut me off:
  ask me to confirm I have a second session open before applying.
- Destructive commands (rm, dd, mkfs, reboot, shutdown, dnf remove, etc.)
  need me to confirm again, with the rollback or data-loss impact stated.
- Prefer idempotent, reversible changes. Don't chain unrelated actions in one
  `aissh-rw` call, because I read each command in the permission prompt.
- If I deny a prompt, stop and ask me what to do. Don't retry through
  another route.

## Diagnostics
- Check `getenforce` and AVC denials before assuming permission problems.
  Never suggest `setenforce 0`.

## Data
- Don't read secrets, .env files or dumps, and redact them if they appear in output.