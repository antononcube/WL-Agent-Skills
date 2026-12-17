---
name: wl-tabular-migration
description: Assess and safely refactor Wolfram Language data workflows from Dataset or record lists to Tabular. Use for deliberate package migrations, not ordinary WL edits or mechanical search-and-replace.
---

# WL Tabular Migration

Use this skill only when the user explicitly invokes `$wl-tabular-migration`. Its goal is a behavior-preserving, reviewable migration to `Tabular`, not maximal replacement of the word `Dataset`.

## Scope the migration

Before editing, inspect the target package for data construction, transformations, queries, consumers, examples, and tests. Record each candidate's input shape, column keys/types, missing-value behavior, ordering, and expected output shape.

Classify every candidate before changing it:

- **Direct candidate:** rectangular records or an existing `Dataset` whose flattening is acceptable, with operations supported by `Tabular` and its transformation functions.
- **Candidate with validation:** code whose result needs a fixture-based equivalence check, especially grouping, joins, pivots, type conversion, missing values, or extraction.
- **Manual design required:** nested or ragged data, hierarchical `Dataset` queries, presentation-dependent code, or any consumer that relies on `Dataset`-specific structure.

Do not force the third category into `Tabular`. Report it and ask for a design decision if it blocks the requested scope.

## Refactor deliberately

Prefer the WL `Tabular` APIs that express the existing operation and preserve the intended schema. Treat `Tabular[data]` as a conversion that may flatten structure, not as a general replacement for `Dataset[data]`. Preserve column names and key columns deliberately.

For operation-specific considerations and testable invariants, read [the migration matrix](references/migration-matrix.md). Verify the current WL syntax and semantics in the official documentation whenever an API version or behavior matters.

Make edits only for candidates within the user's requested scope. Keep unrelated cleanup separate.

## Validate and hand off

For every changed workflow, add or update a small representative fixture where practical. Check the relevant invariants: values, column keys and order where observable, row order where required, missing values, element/column types, and downstream output.

Run the package's relevant tests. If a Wolfram kernel is available, run focused before/after evaluations against the fixture; otherwise state that runtime equivalence could not be executed and retain the migration classification in the report.

In the final result, summarize changed workflows, validations run, and any manual-design or unverified cases. Never claim semantic equivalence solely because the code parses.
