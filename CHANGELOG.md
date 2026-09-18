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
