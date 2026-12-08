# Changelog

## 0.0.15

### English
- The fill asks for `rows` 1.1.0 and `single-record` 1.3.0 (channel `mark`: an AI account can be marked). The program no longer says it provides the contract `people.persons`: nothing serves it. Change and delete work on the chosen person only (needs the module `person` where these commands take no `id`). Written with AI help (Claude Sonnet 5.5).
- New frontend `people-manager` (`forms/people.fill.toml`), a fill of the manager template of fs-forms: list, the chosen person, add, change and delete with the commands of the module `person`. It replaces `people-list`, `people-detail` and `people-contacts`. The module is required in 0.4.0 (the first with these commands). Not usable in a window until the host draws the frame `split`.
- Blueprint data completed: `[ci] release`, `fs:link` (linked modules; without it the standalone binary exits 3), `catalog/settings.toml`, the head word of the column `state`; CI callers point to fs-tool-release.
- Data package (workflow workflow-pflege, card C3): fs-people holds no code any more. Removed: `crates/` (fs-people-core, -server, -cli, -app, -directory, fs-people), `Cargo.*`, `.cargo/`, `clippy.toml`, empty placeholder folders, the two `[[exception]]` entries and all own types of `scaffold.toml`. State before: branch `archiv/2026-11-27/pre-data-only` (`b3e6381b5f7a77ae1cf892bcccced85e5b47e7c7`).
- Functions that left (cards): vCard import/export (old core); JSContact card store with unknown properties kept; create/edit/delete/search; groups and several roles per person (ai, user, member, customer, supplier, lead, prospect); relations on the card; same-person proposals (match rules, dialog); sensitive mark and release at export; local socket server (contract `people`); command line; the provisional window; the 200+ tests.
- `scaffold.toml`: program 0.0.15, module `person` 0.0.3 (RPM requires `fs-module-person >= 0.0.3`), type `Profile` on the module, `[frontend]` = `forms/P-F1-liste.toml`. `forms/`: four descriptions P-F1..P-F4 (copied from fs-forms 0841aeb, format 4). CI callers pinned to fs-release `8033f1d1cdc4cd7da83222ea41b5a0d9ea37b6fa`, `release.yml` `kind: data`. Written with the help of Claude (Anthropic).

### Deutsch
- Der fill verlangt `rows` 1.1.0 und `single-record` 1.3.0 (Kanal `mark`: ein KI-Konto kann gekennzeichnet werden). Das Programm behauptet nicht mehr, den Vertrag `people.persons` zu liefern: niemand bedient ihn. Ändern und Löschen wirken nur auf die gewählte Person (braucht das module `person`, bei dem diese Befehle keine `id` nehmen). Mit KI-Hilfe geschrieben (Claude Sonnet 5.5).
- Neues Frontend `people-manager` (`forms/people.fill.toml`), ein fill des manager template von fs-forms: Liste, die gewählte Person, anlegen, ändern und löschen mit den Befehlen des module `person`. Es ersetzt `people-list`, `people-detail` und `people-contacts`. Verlangt wird das module in 0.4.0 (das erste mit diesen Befehlen). Im Fenster noch nicht nutzbar, bis der host den Rahmen `split` zeichnet.
- Blueprint-Daten ergänzt: `[ci] release`, `fs:link` (eingebaute Module; ohne sie endet das standalone-Binary mit 3), `catalog/settings.toml`, das Kopfwort der Spalte `state`; die CI-Aufrufer zeigen auf fs-tool-release.
- Daten-Paket (Workflow workflow-pflege, Karte C3): fs-people enthält keinen Code mehr. Entfernt: `crates/`, `Cargo.*`, `.cargo/`, `clippy.toml`, leere Platzhalter-Ordner, die zwei `[[exception]]`-Einträge und alle eigenen Typen in `scaffold.toml`. Stand davor: Branch `archiv/2026-11-27/pre-data-only` (`b3e6381b5f7a77ae1cf892bcccced85e5b47e7c7`).
- Entfallene Funktionen (Karten): vCard-Import/-Export; JSContact-Kartenspeicher mit erhaltenen unbekannten Eigenschaften; Anlegen/Bearbeiten/Löschen/Suchen; Gruppen und mehrere Rollen je Person; Beziehungen auf der Karte; Gleiche-Person-Vorschläge (Regeln, Dialog); Sensibel-Markierung und Freigabe beim Export; lokaler Socket-Server (Vertrag `people`); Kommandozeile; das vorläufige Fenster; die über 200 Tests.
- `scaffold.toml`: Programm 0.0.15, Modul `person` 0.0.3 (RPM verlangt `fs-module-person >= 0.0.3`), Typ `Profile` am Modul, `[frontend]` = `forms/P-F1-liste.toml`. `forms/`: vier Beschreibungen P-F1..P-F4 (aus fs-forms 0841aeb, Format 4). CI-Aufrufer auf fs-release `8033f1d1cdc4cd7da83222ea41b5a0d9ea37b6fa` gepinnt, `release.yml` `kind: data`. Mit Hilfe von Claude (Anthropic) geschrieben.

## Unreleased

### English
- Removed the crate `fs-people-directory`: no crate used it; it was an older copy of `fs-person-directory` in `fs-interfaces` (compared 07.12.2026: no file and no rule only here). No program behaviour changes.
- CI callers (`check.yml`, `release.yml`) pinned to fs-release v0.0.17 (was v0.0.15). No code change.

### Deutsch
- Das crate `fs-people-directory` ist entfernt: kein crate nutzte es; es war eine ältere Kopie von `fs-person-directory` in `fs-interfaces` (Vergleich 07.12.2026: keine Datei und keine Regel nur hier). Das Verhalten des Programms ändert sich nicht.
- CI-Aufrufer (`check.yml`, `release.yml`) auf fs-release v0.0.17 gehoben (vorher v0.0.15). Keine Code-Änderung.

## 0.0.14

### English
- `--version`/`-V` for the release smoke test.
- Earlier versions: see the Git tags.

### Deutsch
- `--version`/`-V` für den Release-Smoke-Test.
- Frühere Versionen: siehe Git-Tags.
