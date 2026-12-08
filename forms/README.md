# fs-people: forms descriptions of the frontends (not yet imported)

A program is a blueprint plus forms descriptions (ADR 0096). The frontends of fs-people are **descriptions**, never a frontend
crate: names of components, slots, fields and MF2 text keys, no code. The files are the **import form**. They show different data
of the same module `person` (type `Profile`, RFC 9553 card; one person = one record). 

| File | Frontend id | What |
|---|---|---|
| `people.fill.toml` | `people-manager` | fill of the template `manager` of fs-forms: list (`grid`), the chosen person (`detail-page`), add, change, delete |
| `P-F3-karten.toml` | `people-cards` | `tile-grid`, tiles 1.1.0: one tile per person. A view of the same records, not a frontend of its own (waits for view switching); byte-identical to fs-kernel-forms v0.4.0 `forms/people/` |

A fill needs fs-forms with templates (expanded at import; the template owns menus, empty state and the delete question). Both files are layout format 4.
