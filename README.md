# FreeSynergy People – data package

fs-people is a **data package**: it holds no program code. People are served by the module `person` (repo `fs-module-person`, owner of the
JSContact card `Profile`, RFC 9553); the program is the description of how to show them.

- `scaffold.toml` – the blueprint: program `people`, the module `person` (0.6.1 or newer: keeps the 0.5.0 security floor).
- `forms/` – the frontends as forms descriptions (the manager fill: list, detail, add, change, delete; and the same records as cards); see `forms/README.md`.

The package is one noarch RPM `fs-people` (`fs-blueprint package rpm`, built by CI on a tag). It requires the host (`fs-starter >= 0.0.25`), the module
`fs-module-person >= 0.6.1` and `freesynergy-filesystem`, and recommends the frontend `people-manager`.

**State:** 0.0.16 is not released yet (0.0.15 is tagged). It needs `fs-starter` 0.0.25 or newer.

## What moved

Version 0.0.15 removed the old Rust code (core, server, directory, command line, window, tests). Nothing is lost: the state before is the branch
`archiv/2026-11-27/pre-data-only` (commit `b3e6381b5f7a77ae1cf892bcccced85e5b47e7c7`). Until the module `person` serves them, these are not available from this package: vCard
import/export, groups, roles, same-person proposals, the sensitive mark, search, the command line and the local socket server.

## Licence and rules

Dual licensed `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`). `.fs-rules.toml` sets the coding rules the CI gate reads.

Written with the help of Claude (Anthropic).
