# Changelog

## 0.0.20

### English
- Working version, only lightly tested, may change.
- Release signed with a purpose: the release workflow is pinned to `fs-tool-release` d2a5b2da, so `packages` 0.3.0 accepts the package. Pin only, no code change in this program. Checked: not run here beyond `fs-blueprint check`; the release itself is not yet run. Written with AI help (Claude Sonnet 5.5).

## 0.0.19

### English
- Working version, only lightly tested, may change.
- Requires `fs-starter >= 0.8.0` (was 0.7.0): the 0.8.0 starter runs a window against the real unpacked modules (`--only-modules DIR`), so this program can be tried with the real module `person`. The module floor stays `fs-module-person >= 0.7.2`. Pin only, no code change in this program.
- Checked: `fs-blueprint fmt --check` is clean; generated files regenerated with the current fs-blueprint (`windows.yml` kept as on main). Checked with the real module: the 0.8.0 starter `--only-modules` window opens and reads against the real person 0.7.2 (empty state, own data dir). Not proven: create, change and delete (they need the human first-person step at a terminal).
- Written with AI help (Claude).

## 0.0.18

### English
- Working version, only lightly tested, may change.
- Requires `fs-starter >= 0.7.0` (was 0.0.25). The module floor stays `fs-module-person >= 0.7.2`. Pin only, no code change in this program.
- Checked: `fs-blueprint fmt --check` is clean; `fs-blueprint check --drift --offline` (local build) reports only the known drift of `.github/workflows/windows.yml` (kept as on main, not rewritten here), all other generated files match. Not checked: the module and this program running together with the 0.7.0 starter.
- Written with AI help (Claude).

## 0.0.17

### English
- Working version, only lightly tested, may change.
- SECURITY: requires the module `person` 0.7.2 or newer (`fs-module-person >= 0.7.2`), the first served package of the 0.7 line (0.7.0 and 0.7.1 were never packaged); it brings the AI-read guard on names: a run without the names key is refused on get and find. Pin only, no code change in this program.
- Fixed a wrong statement in `forms/people.fill.toml` and the README: the module does not make "me" at its first start. It answers "waiting for me" until the person's first act, the form "This is you" (`person.cmd.me-create`); this program shows real people only after that. The README now says how the first person is made.
- Not yet checked: the module and this program run together (the first-start form drawn by the people frontend is an open card of the module).
- Written with AI help (Claude).

## 0.0.16

### English
- Changes since the tag v0.0.15 (`git diff v0.0.15 origin/main` checked): the Windows caller `windows.yml` and the settings catalog entry, the layout file of the package, a checklist file, and CI/generated files regenerated at fs-tool-release `87cf0b0168075e12fc3f75f90c9d0aca32e23024`.
- Checked against fs-kernel-forms git tag v0.7.0 (e01cc996c314192145cdfb80c7ead15e7f763729): the manager template, schema 4 and the cards file are unchanged since v0.4.0, so the cards file stays byte-identical.
- SECURITY: requires the module `person` 0.6.1 or newer (`fs-module-person >= 0.6.1`; the floor 0.5.0 stays inside it). 0.6.1 is checked end to end: a save works, a save over a stale revision is a 409 conflict.
- Requires `fs-starter >= 0.0.25` (was 0.0.17): the module `person` 0.6.1 needs the revision on every save, and only fs-starter 0.0.25 and newer sends it to a level-1 source.
- Written with AI help (Claude).

## 0.0.15

### English
- fs-people holds no code any more; it is a data package. Removed: `crates/` (core, server, command line, window, directory, tests), `Cargo.*`, `.cargo/`, `clippy.toml`, empty placeholder folders. State before: branch `archiv/2026-11-27/pre-data-only` (`b3e6381b5f7a77ae1cf892bcccced85e5b47e7c7`).
- No longer available from this package: vCard import/export, groups and roles, relations, same-person proposals, the sensitive mark, search, the command line, the local socket server. The program no longer says it provides the contract `people.persons`.
- Frontend `people-manager` (`forms/people.fill.toml`, a fill of the manager template of fs-forms), recommended with the package: list, the chosen person, add, change and delete. The buttons say "New person", "Edit", "Delete". An AI account is marked in the list where the module marks it.
- `people-cards` shows the same records as tiles, with the same commands (byte-identical to fs-kernel-forms v0.4.0). The cards do NOT mark an AI account yet.
- SECURITY: requires the module `person` 0.5.0 or newer (`fs-module-person >= 0.5.0`). Before it, a change without an id could overwrite your own profile.
- Requires `fs-starter >= 0.0.17` (a host on fs-forms 0.4).
- No data migration: data of 0.0.14 is not taken over.
- The package carries the command `fs-people` and a desktop entry; CI and generated files at fs-tool-release `e701f1c18eb55c68d5448cda6a2c41e3fbd703da`.
- Checked against fs-kernel-forms v0.7.0 (e01cc996): the manager template, schema 4 and the cards file are unchanged since v0.4.0, so the cards file stays byte-identical. Generated files regenerated with the fs-blueprint of the new pin (layout file `[layout]` format 2).
- Written with AI help (Claude).

## 0.0.14

### English
- `--version`/`-V` for the release smoke test.
- Earlier versions: see the Git tags.
