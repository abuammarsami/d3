# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Breaking
- **Drift now fails the docs check by default** (`drift: error` in the default vocabulary;
  [ADR-0003](docs/architecture/decisions/adr-0003-drift-fails-by-default.md)). Repos whose
  `docs/README.md` already sets `drift: warn` are unaffected. Migration: fix the drift the check
  reports, or keep the old behaviour with `drift: warn` in the vocabulary, `--warn-drift` on the
  command line, or `warn-only: true` on the drift Action. Suggested release: 3.0.0.

### Added
- `abuammarsami/d3/drift`: a GitHub Action that runs only the citation drift check, so a repo can
  use it without the rest of D³. Inputs: `changed` (a base revision), `warn-only` and `setup-node`.
  It fails on drift unless `warn-only: true`.
- `check.mjs --warn-drift`: report drift as warnings for one run.
- Both Actions take `setup-node: false` to keep the job's own Node instead of switching to Node 26.
- `/d3:init --light` (`scaffold.mjs --light`): sets up only the core, which is `docs/README.md`, the
  decision and business-rule folders, `AGENTS.md` and `CLAUDE.md`, the docs check and its workflow
  (19 files, 13 of them the check itself). The full set stays the default and is unchanged. Running
  init again without `--light` adds the rest and never rewrites a file.

### Fixed
- `check.mjs` refuses an unknown option (`--stirct`), an unknown check in `--only` and an option
  with no value (exit 2). Before, a typo ran a weaker check and passed.
- `check.mjs --changed` refuses a value that starts with `-`; git would have read it as an option
  (`--output=<file>` wrote a file).
- `cites` (used by `/d3:prime --diff` and `/d3:review`) matches whole paths: `src/a.js` no longer
  matches a doc that names `src/a.json` or `lib/src/a.js`.
- CI pins `mermaid` and `jsdom` to exact versions (13.0.0 and 31.3.0, the latest stable releases) for the full Mermaid parse, so a new release cannot change the result without a commit.

### Changed
- Everything pinned is on its latest stable release. The workflow `/d3:init` writes into a new repo
  (`templates/repo/docs-check.yml`) and the composite action now use `actions/checkout@v7`,
  `actions/setup-node@v7` and Node 26, the current LTS line; they were on `v4`, `v4` and Node 22.
  This repo's own CI uses the same, tests the linter on Node 18 (the floor it still supports) and
  26, and runs the full Mermaid parse with `mermaid@13` and `jsdom@31` (were 11 and 26). A repo that
  already has D³ keeps its old workflow until it is updated by hand or `/d3:init` is run again.
- README film links point at the 2.1.0 release. "The line nobody touches" there is a new cut in which
  the narrator reads the support message aloud.

## [2.1.0] - 2026-11-11

### Added
- `docs/guides/document-types.md`: a plain-language guide to the document types (ADR, PRD, plan,
  runbook, incident review, audit and the rest) and the question each one answers, linked from the
  README. `/d3:init` now creates a copy at `docs/guides/document-types.md` in a new repo, listed in
  the guides index.

### Changed
- README restructured in the order the most-used plugin READMEs follow: the pitch, install and the
  first three commands, a real run, how it works, what's inside (each skill linked), then reference.
  New sections: updating and uninstalling, when something goes wrong, and an FAQ entry on reasons
  that live in tickets, chat or someone's head. The film link now points at "The line nobody
  touches", with links to two more short films.

### Fixed
- The plugin icon was a 16-bit, 3.5 MB PNG that `claude plugin validate` rejected (`ICON_INVALID`);
  it is now a standard 8-bit 512 px PNG.

### Security
- `docs-check` skips symlinks: a pull request could commit one pointing outside the checkout (a CI
  runner's files) and the linter would read it and echo its lines into the CI log. `lock` refuses to
  read or write `docs/.d3/citations.lock` through a symlink.

## [2.0.0] - 2026-11-09

D³ grows from a doc-filing skill into a loop — init → prime → build → capture → check → review — for
people and any coding agent. The doc system it packages started as the Partners (bareegaree)
"Documentation 2027" programme.

### Breaking
- The single skill is split into verb skills: **`/d3:init`, `/d3:prime`, `/d3:spec`, `/d3:capture`,
  `/d3:check`, `/d3:review`, `/d3:status`**. `/d3:d3` stays as the help and routes `/d3:d3 <verb>` to
  them, so `/d3:d3 prime …` still works.
- The fallback taxonomy adds `docs/specs/`, `docs/reference/domain/`, `docs/guides/tutorials/`, and
  the views, flows, algorithms, generated, security and glossary homes.
- Personal integrations (`.remember`, graphify, Cursor progress rules, a CLAUDE.md Progress section)
  are no longer core steps; they live in `shared/integrations.md` and run only when present.

### Added
- **`tools/docs-check`** — a zero-dependency docs linter (Node 18+), ported from the Partners docs CI
  without its npm dependencies and extended with: `ids` (reused ADR/spec numbers, duplicate AC/FR/SC
  ids), `clarify`, `acceptance`, `drift` (`path#Symbol`, `path:line`, `@./path#Symbol`, links to
  `#L12`; `--changed <base>`; content fingerprints via `lock`; aliases and unique-suffix resolution),
  `evidence`, `actions`, `coverage`, `graduation`, plus `cites` and `--json`. Same 0 blocking problems
  as the original on the Partners repo. GitHub Action at the repo root (`uses: abuammarsami/d3@v2`).
- **`/d3:init`** with `tools/init/scaffold.mjs`: dry run by default, never overwrites, report-only on a
  repo that already has a docs system; writes `docs/README.md` with the machine-read vocabulary, type
  folders with indexes, templates, a lean `AGENTS.md` (+ `@AGENTS.md` in `CLAUDE.md`), a PR template
  and the docs CI workflow. `--backfill` drafts module references and *proposed* ADRs from code.
- **`/d3:review`** — a PR or branch against its plan's acceptance criteria, accepted ADRs, business
  rules and contracts; flags undocumented work and broken citations. Read-only.
- **`/d3:prime --diff`** — the docs that cite the files a branch changed.
- **`/d3:spec`** — an optional product spec (PRD) with `FR-###`, `SC-###` and `[NEEDS CLARIFICATION]`.
- **Templates** (`templates/docs/`, `templates/repo/`): the 13 Partners templates made generic, plus
  spec, guide, tutorial, AGENTS.md, CLAUDE.md, PR template, docs index and CI workflow.
  - Plans: Goals and non-goals, **numbered Acceptance criteria (Given/When/Then)**, Alternatives
    considered, Cross-cutting concerns, Tasks citing AC ids, Rollout **and rollback**, Graduation.
  - ADRs: MADR 4 with the "hard to reverse, surprising, a real trade-off" test.
  - Incidents: What went wrong, **Where we got lucky**, and an **Action items** table with owners.
- New capture kinds: `--domain`, `--runbook`, `--guide`, `--tutorial`.
- Eval cases for every verb (11 new), and CI for the linter, the scaffold and a full Mermaid parse.

### Changed
- **Plans are the primary document**; every live plan carries numbered acceptance criteria. A separate
  spec is optional.
- Citations prefer `path#Symbol` over `path:line`; historical records are not drift-checked.
- Evals updated to the current `claude plugin eval` case schema.

### Security
- The linter folds every printed value to one line and escapes annotation fields, so frontmatter or
  a file name in a pull request cannot start a GitHub workflow command.
- `--external` link checking refuses private, loopback, link-local and metadata addresses and
  re-checks every redirect hop.
  The address is checked inside the connection's own DNS lookup (no rebinding gap), and IPv4-mapped
  and NAT64 IPv6 forms are caught.
- A tracked file whose name starts with `::` cannot be read as a workflow command either.

## [1.0.1] - 2026-07-13

### Fixed
- Corrected the documented invocation to the namespaced **`/d3:d3`** form that installed
  plugin skills actually use (e.g. `/d3:d3 prime`, `/d3:d3 capture`, `/d3:d3 status`).
- Fixed the plugin manifest `$schema` reference so the marketplace/plugin metadata validates.

### Changed
- Overhauled the README for the public release: banner, badges, a full illustrative
  example session, scannable features, copy-pasteable install, the capture routing table,
  a "how it works" taxonomy, and an honest FAQ.

### Added
- `assets/banner.svg` — a static, GitHub-safe project banner.
- `evals/` — a scored eval suite (help, prime-surfaces-business-rule, prime-fallback-no-docs,
  capture-bug-routing) with hermetic fixtures and LLM-rubric graders, for
  `claude plugin eval --ablation with-without`.
- `capture` now confirms the files it will touch before writing, and checks the next ADR
  number for collisions.

## [1.0.0] - 2026-07-13

### Added
- Initial release of **Document-Driven Development (D³)** as a Claude Code skill plugin.
- **`prime`** — loads the 3–6 docs that matter for a task into a focused context pack
  before you build.
- **`capture`** — files new knowledge into its one canonical home by document type
  (plan · decision/ADR · bug/audit · incident · business-rule · module), with mandatory
  index/roadmap/progress/session-log follow-through.
- **`status`** — surveys active/draft plans and open TODOs.
- Repo-agnostic taxonomy discovery from `docs/README.md` + `CLAUDE.md`, with a standard
  six-bucket fallback; optional graphify / `.remember` / Cursor-rules integrations used
  only when present.

[2.1.0]: https://github.com/abuammarsami/d3/releases/tag/v2.1.0
[2.0.0]: https://github.com/abuammarsami/d3/releases/tag/v2.0.0
[1.0.1]: https://github.com/abuammarsami/d3/releases/tag/v1.0.1
[1.0.0]: https://github.com/abuammarsami/d3/releases/tag/v1.0.0
