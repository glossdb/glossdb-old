# Evaluation plan

glossval measures glossdb as data middleware: source data goes in, a
cleaned table in a given format comes out of the lake. An agent gets
the sources and a contract (table, key, columns, types, meanings, code
tables) and builds the table in glossdb. The score is a diff against a
reference that an independent party built.

Two cases, by what the source is:

- **Typed sources** (Parquet, database tables) are the main case.
  Nothing is cleaned at load. The work is views on top: one table from
  several systems that name and code the same things differently.
- **CSV** is the exception. The load gives DuckDB's CSV reader one
  standard configuration and casts in the load query.

| Element | Risk | What it touches | When | Issue |
|---|---|---|---|---|
| The reconciliation compares at the view's grain and names keys by the source's own columns. Not counted: a row dropped by a second join in a chain; a branch whose key is computed with nothing looked up; a target none of whose columns comes from its source table (`sites` on `erp-supply`) | Low: it undercounts, it does not read red wrongly | `kits/harmonise` | | |
| A unit read wrong passes every test. On `ferc-steam` 20261118T181136Z the builder read the old system's net generation as MWh (it is kWh), from a median ratio it computed, stated it as an assumption at confidence 0.85 and annotated the column's unit `USD per MWh`; `net_generation_mwh` and `opex_per_mwh` are 1,000 times the reference on every old row (83.1% of cells, 5.4% of rows). No test and no row of `next` named it. The review read PUDL's column descriptions, which name only the target units, and confirmed it; the engineer review (below) corrected it from the data | Medium: it is what the layer adds over a built table | the unit annotation, `kits/views` | | |
| The contracts stated conventions of the references wrong or not at all (glossval): FERC's `record_id` rule (`6edc9ef`) and its plant totals (`48c53d4`, PUDL keeps 769 rows that name a plant's total); GBIF's partial dates, `ZZ` and elevation (`cd423a0`, `0ca1656`, `98e0109`); FERC's rows outside the table, a placeholder name or no figures, while a row named `total` or continued that carries figures is kept (`751eaf4`). Scores before and after each fix are not comparable | Medium: every FERC score before | glossval | Fixed | |
| The running state on `eia-generators`; a "handled" rule for a fault the builder removes at load (`due_date_format`); a test case in a language other than English | Low | glossval | In glossval | |
| glossdb against plain DuckDB (glossval `751eaf4`, 2026-11-19): the same builder on four contract cases, each question answered by an engineer who checks it against the reference. Both arms end at 99.0 to 100% of cells; glossdb's builder costs 1.8 to 3.5 times the tokens. The builders named a kit test in 2 of 12 builds; what stays wrong (free-text mappings on FERC, coordinates on GBIF) is the same in both arms and no test or row of `next` named it. On these cases the layer adds no accuracy to the build; its value has to show in what a build is checked by later (a load, a second session, a question asked of it) | High: it is the claim | the kits, `next`, glossval | | |
| The read stage: a second agent reads the built lake with DuckDB, `ducklake` and glossql and answers questions; against the same agent on the sources | Medium | glossval | After the running state | |
| The rejected lines of a CSV load are readable after the load, not only counted | Low | the extension's runner | | #255 |
| The results page | Low | glossval, the websites | Last | |

Not planned: reading a CSV in place as a view.

What the harness, the test cases and the scorers are, and the scores
of each round, are glossval's own (`../glossval/README.md`,
`evals/README.md`, `goldens/README.md`). The last round ran at glossql `d0e9c656` and the extension `ce94506`,
five test cases, three runs each (glossval `2df61e3`): `ferc-steam`
98.1 to 98.2% of cells on the corrected contract, one run 83.1% (the
unit above); `eia-generators` 98.9 to 99.0%; `gbif-occurrences`
(GBIF's interpretation of five herbaria's exports, new) 99.2 to 99.9%
of cells and 92.3 to 98.3% of rows; `hmd-deaths` (Our World in Data's
table from the Human Mortality Database, new) 100% in all three;
`erp-supply` (generated) found 2 or 3 of the classes a kit test
covers. Two review corrections lowered a score, each from the
publisher's own description (EIA's retirement date, GBIF's datum). The goldens' baseline is
accepted at glossql `f7485aac` with the extension `ce94506`, every
difference a deliberate change (glossval `512fd5e`). On the FERC
running replay no served column loses its fill after a load: the years
already built keep their rows and empty shares column by column, and a
new year scores as the build's own new-system years, for the contract's
key rule above. `next` naming nothing there is right.

## Next issue (draft)

None drafted. The reconciliation's count on `erp-supply` `onhand` is
fixed: the view filters on stock status and does not group, so of the
67 mono rows without an identity 24 are in scope and counted, with
their keys; the 1,954 rows the condition leaves out are shown as
excluded and not judged. A wrong condition is therefore not red: the
result shows how many rows it leaves out. The project lead picks what
follows.
