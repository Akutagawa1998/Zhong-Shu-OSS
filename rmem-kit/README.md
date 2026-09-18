# rmem-kit — one research memory for Claude Code + Codex

Plain files + one stdlib-only Python CLI. No server, no vector DB, nothing tool-specific.

## Setup (≈10 minutes)

```bash
# 1. Put the hub somewhere neutral — NOT inside any one project folder.
mv rmem-kit ~/research/project-hub && cd ~/research/project-hub
git init && git add -A && git commit -m "init hub"
ln -s "$PWD/bin/rmem" ~/.local/bin/rmem      # or add bin/ to PATH in ~/.zshrc

# 2. Link every folder the project lives in (idempotent; appends a delimited block to AGENTS.md,
#    adds `@AGENTS.md` to CLAUDE.md, writes a .rmem pointer file).
rmem link /path/to/project-handoff
rmem link /path/to/other/project/folder

# 3. Let both tools WRITE to the hub from any of those folders.
```

**Codex** — `~/.codex/config.toml`:
```toml
[sandbox_workspace_write]
writable_roots = ["/path/to/research/project-hub"]
```
(or start it with `codex --add-dir ~/research/project-hub`).

**Claude Code** — `~/.claude/settings.json` (or the project's `.claude/settings.json`):
```json
{ "permissions": { "additionalDirectories": ["/path/to/research/project-hub"],
                   "allow": ["Bash(rmem:*)"] } }
```
(or start it with `claude --add-dir ~/research/project-hub`).

Verify the exact key names against each tool's current docs; both tools change quickly.

```bash
# 4. Fill in MAP.md by hand (2 minutes), then run the one-time import: see BOOTSTRAP.md.
# 5. From then on, every session in either tool starts with `rmem status`.
```

## Daily use
| You want to… | Do |
|---|---|
| see where things stand | `rmem status` |
| have Claude plan thread A while Codex executes thread B | each runs `rmem claim <its-slug>`; claims are atomic, so they cannot both get the same one |
| run an experiment without flooding context | `rmem run --id E042 --thread A -- python train.py …` (print `METRIC name=value` lines in your script) |
| record an outcome | `rmem log --id E042 --thread A --status keep --metric acc=0.83 --note "…"` |
| find what was tried | `rmem recent --grep "lora|rank"` |
| hand a thread over to the other tool | `rmem release A` in one, `rmem claim A` in the other |
| keep files from bloating | `rmem check` (caps: STATE 120 lines, thread 80 lines) → consolidation pass |

## Remote servers
The hub is a git repo. On the server: clone it, `export RMEM_HUB=/path/to/clone`, and sync by
push/pull. `ledger.jsonl` is append-only, so concurrent appends on two machines produce a git merge
conflict that is resolved by keeping both sides' lines (add `ledger.jsonl merge=union` to
`.gitattributes` to make that automatic). Claims do not travel between machines until you push —
avoid working the same thread on two machines at once.

## Known limits
- Claims are advisory: they stop a cooperative agent, not a confused one. `git` history is the safety net.
- Codex documents "protected paths in writable roots"; if `rmem sync` cannot commit from inside Codex,
  run it from Claude Code or your own shell.
- Agent detection uses env vars (`CLAUDECODE`, any `CODEX_*`). If it guesses wrong, set `RMEM_AGENT`.
- `rmem run` captures output after the process ends; for multi-hour jobs launch them detached
  (nohup/tmux/slurm) writing to a log file, log `--status running`, and check back with `tail`/`grep`.
