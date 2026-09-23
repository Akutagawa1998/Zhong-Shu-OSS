# Zhong-Shu

A reusable, file-based research memory kit for Codex, Claude Code, and humans.
It preserves experiment evidence and the next actionable step without repeatedly
loading the project history into a conversation. Structured task records preserve
unique update IDs, append order, training/inference progress, data and recipe
identities, findings, and exact artifact locations; bounded `catalog`/`show` views
retrieve them without scanning the repository. Hash-bound highlights preserve
selected milestone/version evidence and can be restored into a separate review
directory without rolling back live research state. See [record documentation](rmem-kit/RECORDS.md).

Claims are checked against ledger ownership before ordinary writes. Git changes
that leave a claim detached from its history require explicit recovery; see
[claim consistency](rmem-kit/CONSISTENCY.md). Historical imports are discoverable
by their original source ID without replaying an old claim or result.

The reusable package is [`rmem-kit/`](rmem-kit/README.md): a Python standard-library
CLI, a [skill entry point](rmem-kit/SKILL.md), and empty project templates. Project
memory belongs in the project that uses the kit.

```text
Zhong-Shu/                       reusable source repository
  rmem-kit/                     kit + skill + empty templates
  tests/                        isolated CLI regression tests
  reports/                      this audit, not installed into new projects

YourResearchProject/            created later, in the target project
  .rmem                         relative pointer to .research-memory
  AGENTS.md                     existing instructions + managed memory block
  CLAUDE.md                     existing instructions + AGENTS.md import
  .research-memory/             independent kit copy and project memory
  evidence/                     source files, artifacts, and archived logs
```

## Start a new project

Use Python 3.10+ on macOS or Linux, on a local filesystem. From this checkout,
replace `/path/to/ResearchProject` with your existing project directory:

```bash
python3 rmem-kit/bin/rmem init /path/to/ResearchProject/.research-memory --project-name ResearchProject
cd /path/to/ResearchProject/.research-memory
python3 bin/rmem link ..
python3 bin/rmem status
```

`init` copies the reusable kit, never this repository's audit or dialogue. It does
not move your research, start agents, enable automation, or create a Git repository.
Follow the [kit guide](rmem-kit/README.md) for ownership, imports, and verification.
Keep each project's memory separate. Reuse the kit across projects, not its claims,
permissions, job IDs, or conclusions.

## The pilot project evaluation

Read the [requirement and code audit](reports/rmem-audit.md) and the
[pilot project takeover assessment](reports/pilot-readiness.md).
The original kit was not ready for concurrent research. This revision addresses
its reproducible storage, ownership, context-budget, provenance, and portability
defects. A separate [pilot project hub has now been installed](reports/hub-setup-20260918/README.md),
with five shared workspace entries, selected evidence imports, and source indexes.
Original research logs remain in place; existing source instructions are preserved
behind the new shared entries. Complete-history migration and scientific execution
acceptance remain separate from this memory deployment.

## Development

```bash
python3 -m unittest discover -s tests -v
```

There are no runtime dependencies to install. Git is optional for provenance and
commits. This kit does not implement a distributed lock service, a scheduler, or
automatic model-context compaction. It provides bounded reads and a recovery
protocol; scientific conclusions still require evidence review.

After project entry, registered active context and hub status, use metadata index
→ relevant thread → catalog/show → exact cited evidence. The optional
[context reader](rmem-kit/INDEXED_READING.md) refuses unindexed paths through its
own interface; it is not OS isolation. Aim for STATE near 3 KB and threads near
1–3 KB. Keep normal spaces and readable sentences, and put detail behind pointers.
Byte budgets do not ask for compressed prose or unexplained shorthand.
