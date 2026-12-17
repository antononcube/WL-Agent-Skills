# Migration matrix

Use this reference after classifying a workflow. It is a review checklist, not a catalogue of automatic rewrites. Confirm exact function behavior in the current official Wolfram Language documentation before changing production code.

| Concern | Tabular-oriented direction | Preserve or test |
| --- | --- | --- |
| Construction from rectangular rows or associations | `Tabular[...]` | Common column keys, column order, missing fields, and type inference. |
| Construction from a `Dataset` | `Tabular[dataset]` only after examining structure | Conversion can flatten a dataset; reject or redesign hierarchical workflows. |
| CSV/TSV ingestion | `Import[file, "Tabular"]` where appropriate | Column names, inferred types, missing values, encoding, and import options. |
| Column selection and row filtering | Part extraction, `Select`, and column-key access | Row/column result shape, duplicate-column behavior, and ordering. |
| Rename, delete, insert, or cast columns | `RenameColumns`, `DeleteColumns`, `InsertColumns`, `CastColumns` | Key uniqueness, key-column status, types, and downstream references. |
| Derive, split, or combine columns | `TransformColumns` or `ConstructColumns` | Function scope, replacement versus insertion, naming, and missing-value propagation. |
| Missing-data handling | `TransformMissing` | Exact missing sentinel, method, fallback behavior, and column types. |
| Sort, group, aggregate, or pivot | `SortBy`/`ReverseSortBy`, `AggregateRows`, `PivotTable` | Group keys, aggregation labels, ordering, empty groups, and group aggregates. |
| Relational combination | `JoinAcross` or `LeftJoinAcross` when suited | Join keys, duplicate keys, unmatched rows, column collisions, and output cardinality. |
| Conversion for an external consumer | `Normal` or `FromTabular` only at a boundary | Consumer-required representation and preservation of schema/type information. |

## Suggested fixture pattern

Build the smallest input that exercises the intended behavior: at least two columns, multiple rows, one missing value when relevant, and duplicate/unmatched keys for joins. Compare the properties the caller observes rather than a formatted notebook rendering.

For data that should remain rectangular, typical assertions include:

- `TabularQ[result]` where the result is intended to be a `Tabular` object.
- `ColumnKeys[result]` and, when relevant, `ColumnTypes[result]`.
- Values and row order after converting only the tested result to a comparable representation.
- Expected behavior of the immediate downstream consumer.

Do not use `Normal` as a blanket proof of equivalence: it can discard the schema and representation properties the migration is meant to preserve.

## Escalation signals

Pause for a user decision when a candidate depends on nested subdatasets, `Query` semantics that do not map directly to rectangular data, duplicate column keys, ragged data, notebook-display behavior, or undocumented/custom wrappers around `Dataset`.
