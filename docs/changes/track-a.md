# Track A — identity and handoff (0.4.0)

## Step 1: session identity and leases

### Added

- Session identity from the harness (`bin/research_identity.py`). Without
  `--session` or `RMEM_SESSION`, rmem derives the session from the conversation:
  `CLAUDE_CODE_SESSION_ID` becomes `claude-<first 8 hex>`, `CODEX_THREAD_ID`
  becomes `codex-<first 8 hex>` (Codex wins when both are set). Claude Code and
  Codex shells forget exported variables between tool calls, so agents can now
  omit `--session` there.
- Every appended event records `harness_session` (the full conversation ID) when
  one is available and `effort` from `CLAUDE_EFFORT` when it is set. Malformed or
  secret-looking values are never recorded.
- `rmem session start [--parent S] [--role R] [--model M] [--effort E]
  [--transcript PATH]` writes a `session_started` event. A role must be one of the
  keys of `roles` in `hub-config.json` when roles are configured; otherwise any
  text is accepted with a warning.
- `rmem session update --model/--effort/--role` writes a `session_updated` event
  for a mid-session model, effort or role change.
- `rmem whoami` (read-only): agent and session and where each came from (flag,
  environment or derived), the harness conversation ID, the recorded role, model,
  effort and parent (or `unknown`), last activity, the fork check and the leases
  this session holds.
- Fork detection: a session is bound to the conversation of its `session_started`
  event (or of its first event with a harness ID). Writes from another
  conversation under that session ID are refused with a message that explains the
  fork and the fix (`rmem session start --parent OLD` under a new or derived
  session). Writes without a harness ID (people, scripts) are not checked.
  `status` shows the same warning at the top.
- Leases. `rmem claim SLUG [--ttl HOURS]` takes a lease that stays live while the
  holder session writes any ledger event within the TTL
  (`leases.default_ttl_hours`, default 12 hours); no renewal events are written.
  The claim event and `claims/SLUG/meta.json` record `lease_ttl_hours`.
- `rmem claim SLUG --wait SECONDS` waits for another session's live lease to be
  released (or to expire, with `--takeover --reason`). It polls only the small
  claim file and releases the hub lock between polls.
- `rmem claim SLUG --takeover --reason TEXT` takes over an expired lease (not while
  the thread has an unfinished run). The event records `takeover`,
  `previous_owner`, `reason`, `previous_last_activity` and
  `previous_lease_expired_at`; the consistency check treats it like a forced claim.
- Resource leases for things outside the hub: `rmem claim --resource NAME` and
  `rmem release --resource NAME`. They live in `claims/@NAME/`, their events carry
  `resource` instead of `thread`, they never collide with a thread of the same
  name, they are part of the claim/ledger consistency check, and `status` lists
  them under "Resource leases".
- `check` warns about sessions with events from more than one conversation and
  notes sessions named like tests (`test-…`, `tmp-…`, `fixture-…`).
- `HANDOFF.md` (shipped by `init`) explains identity, forks, leases, waiting,
  takeover, resource leases and which STATE parts need which lease.

### Changed

- `log --thread`, `run --thread` and `highlight create` no longer need a claim.
  A thread write is refused only while another session holds a live lease on
  that thread; writers without a lease append normally, without claim/release
  pairs. A thread slug with no file and no events is refused as a probable typo.
- `status` shows each owner as `agent / session since TIME · last activity TIME ·
  lease 12h`, and `(expired N h ago; takeover with --takeover --reason)` once the
  lease has expired.
- `check` reports an expired lease as a `warn:` line instead of failing with
  "older than 12h"; claim files that disagree with the ledger still fail.
- Claiming a thread you already hold records a new claim event only when the
  lease had expired or `--ttl` changes it; otherwise nothing is written.
- `--reason` is accepted with `--force` or `--takeover`.
- The block that `rmem link` writes now tells agents to pass `--session` on every
  call or omit it inside Claude Code or Codex, and to run `session start --parent`
  after a fork, instead of "Use a unique RMEM_SESSION".
- AGENTS.md: a thread's row in the STATE thread index is edited under that
  thread's own lease; only the global STATE sections need `project-state`.
- Event lines show `resource=NAME` for resource leases.
