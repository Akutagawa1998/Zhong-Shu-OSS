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
