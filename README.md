# aissh

A framework for AI agents to work on remote servers via SSH

## How does it work?

`aissh` is used for read-only ssh commands and for investigation. AI should not ask for execution in auto mode.
`aissh-rw` is used for write operations and modifications. AI should always ask for human approval before using this command.

## Quickstart

Prerequisites:

- Configure your `~/.ssh/config` with the hosts you need to connect. Use this repo's [config.example](sshconfig/config.example) as an example (preferably use ssh keypair authentication).
- For commands that need sudo, add them to the server's sudoers file with `NOPASSWD` so the AI agent is able to execute them.

1. Copy `sshconfig/ai_config` to your machine's `~/.ssh/ai_config`
2. Copy `bin/aissh` and `bin/aissh-rw` to your machine's `/usr/local/bin` directory. You might need `sudo` and add the executable permission.
3. Add the permissions in `settings/claude|gemini/settings.json` adapting your `~/.claude/settings.json` file (or `~/.gemini/antigravity-cli/settings.json` for antigravity).
4. Copy the `AGENTS.md` file to your project's infastructure repository, and modify the server OS if needed.
