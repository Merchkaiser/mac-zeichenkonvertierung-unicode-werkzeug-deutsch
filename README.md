# Mac-Zeichenkonvertierung: Vollständige Unicode-Zeichenstile für macOS

Ein vollständiges macOS-Zeichenkonvertierungswerkzeug für Kapitälchen, Hochstellung, Tiefstellung, mathematische Alphabete, Script, Fraktur, Doublestruck, Sans-serif, Monospace und Fullwidth-Text.

## Funktionen

- Schwebendes Zuordnungsmenü
- Konfliktsichere Zeichenzuordnungsauswahl
- Globale Umschalt- und Beenden-Tastenkürzel
- Laufzeitkonfiguration ohne erneute Swift-Kompilierung
- 100 Prozent lokale Zeichenkonvertierung
- Vollständige Zeichenquellzuordnungen
- Optionales Keyboard-Maestro-Makro

## Dateien

- `Full Keyboard Switch - KM PWL Part - Many Options - via Source File - Active TIL Cancelled or Timeout or Mac-Off - 11_12_26_01_03_86105.txt` — vollständige macOS-zsh- und Swift-Implementierung
- `SOURCE FOR SCRIPTS - BSPW KEYBOARD-SWITCHING - TO OTHER CHAR-TYPES - 11_12_26_01_03_86104.txt` — vollständige Zeichenquellzuordnungen
- `(Optional) KBOARD-SWITCH.kmmacros.txt` — optionaler Keyboard-Maestro-Makroexport
- `mac-zeichenkonvertierung-unicode-werkzeug-deutsch-HTML-20261220T184503Z.html` — eigenständige offlinefähige HTML-Produktseite
- `CHANGELOG.md` — Versionshistorie
- `CONTRIBUTING.md` — Mitwirkungsinformationen
- `LICENSE` — GNU General Public License v3.0

## Voraussetzungen

- macOS
- Swift-Compiler (`swiftc`)
- macOS-Bedienungshilfe-Berechtigung
- Keyboard Maestro für den optionalen Makroablauf

## Start

Terminal öffnen und ausführen:

```zsh
zsh "/Pfad/zu/Full Keyboard Switch - KM PWL Part - Many Options - via Source File - Active TIL Cancelled or Timeout or Mac-Off - 11_12_26_01_03_86105.txt"
```

Bei Aufforderung die macOS-Bedienungshilfe-Berechtigung erteilen. Das Werkzeug öffnet ein schwebendes Menü und bleibt aktiv, bis es abgebrochen, beendet oder beendet wird.

## Konfiguration

Das Skript akzeptiert Laufzeitvariablen für Zuordnungsquellen, Zeilenfilter, Tastenkürzel, Button-Erscheinungsbild und Menü-Erscheinungsbild. `MappingSources` unterstützt direkten Text, Zwischenablage, Keyboard-Maestro-Variablen sowie Datei- und Ordnerpfade.

## Zuordnungsformat

Zuordnungen verwenden diese Struktur:

```text
⎣ORIGINAL:::::REPLACEMENT⎤
```

Jedes Quellzeichen muss genau einem Ersatzzeichen entsprechen. Die Konfliktprüfung verhindert die gleichzeitige Aktivierung überlappender Zuordnungen.

## Ausgabe

Das Skript kompiliert eine lokale Zeichenkonvertierungsanwendung, öffnet ein schwebendes Menü und verarbeitet Tastatureingaben nur bei aktiven Zuordnungen.

## Lizenz

GNU General Public License v3.0.
