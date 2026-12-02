# Static tooling

## GenerateBlocks-Code unter Windows prüfen

### 1. Paket öffnen

Entpacke das Gesamtpaket mit **Alle extrahieren…** in einen eigenen Ordner.
Öffne im Explorer den entpackten Ordner, in dem Du `AGENTS.md`, `tools` und
`references` siehst. Tippe in die Adressleiste `powershell` und drücke die
Eingabetaste. Alle folgenden Befehle laufen in diesem Ordner als normaler Benutzer.
Für die statische Blockprüfung genügen Python ab 3.10 und die Paketdateien.

```powershell
python --version
python tools/validate_gb_block.py --strict docs/examples/homepage-package-guide.html
```

Die erste Zeile zeigt die Python-Version. Falls nur der Windows-Python-Launcher
verfügbar ist, prüfe sie mit `py -3 --version` und ersetze bei allen Befehlen
`python` durch `py -3`. Der zweite Befehl prüft die mitgelieferte Beispielseite.
Erwartete Schlusszeile: `Checked 1 file(s): 0 error(s), 0 warning(s).`

### 2. Deinen eigenen Block prüfen

1. Öffne in WordPress die Seite im Blockeditor. Wähle im Drei-Punkte-Menü oben rechts **Code-Editor**. Kopiere den vollständigen zu prüfenden Abschnitt einschließlich der äußeren `<!-- wp:… -->`- und `<!-- /wp:… -->`-Kommentare. Bei verschachtelten Blöcken gehören alle inneren Blöcke dazu. Von Codex erzeugten Blockcode kannst Du direkt übernehmen. Kopiere nur den Blockcode ohne Markdown-Codezäune.
2. Lege im entpackten Paket einen Ordner namens `.local` an. Speichere den kopierten Text dort als `meine-sektion.html` in UTF-8. Im Windows-Editor wähle beim Speichern den Dateityp **Alle Dateien**, damit der Dateiname auf `.html` endet. Vorhandene Exporte kannst Du direkt über ihren Pfad prüfen.
3. Führe in derselben PowerShell aus:

```powershell
python tools/validate_gb_block.py --strict ".local/meine-sektion.html"
$LASTEXITCODE
```

Das Werkzeug liest die Datei und meldet Befunde. Der Exitcode steht direkt
nach der Zusammenfassung zur Verfügung. `0` bedeutet, dass die Prüfung
bestanden wurde. `1` bedeutet, dass Fehler oder im strengen Modus auch
Warnungen vorliegen. `2` erscheint etwa bei falschem Aufruf oder wenn ein
angegebener Ordner keine HTML-Dateien enthält.

Für alle HTML-Dateien in diesem Ordner einschließlich seiner Unterordner:

```powershell
python tools/validate_gb_block.py --strict ".local"
```

### 3. Befunde beheben und Ergebnis in WordPress prüfen

| Meldung enthält | Was Du prüfen solltest |
|---|---|
| `htmlAttributes.href` | Vergleiche das Linkziel im öffnenden Blockkommentar mit dem `href` im gespeicherten HTML. Setze beide auf das beabsichtigte Ziel. Bei verlinkten Bildern gehört das Ziel zum umgebenden Link (`linkHtmlAttributes.href`). |
| `styles property missing` oder `styles/css mismatch` | Vergleiche im genannten Block Selektor, Eigenschaft und gegebenenfalls Media Query. `&:hover` meint den Block selbst, `& :hover` einen Nachfahren. Das gespeicherte CSS muss dieselbe Auswahl treffen. |
| `nested interactive markup` | Gehe zur gemeldeten Zeile und Spalte. Bei einem Button im Link behalte für ein einzelnes Ziel genau ein Bedienelement. Für zwei Aktionen verwende zwei benachbarte Bedienelemente. |

Nach einer Korrektur speicherst Du die HTML-Datei und wiederholst den Befehl.
Ohne `--strict` erhältst Du dieselben Meldungen, reine Warnungen ergeben dann
Exitcode `0`. Für eigene neue Blöcke empfiehlt sich `--strict`.

Füge den geprüften Abschnitt in den **Code-Editor** einer WordPress-Entwurfsseite
mit den passenden GenerateBlocks-Plugins ein. Wechsle zurück zum **Visuellen Editor**,
speichere den Entwurf und öffne ihn erneut. Prüfe, ob Gutenberg den Block ohne
Wiederherstellungsaufforderung öffnet. Kontrolliere Linkziel, Tastaturfokus und
Hover-Verhalten in der Vorschau. Die statische Prüfung untersucht den exportierten
Code. Die WordPress-Installation bestimmt das tatsächliche Verhalten im Editor und Frontend.

## `validate_gb_block.py`

Zero-dependency static validator.

Checks include:

- Gutenberg block comment balance
- JSON parsing
- duplicate `uniqueId`
- common ID/CSS consistency hints
- `tagName` vs saved tag where determinable
- hard badge rule
- `href="#"`
- localhost URLs
- fixed legacy width warnings
- suspicious internal scrolling
- mixed 767/768 breakpoint warning
- selected external CDN warnings

This is not a WordPress parser and does not prove Gutenberg runtime compatibility.

Usage:

```bash
python tools/validate_gb_block.py path/to/file.html
python tools/validate_gb_block.py --strict path/to/new-file.html
```

## `validate_reference_library.py`

Checks the machine manifest, file presence, duplicate entries, unlisted reference HTML, and runs the static validator on every reference.

```bash
python tools/validate_reference_library.py
```

## Tests

```bash
python -m unittest discover -s tools -t .
```

## Complete package check

```bash
python tools/validate_all.py --installed
```

Runs all validator tests, the Child Theme validator, the reference validator,
and the installed-source version check. Runs all groups even if one fails and
returns a nonzero exit code if any group fails. Works independently of the
calling directory. Omit `--installed` for a standalone package without plugins.

`python tools/check_environment.py` compares the installed source headers with
`PROJECT-CONTEXT.md` without loading WordPress or accessing the database.
A mismatch requires review; it does not automatically update the snapshot.
Legacy reference warnings remain visible and are not promoted to runtime passes.

## Checks added in v3.1.2

`validate_gb_block.py` now detects malformed/truncated Gutenberg comments,
non-object JSON attributes, mismatched saved HTML closing tags and wrong
native Core classes. Classless unstyled blocks remain allowed. Pro wrappers
are not guessed from block names.

Structured styles are compared against CSS declarations for the same native
selector and media/supports/container/layer context, including descendant and
pseudo selectors. Common box shorthands, decimal minification and shortened
hex colors are normalized. Unsupported syntax/shorthand comparisons produce
warnings, which fail `--strict`; they are not silently declared equivalent.
Since v3.1.3, comparison also flags CSS-only declarations per selector and
responsive context as review warnings (rejected by --strict). Basic named/hex/RGB
colors and zero lengths are compared conservatively. This does not model the
browser cascade, inherited styles, CSS variables or mathematical equivalence. It does not replace Gutenberg/browser validation.

Manifest roots/entries must be objects, IDs and paths non-empty strings,
and reference files readable HTML within `references/`. Invalid input reports
an error with a nonzero exit code rather than crashing.

## Isolated typography browser check

```powershell
node tools/check_typography.cjs
```

Requires an available `playwright` Node package and Chromium. If necessary set
`PLAYWRIGHT_CHROMIUM_EXECUTABLE` to an existing Chrome executable. This optional
check is run explicitly; it is not part of the dependency-free Python suite.
It checks heading/paragraph/span size utilities and native class overrides at
1440, 768 and 390px. This is an isolated browser test, not a live WordPress test.

The Child Theme tests also verify that the current v0.4 ZIP matches its source.

## `inspect_plugin_features.py`

Read-only source inventory of all three plugins; no WordPress bootstrap, database,
configuration or network access.

```powershell
python tools/inspect_plugin_features.py --root C:/path/to/wordpress
python tools/inspect_plugin_features.py --root C:/path/to/wordpress --json
```

Lists metadata names/attributes/parents, tags from the inspected registration
files, GP module switches and Pro source defaults. Missing/malformed source
returns exit code 1. This is not an active block registry or save-markup validator;
legacy/PHP/filter registrations may be absent. Defaults are not live settings.
Snapshot: `docs/plugin-source-inventory.json`; guidance: `PLUGIN-FEATURES.md`.
Scanner regression tests run with the existing full suite.
