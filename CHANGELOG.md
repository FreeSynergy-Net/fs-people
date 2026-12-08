# Changelog

## 0.0.15

### English
- fs-people holds no code any more; it is a data package. Removed: `crates/` (core, server, command line, window, directory, tests), `Cargo.*`, `.cargo/`, `clippy.toml`, empty placeholder folders. State before: branch `archiv/2026-11-27/pre-data-only` (`b3e6381b5f7a77ae1cf892bcccced85e5b47e7c7`).
- No longer available from this package: vCard import/export, groups and roles, relations, same-person proposals, the sensitive mark, search, the command line, the local socket server. The program no longer says it provides the contract `people.persons`.
- Frontend `people-manager` (`forms/people.fill.toml`, a fill of the manager template of fs-forms), recommended with the package: list, the chosen person, add, change and delete. The buttons say "New person", "Edit", "Delete". An AI account is marked in the list where the module marks it.
- `people-cards` shows the same records as tiles, with the same commands (byte-identical to fs-kernel-forms v0.4.0). The cards do NOT mark an AI account yet.
- SECURITY: requires the module `person` 0.5.0 or newer (`fs-module-person >= 0.5.0`). Before it, a change without an id could overwrite your own profile.
- Requires `fs-starter >= 0.0.17` (a host on fs-forms 0.4).
- No data migration: data of 0.0.14 is not taken over.
- The package carries the command `fs-people` and a desktop entry; CI and generated files at fs-tool-release `5e9f6cf3db59d2fa5b7935977055baf25d60c63b`.
- Written with AI help (Claude).

### Deutsch
- fs-people enthält keinen Code mehr; es ist ein Daten-Paket. Entfernt: `crates/` (Kern, Server, Kommandozeile, Fenster, Verzeichnis, Tests), `Cargo.*`, `.cargo/`, `clippy.toml`, leere Platzhalter-Ordner. Stand davor: Branch `archiv/2026-11-27/pre-data-only` (`b3e6381b5f7a77ae1cf892bcccced85e5b47e7c7`).
- Aus diesem Paket nicht mehr verfügbar: vCard-Import/-Export, Gruppen und Rollen, Beziehungen, Gleiche-Person-Vorschläge, die Sensibel-Markierung, die Suche, die Kommandozeile, der lokale Socket-Server. Das Programm behauptet nicht mehr, den Vertrag `people.persons` zu liefern.
- Frontend `people-manager` (`forms/people.fill.toml`, ein fill des manager template von fs-forms), mit dem Paket empfohlen: Liste, die gewählte Person, anlegen, ändern und löschen. Die Knöpfe heißen „Neue Person“, „Bearbeiten“, „Löschen“. Ein KI-Konto ist in der Liste gekennzeichnet, wo das module es kennzeichnet.
- `people-cards` zeigt dieselben Einträge als Karten, mit denselben Befehlen (byte-gleich zu fs-kernel-forms v0.4.0). Die Karten kennzeichnen ein KI-Konto noch NICHT.
- SICHERHEIT: verlangt das module `person` ab 0.5.0 (`fs-module-person >= 0.5.0`). Davor konnte eine Änderung ohne Id das eigene Profil überschreiben.
- Verlangt `fs-starter >= 0.0.17` (ein host auf fs-forms 0.4).
- Keine Datenübernahme: Daten aus 0.0.14 werden nicht übernommen.
- Das Paket bringt den Befehl `fs-people` und einen Menü-Eintrag mit; CI und erzeugte Dateien auf fs-tool-release `5e9f6cf3db59d2fa5b7935977055baf25d60c63b`.
- Mit KI-Hilfe geschrieben (Claude).

## 0.0.14

### English
- `--version`/`-V` for the release smoke test.
- Earlier versions: see the Git tags.

### Deutsch
- `--version`/`-V` für den Release-Smoke-Test.
- Frühere Versionen: siehe Git-Tags.
