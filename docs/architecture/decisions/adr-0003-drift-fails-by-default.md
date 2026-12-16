---
title: "ADR-0003: Drift fails the docs check by default"
type: adr
status: proposed
owner: Md. Abu Ammar
created: 2026-12-16
last-reviewed: 2026-12-16
deciders: [Md. Abu Ammar]
tags: [adr, drift, docs-check]
related:
  - adr-0002-symbol-citations-and-drift.md
supersedes: null
superseded-by: null
---

# ADR-0003: Drift fails the docs check by default

## Status

`proposed`. If accepted, this replaces one consequence of
[ADR-0002](adr-0002-symbol-citations-and-drift.md) ("drift is a warning by default"); the rest of
ADR-0002 (cite by symbol, check deterministically) stands.

## Context and problem statement

D³'s promise is that a page which no longer matches the code is caught in CI. With drift at `warn`,
a renamed or changed function that a business rule cites produces an annotation and a green check,
so the pull request merges and the page is wrong. Should drift block the merge by default?

## Decision drivers

- The default should deliver the promise without extra configuration.
- A team adopting D³ on a repo with existing drift needs a way to land the check before fixing it.
- Zero dependencies and one source of truth for levels (the vocabulary) stay.

## Considered options

1. Keep `warn` and document `--strict`.
2. Make `drift: error` the default, with a per-run `--warn-drift` and the vocabulary's `drift: warn`
   as opt-outs.

## Decision outcome

Option 2. The default vocabulary sets `drift: error`; `check.mjs --warn-drift` downgrades drift to a
warning for one run; a repo that wants warnings for good sets `drift: warn` in `docs/README.md`. The
drift-only Action fails on drift unless `warn-only: true`.

### Consequences

- **Good:** the headline behaviour (CI flags the page that no longer matches the code) works out of
  the box.
- **Bad:** a repo with no vocabulary block, or one using the Action on the default vocabulary, can go
  from green to red on upgrade. That is a breaking change, released as a major version.
- **Neutral:** repos whose `docs/README.md` already says `drift: warn` keep their behaviour.
