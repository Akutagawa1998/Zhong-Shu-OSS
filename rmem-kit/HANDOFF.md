# Sessions, leases and handoff

This file explains how rmem knows which conversation wrote an event, how a
session holds a thread or an outside resource for a while, and how work moves
between sessions. [AGENTS.md](AGENTS.md) has the short rules; this file has the
details and the commands.

## Session identity

Every ledger event names an agent label and a session. The session is what
rmem uses for ownership; the agent label (`claude`, `codex`, `human`, or what
you pass with `--agent`) is descriptive and is compared together with the
session. Neither is a password.

rmem finds the session in this order:

1. `--session ID` on the command line (before or after the command name);
2. the environment variable `RMEM_SESSION`;
3. inside Claude Code or Codex, the conversation's own ID:
   `CLAUDE_CODE_SESSION_ID` becomes `claude-<first 8 hex digits>` and
   `CODEX_THREAD_ID` becomes `codex-<first 8 hex digits>`. When both are set
   (Codex started from inside Claude Code), the Codex ID is used.

Claude Code and Codex run every tool call in a new shell, so an exported
`RMEM_SESSION` is lost after the call. In those tools, either pass `--session`
on every call or omit it and let rmem derive the session. Never generate a new
ID per command, and never share one ID between two conversations. Parallel
subagents inside one conversation share its harness ID; give each of them an
explicit `--session` of its own. A conversation that already wrote under an
explicit session before upgrading keeps passing that session: the derived ID is
a different session and does not own the old one's leases.

Every appended event also records `harness_session`, the full conversation ID,
when one is available, and `effort` from `CLAUDE_EFFORT` when that is set.
Values that look malformed or secret are never recorded. The model is not
visible to rmem; record it yourself (below).

### Recording the session

```bash
rmem session start --role writer --model opus --effort high \
    --transcript ~/.claude/projects/PROJECT/CONVERSATION.jsonl
rmem session update --model fable          # after a mid-session model switch
rmem whoami                                # read-only
```

`session start` writes a `session_started` event with the role, model, effort,
parent session and transcript pointer. When `hub-config.json` lists `roles`
(a JSON object whose keys are role names), the role must be one of them;
without configured roles any text is accepted with a warning. `session update`
writes a `session_updated` event; use it whenever the model, effort or role
changes during a conversation, so later readers can attribute each stretch of
work. `whoami` prints the agent and session and where each came from (flag,
environment or derived), the harness conversation ID, the recorded role, model,
effort and parent (or `unknown`), the session's last activity, the fork check
and the leases it holds.

### Forked conversations

A session is bound to the conversation of its `session_started` event, or, if
it never ran `session start`, to the conversation of its first event that
recorded a harness ID. When a different conversation writes under that session
ID (a forked or copied conversation that kept the old `--session`), every write
is refused with a message that says so: claims, logs, runs, notes, highlights
and `session start` itself. `status` shows the same warning at the top.

To continue after a fork, use a new session and link the old one:

```bash
rmem session start --parent claude-034dbdbb   # omit --session to derive this conversation's own ID
```

Writes from processes without a harness ID (people at a terminal, scripts,
cron jobs) are not checked. `rmem check` warns when a session already has events
from more than one conversation (for example after merging another clone), and
notes sessions named like tests (`test-…`, `tmp-…`, `fixture-…`), which belong in
a temporary hub set with `RMEM_HUB`.

## Leases

A claim is a lease: it says that one session is working on a thread (or on an
outside resource) and asks others not to write there for now.

- `rmem claim SLUG [--ttl HOURS]` takes a lease and creates `threads/SLUG.md`
  if it does not exist. The default length is `leases.default_ttl_hours` in
  `hub-config.json` (12 hours). The claim event and `claims/SLUG/meta.json`
  record `lease_ttl_hours`.
- A lease stays live while the time since the holder session's latest ledger
  event, of any kind, is at most its TTL. Writing anything renews it; there are
  no heartbeat or renewal events. Claiming again with a new `--ttl`, or after the
  lease expired, records a new claim event by the same owner.
- `rmem release SLUG` ends it. Release finished work; a lease you no longer
  need blocks others until it expires.

### Writing without a lease

`log --thread T`, `run --thread T` and `highlight create` (thread
`project-state`) need no claim. Each write is checked inside the hub lock and is
refused only while **another** session holds a live lease on that thread. A
writer that holds no lease appends normally, without claim and release events.
Requests (added in a later version) are never refused by a lease. A thread slug
that has no file and no events is refused as a probable typo; create a new
thread with `rmem claim SLUG` (and release it if you need no lease).

### Waiting, taking over and forcing

| Situation | Command |
|---|---|
| another session holds a live lease and you can wait | `rmem claim SLUG --wait SECONDS` |
| the lease expired and its owner is gone | `rmem claim SLUG --takeover --reason TEXT` |
| you can wait for it to be released or to expire, then take it over | `rmem claim SLUG --wait SECONDS --takeover --reason TEXT` |
| the claim is invalid or inconsistent, or the owner confirmed it stopped while the lease is still live | `rmem claim SLUG --force --reason TEXT` (see [CONSISTENCY.md](CONSISTENCY.md)) |

`--wait` releases the hub lock between polls and polls only the small claim
file, not the ledger. It acquires the lease as soon as it is released. If the
lease expires while you wait, it takes it over when you also passed
`--takeover --reason`, and otherwise stops with the holder and its last
activity. On timeout it fails with the same information.

`--takeover` works only on an expired lease, and not while the thread has an
unfinished `rmem run`; check the old owner's jobs first. The claim event records
`takeover`, `previous_owner`, `reason`, `previous_last_activity` and
`previous_lease_expired_at`, and the consistency check treats it like a forced
recovery.

`status` shows each thread's owner as `agent / session since TIME · last
activity TIME · lease 12h`, with `(expired N h ago; takeover with --takeover
--reason)` once the lease has expired. `check` reports an expired lease as a
`warn:` line; claim files that disagree with the ledger still fail.

### Resource leases

Something outside the hub, such as a section of a shared document or an
external guide, can be leased the same way:

```bash
rmem claim --resource alice-guide.s8 --ttl 2 --note "editing section 8"
rmem release --resource alice-guide.s8
```

Resource leases live in `claims/@NAME/` and their events carry `resource`
instead of `thread`, so a resource never collides with a thread of the same
name. They follow the same TTL, `--wait`, `--takeover` and `--force` rules, and
the same claim/ledger consistency check. `status` lists them under "Resource
leases". A lease only coordinates sessions that ask rmem; it cannot stop an
editor or a push that ignores it.

## Shared files

STATE has two parts. Each thread's row in the STATE thread index is edited under
that thread's own lease. Only the global STATE sections (goal, constraints,
settled decisions, open questions), MAP, `findings/`, `records/` and
`highlights/` need the `project-state` lease. This keeps `project-state` from
becoming a queue that every session waits for.
