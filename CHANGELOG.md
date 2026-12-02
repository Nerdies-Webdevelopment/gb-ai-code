# Änderungsverlauf

## 3.2.1 – Blockvalidierung (02.12.2026)

- Deklarierte HTML-Attribute werden am gespeicherten Blockelement geprüft. Bei verlinkten Medien werden Bild und Link getrennt ausgewertet.
- Der CSS-Vergleich unterscheidet Pseudoklassen am Block von Pseudoklassen an seinen Nachfahren.
- Verschachtelte native Bedienelemente in Links und Buttons werden mit Zeile und Spalte gemeldet.
- Regressionstests und eine PowerShell-Anleitung in `tools/README.md` ergänzt.

## 18.09.2026 – Plugin-Erweiterung des Pakets 3.2.0

- GenerateBlocks 2.4.1, Pro 2.7.1 und GP Premium 2.5.6 lokal untersucht.
- Fünf Skills für Navigation, Forms, Overlays/Conditions, globale Styles und GP Premium.
- Dynamic Tags, Pagination, Leerzustände und Meta-/Options-Repeater ergänzt.
- Lesender Plugin-Scanner, portabler Quellinventar-Bericht und Fehlertests ergänzt.
- Routing und Abhängigkeiten dokumentiert; keine Plugin-/Theme-Änderungen,
  Aktivierung von Website-Funktionen oder behauptete Runtime-Validierung.

## 3.2.0 – portables WordPress-Projektpaket

- Vollständige deutsche README mit Abhängigkeiten, Installation und Nutzung.
- Paketordner automatisch erkennen; Sync-Ziele in einer separaten lokalen Konfiguration.
- Einrichtungscheck mit optionalem Windows-Start und Basis-/Vollprofil für Plugins.
- Native Beispiel-Anleitung für beliebige Website-Unterordner exportieren.
- GitHub-Prüfungen unter Windows/Linux, Schutz vor lokalen Dateien im Repository.
- Windows-Kurzpfade normalisieren; Screenshot als Beispielansicht in der README.
- Komplexe dekorative Referenzformen als native Shapes mit Inline-SVG umsetzen.
- Repository bereinigt: ein Änderungsverlauf, Installation zentral in der README,
  nur aktuelle Download-ZIPs; veraltete Dokumente und Archive entfernt.

Child Theme weiterhin 0.4. Die Bereinigung ändert keine Block- oder Theme-Funktionen.

## 3.1.3

- Gesamtpaket-ZIP mit SHA-256 und reproduzierbarem Build aus dem Dateiinventar.
- Synchronisierung mit Konfliktprüfung, Sicherungen und Wiederherstellung nach Abbrüchen.
- CSS-Abgleich in beide Richtungen und getrennte Downloads für Paket und Theme.

## 3.1.2

- Strengere Prüfungen von Blockkommentaren, HTML, IDs, CSS und Referenzmanifest.
- Child Theme 0.4 mit korrigierter Typografie und zusätzlichen Prüfungen.

## 3.1.1

- Versionsprüfung der installierten Quellen, gemeinsame Prüfroutine und parallele Paketpflege.

## 3.0 und 2.0

- Projektregeln, spezialisierte Skills, Referenzen und Validierung aufgebaut.
- Paket für die Ablage im WordPress-Hauptordner strukturiert.

Ausführliche frühere Dokumente und Archive sind in der Git-Historie erhalten.
