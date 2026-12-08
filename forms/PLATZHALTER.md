# Placeholders

| What | Why | Next step |
|---|---|---|
| The chosen person's page shows a notice instead of the fields with sample data (seen with a local host 0.0.17); not checked with the real module | the sample source answers `sample-error-record-unknown` for the chosen one | fs-forms / fs-starter |
| No search, no column sort | the module `person` has no search command; the template has no search yet | module `person`, then fs-forms (MT-5) |
| The cards do not mark an AI account | `tiles` 1.1.0 has no channel `mark` | contract, module `person`, fs-components |
| The list marks an AI account only in sample data | the module `person` knows no accounts yet | module `person` |
| `people-cards` is a frontend of its own although it is only a view | a window cannot switch views yet | VC-1, then fs-forms; the cards go into `people-manager` |
| Functions of the old code (vCard, groups, roles, proposals, sensitive mark) | code removed | see CHANGELOG 0.0.15 |
