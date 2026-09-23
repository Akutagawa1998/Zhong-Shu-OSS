# Zhong-Shu development

This repository develops a reusable research memory kit. `rmem-kit/STATE.md`,
`ledger.jsonl`, `MAP.md`, and its empty runtime folders are distribution templates,
not the active state of Zhong-Shu or the pilot project. Keep them project-neutral.

- Put project-specific audits in `reports/`, never in installed templates.
- Exercise mutations only in disposable hubs during tests. Do not link or import
  external research folders while developing the kit unless the user requests it.
- Keep the CLI Python standard-library only and run `python3 -m unittest discover
  -s tests -v` after behavior changes.
- Changing a memory protocol requires updating the CLI, help/examples, regression
  tests, and `CHANGELOG.md` together where applicable.
- This kit does not grant host access or activate a research mode. Preserve target
  project authorization and canonical automation state during any later adoption.

- Keep structured-record schemas, CLI views, and installed documentation aligned.
  Import generic runtime code only; never copy another project's records, source
  indexes, controllers, active manuscripts, or absolute artifact paths into the kit.
- A project adoption uses one canonical writable hub and explicit active-context
  registration. An archived path must resolve to hash-verified original bytes;
  a redirect is navigation, not the original evidence.
- Keep claim files and append-ordered ownership history consistent. Test Git
  stash/restore and explicit recovery only in disposable hubs; never repair a
  consuming project's claims as part of kit development.
- Document index-first recovery after project entry, active context and status:
  metadata index → relevant thread → catalog/show → exact cited evidence.
  Target STATE near 3 KB and threads near 1–3 KB while retaining existing hard
  caps. Keep normal spaces and explain abbreviations; do not compress prose to
  pass a size check. A reader's unindexed-path refusal is not OS isolation.
