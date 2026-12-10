# Changelog

## 0.0.15

### English
- fs-people holds no code any more; it is a data package. Removed: `crates/` (core, server, command line, window, directory, tests), `Cargo.*`, `.cargo/`, `clippy.toml`, empty placeholder folders. State before: branch `archiv/2026-11-27/pre-data-only` (`b3e6381b5f7a77ae1cf892bcccced85e5b47e7c7`).
- No longer available from this package: vCard import/export, groups and roles, relations, same-person proposals, the sensitive mark, search, the command line, the local socket server. The program no longer says it provides the contract `people.persons`.
- Frontend `people-manager` (`forms/people.fill.toml`, a fill of the manager template of fs-forms), recommended with the package: list, the chosen person, add, change and delete. The buttons say "New person", "Edit", "Delete". An AI account is marked in the list where the module marks it.
- `people-cards` shows the same records as tiles, with the same commands (byte-identical to fs-kernel-forms v0.4.0). The cards do NOT mark an AI account yet.
- SECURITY: requires the module `person` 0.6.1 or newer (`fs-module-person >= 0.6.1`). The floor 0.5.0 stays inside it: before 0.5.0, a change without an id could overwrite your own profile. 0.6.1 is checked end to end (save works; a save over a stale revision is a 409 conflict).
- Requires `fs-starter >= 0.0.17` (a host on fs-forms 0.4).
- No data migration: data of 0.0.14 is not taken over.
- The package carries the command `fs-people` and a desktop entry; CI and generated files at fs-tool-release `87cf0b0168075e12fc3f75f90c9d0aca32e23024`.
- Checked against fs-kernel-forms v0.7.0 (e01cc996): the manager template, schema 4 and the cards file are unchanged since v0.4.0, so the cards file stays byte-identical. Generated files regenerated with the fs-blueprint of the new pin (layout file `[layout]` format 2).
- Written with AI help (Claude).

## 0.0.14

### English
- `--version`/`-V` for the release smoke test.
- Earlier versions: see the Git tags.
