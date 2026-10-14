# Backlog

Open work after 0.4.0, in rough priority order. IDs refer to the plan in
[reports/pilot-lessons-20261014/REPORT.md](reports/pilot-lessons-20261014/REPORT.md)
(section 3). Each item needs a design note before code.

## Adoption (needs the user's go-ahead in that project)

- **Upgrade the pilot project hub to 0.4.0.** Run `rmem upgrade --from …` as a dry
  run first. Expected: its `bin/rmem` is a conflict (kit 0.3.1 plus the local
  character-cap change 28deafed, which 0.4.0 now contains), most other kit files
  update cleanly. Then relink the project, decide what to do with the expired
  `internalization-7b` lease, and seed `lessons/` from the collaboration rules that
  now live only in Claude's private memory (about 14 files). This is project work
  under that hub's own protocol, not kit development.

## Not finished from the 0.4.0 plan

- `recent --unread`: a per-session cursor (P0-4).
- Partial records: a minimal record profile whose missing fields are listed as
  gaps, `record fill ID`, and a `status` count of result events without fields
  (P1-9).
- Private agent memories: register their paths in MAP, and let `check` say when a
  private memory changed after the last lesson import (PF-11).
- An explicit `rmem session fork` command; today `session start --parent` and the
  resume lineage cover recovery after a fork (P1-6).
- A machine-readable canonical hub (per device) so `status` can warn when it runs
  on a non-canonical copy outside a linked worktree (P1-4).
- `sync --embedded --per-event` stores a full ledger blob per commit until `git gc`
  packs them; write packed history with `git fast-import` instead (P1-4).
- Regenerate `KIT_HISTORY.json` with the 0.4.0 hashes after tagging (command in
  [UPGRADE.md](rmem-kit/UPGRADE.md)).

## Verification gaps

- The Claude Code hook schema (SessionStart sources, PreCompact, stdin fields) is
  assumed from documentation; confirm it on a real installation before
  recommending `hooks install --claude --write`.
- One full-suite run under Python 3.10 failed once (1 of 7 runs) and did not
  reproduce in 3 reruns; find the timing-sensitive test.
- Python 3.10 was tested with one conda interpreter on Linux; macOS ran no tests.

## P2: governance and long-term structure

- **Storage report and quotas** (P2-1): `rmem gc --report`, size quotas from
  `storage.*`, one event per `rmem run` with argv in `runs/<id>/meta.json`, and a
  rule that `runs/` holds logs only.
- **Instruction hygiene** (P2-2): a single `rmem start` entry card, `check
  --instructions` (duplicated rules, conflicting order, numbers that disagree with
  the code), and docs rendered from configuration.
- **Authority projection** (P2-3): `rmem authority show` with declared fields of an
  external controller, its hash and observation time, plus a small `AUTHORITY.json`
  of standing permissions that cite the user's words.
- **Context reader in the CLI** (P2-4): `rmem index/read/route`, taking over
  The pilot project's `scripts/context_search.py` (including `resolve --sha256`).
- **Device identity** (P2-5): a local `device_id`, `devices.json` aliases, and
  logical roots instead of absolute paths.
- **Artifact registry** (P2-6): `rmem artifact add/refs` so nothing is deleted
  while a ledger event still points to it.
- **Ledger sharding** (P2-7): `ledger.d/<device>/<month>.jsonl` with
  `(device, counter)` sequences, for hubs that several machines write.
