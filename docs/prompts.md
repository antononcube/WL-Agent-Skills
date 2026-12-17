
## Markdown files extraction 

```text
In the directory "./WL" write a Wolfram Language (WL) script "PacletMarkdownFiles.wls" that for a given paclet directory <pacdir>:
- Finds the file names of all tech-note notebooks and function page notebooks of <pacdir>
- Converts all these noteboks to Markdown files
- Places those Markdown files in the subdiretory "Markdown-files" of paclet's directory <pacdir>

Use only WL built-in functions, do not use external packages or paclets.
```

----

## wl-reliability-tools

```text
Create the AI-agent skill "WL-ReliabilityTools" for using the functions of Wolfram Language (WL) paclet "AntonAntonov/ReliabilityTools". Examine and use the Markdown files in "./skills/WL-ReliabilityTools/references" to make the skill.

Note that these files are tech-notes: 
- "Outlier-detection-for-financial-time-series.md"
- "Weibull-Reliability-Modeling-for-Plant-Production.md"

The rest of the files are function pages.
```

---

## wl-tabular-migration


```text
Take a look at the repostiory "../Raku-DSL-Examples" and advice making correspondin AI-agent skill. Is that skill needed? I would like to use such skill to direct/guide some future package refactoring work. Like replacing workflows based on Wolfram Language (WL) `Dataset` with WL's `Tabular`.
```

### Answer

Yes—make a skill, but make it a narrow, explicit-only **`wl-tabular-migration`** skill, not a general skill derived from `Raku-DSL-Examples`.

`Raku-DSL-Examples` is useful seed material: it contains WL `Tabular` examples in four source languages and shows modern functions such as `TransformColumns`, `RenameColumns`, `PivotTable`, `TransformMissing`, and `TabularStructure`. But it is a few-shot natural-language translation corpus, not a verified migration mapping. Its `Dataset`-style examples and `Tabular` examples are independent pairs, with no source→target correspondence or semantic tests. See [English examples](/home/vscode/Raku-DSL-Examples/resources/dsl-examples-english.json) and the package’s retrieval-focused [implementation](/home/vscode/Raku-DSL-Examples/lib/DSL/Examples.rakumod).

That distinction is important: `Tabular[dataset]` can flatten a `Dataset`, so a blanket replacement is unsafe for nested or query-oriented datasets. [Wolfram’s Tabular docs](https://reference.wolfram.com/language/ref/Tabular.html) explicitly call this out; `Tabular` is designed for rectangular, column-oriented data and its transformation API is a real migration target. [Tabular Transformation](https://reference.wolfram.com/language/guide/TabularTransformation.html)

I would give the skill this contract:

- Inspect a package and inventory `Dataset`, lists of associations, queries, and downstream consumers.
- Classify each workflow as:
  - mechanically migratable;
  - migratable with a semantic test;
  - manual design required (nested/ragged data, complex `Query`, presentation-dependent behavior).
- Convert only classified cases, preserving column keys, missing-value behavior, types, ordering, and output shape.
- Add before/after fixture tests using `Normal`/`FromTabular` where an equivalent representation is meaningful.
- Produce a migration report for every unchanged or uncertain case.
- Never treat `Dataset → Tabular` as a text substitution.

The skill should include a small, hand-verified reference table of transformations encountered in your packages—e.g., ingest, select/filter, rename, missing-data handling, group/aggregate, pivot, joins, export—each with source form, `Tabular` form, caveats, and a test fixture. Use the repository’s `Tabular` examples as prompts/examples, but maintain this migration table separately.

I would initially keep it explicit-only (`$wl-tabular-migration`), since it can alter WL semantics and should not activate for ordinary WL edits. Once it has successfully migrated two or three representative packages, it can become a reusable automatic skill.

So: **needed for repeated, package-wide refactoring; not needed yet as a generic “use DSL examples” skill.** First build it around the Dataset→Tabular migration target and expand only from validated migrations.


### Follow up

```text
Ok. Make that skill in this directory: "./skills/wl-tabular-migration"
```

```text
I moved the skill you generated here "./skills/wl-tabular-migration", in this directory. How did you come up with the migration matrix?
```

### Answer 

The matrix was synthesized as a migration checklist; it was not extracted from a formal Dataset→Tabular mapping.

Its sources were:

- The `WL` → `Tabular` examples in [`Raku-DSL-Examples`](https://github.com/antononcube/Raku-DSL-Examples), which exposed the relevant operations: construction, import, column transforms, missing-data handling, pivots, aggregation, joins, and schema inspection.

- Current Wolfram documentation for `Tabular` and the Tabular transformation guides, especially the warning that converting a `Dataset` can flatten its structure.

- General refactoring practice: each row pairs a likely target API with the semantic properties that must be checked to avoid a superficially valid but behavior-changing migration.

So, for example, the `JoinAcross` row is not asserting “all joins should become `JoinAcross`”; it says that if it is the suitable replacement, test cardinality, unmatched rows, duplicate keys, and column collisions.

It is intentionally conservative and should be refined from actual package migrations. The best next improvement would be to add verified before/after examples from the first WL package you migrate, including cases that should remain `Dataset` rather than become `Tabular`.