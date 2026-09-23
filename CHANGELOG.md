## [0.3.1] - 2026-09-23

### Fixes and protocol changes
- Check claim files against append-ordered ownership events before ordinary
  mutations; detect ignored claims stranded by Git history changes, missing or
  mismatched owners, and exact claim-event anchor mismatches. Explicit recovery
  records the reason and prior state. A normal release cannot erase an earlier
  unauthorized transition; force recovery cannot bypass a corrupt ledger.
- Resolve historical import source IDs in `show` while separating original and
  ingestion UUIDs. Preserve direct-ID precedence and reject namespace ambiguity;
  catalog source IDs/namespaces to make exact ingestion selection discoverable.
- Verify frozen highlights after independent ledger insertions only when every
  captured event remains byte-identical, unique and in its original relative
  order. Report `history_verification` explicitly; reordering, missing/changed
  events and duplicate UUIDs still fail. Frozen manifests and history stay intact.
- Distribute the consistency helper/protocol to fresh hubs and add isolated
  stash, ownership, initialization, and import lookup regressions.
- Clarify index-first recovery and UTF-8 file byte budgets versus query character
  caps. Budgets require readable summaries and evidence pointers, not compressed
  shorthand. Project-specific gateways and state remain outside the generic kit.
- Add an optional project-neutral metadata index / exact-slice reader with an
  empty index template and fresh-init distribution. It requires explicit roots,
  rejects unindexed/outside/symlink inputs, and never imports active-context state.
  Recommend STATE near 3 KB and threads near 1–3 KB, retaining normal spaces;
  distinguish this reader's refusal from OS-level filesystem isolation.

### Limits
- No live hub is repaired, relocated, or made authoritative by installing this
  release. Cross-clone locking and a durable rollback guard remain unimplemented.

## [0.3.0] - 2026-09-22

### Features
- Add validated structured training/inference/analysis/engineering records through
  `log --record`, stable event UUIDs, and per-hub append sequences distinct from
  optimizer steps. Legacy ledger bytes and original IDs remain unchanged.
- Add bounded metadata-only `catalog` and exact-ID `show`, record-coverage checks,
  and an explicit adoption-cutoff check. Later corrections cannot disappear when
  a query matched an older claim; historical cards cover only their cited events.
- Resolve original evidence pointers through logical roots, device-local root
  overrides, and same-hash snapshots without claiming a file was revalidated.
- Ship a neutral record template, documentation, and disposable integration tests.
  Preserve atomic init/link, existing instructions, and one canonical writable hub.

- Add immutable milestone/version/finding/correction highlights with zoned event
  and capture times, selected text-file copies, manifest/ledger anchors, bounded
  time/text lookup, and superseding links preserved outside filters.
- Restore only into a separate review directory with all copied bytes rechecked.
  Reject ignored/control/secret inputs, symlink/hardlink escapes, binary data,
  oversized snapshots, unanchored copies, and changed historical ledger prefixes.

### Notes & Caveats
- Existing legacy calls remain valid and may lack structured records; coverage is
  reported rather than invented. Schema validation is not scientific acceptance.
- Remote pointers are not backups or current availability. New hub initialization
  imports no project results, active documents, permissions, controllers, or jobs.
- Memory-first routing is a cooperative protocol, not a filesystem read restriction,
  distributed lock, scheduler, or automatic context-reset mechanism.

## [0.2.1] - 2026-09-18

### Features
- Recover the ignored claim directory after a Git clone or bundle restore; keep
  strict validation of missing research memory. Add a clone-recovery regression.
- Deploy a separate pilot project hub with shared workspace entries, selected
  provenance snapshots, original-history indexes and a reviewed recovery bundle.

### Design Rationale
- Git does not preserve empty runtime directories. Restore ephemeral claims
  without copying ownership or silently reconstructing missing research evidence.
- Keep project memory in the pilot project and the reusable kit project-neutral.

### Notes & Caveats
- Validate a disposable restore, not only bundle integrity. Restored copies must
  not become concurrent writable authorities.
- Local CLI handoff and source recovery were tested; live Codex/Claude app sessions,
  remote experiments and automated research were not started by this deployment.

## [0.2.0] - 2026-09-17

### Features
- Package the kit with a skill entry point and explicit project initialization.
- Harden session ownership, file boundaries, run capture, evidence imports, and
  bounded context reads; add isolated regression tests.
- Add the dialogue requirement audit and a separate pilot project migration assessment.

### Design Rationale
- Store durable project memory inside the consuming repository by default; retain
  external hubs for multiple workspaces on the same machine.
- Keep source evidence, scientific interpretation, and operational authorization
  distinct. A memory import must not restart historical automation.

### Notes & Caveats
- This supersedes the unversioned prototype, which has no committed Git baseline.
- Mutating thread commands now require an explicit session identity. Existing
  claims without a session must be inspected and explicitly recovered.
- Locks coordinate a single local filesystem only. Remote clones are not concurrent
  writers. No live research takeover or cross-harness automatic injection was tested.
