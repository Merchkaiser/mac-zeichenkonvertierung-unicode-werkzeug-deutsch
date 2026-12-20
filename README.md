# Ändere, welche Zeichen dein Mac tippt

Dieses Werkzeug ersetzt ausgewählte Tastaturzeichen beim Tippen durch andere Unicode-Zeichen. Normale Buchstaben können zum Beispiel zu Kapitälchen, mathematisch fetten Buchstaben, Script-Schrift oder Fullwidth-Zeichen werden.

Das Werkzeug läuft lokal auf macOS. Über ein kleines schwebendes Menü schaltest du Zeichenumwandlungen ein und aus. Das Tastaturlayout deines Macs musst du dafür nicht ändern.

## Schnellstart

### Das brauchst du

- Einen Mac mit macOS
- Den Swift-Compiler (`swiftc`). Falls er fehlt, installiere Apples Xcode Command Line Tools.
- Bedienungshilfe-Berechtigung für das Programm, mit dem du das Skript startest (Terminal oder Keyboard Maestro)
- Keyboard Maestro nur dann, wenn du die optionale Makrodatei verwenden möchtest

### Über Terminal ausprobieren

1. Lade diese beiden Dateien herunter und lege sie zusammen in einen Ordner:
   - `Full Keyboard Switch - KM PWL Part - Many Options - via Source File - Active TIL Cancelled or Timeout or Mac-Off - 11_12_26_01_03_86105.txt`
   - `SOURCE FOR SCRIPTS - BSPW KEYBOARD-SWITCHING - TO OTHER CHAR-TYPES - 11_12_26_01_03_86104.txt`
2. Öffne die Zuordnungsdatei und kopiere den Zuordnungstext. Standardmäßig liest das Skript den Inhalt der Zwischenablage.
3. Öffne Terminal. Tippe `zsh ` und ziehe dann die Skriptdatei aus dem Finder in das Terminalfenster. Drücke die Eingabetaste.
4. Wenn macOS fragt, erlaube Terminal den Bedienungshilfe-Zugriff. Falls keine Nachfrage erscheint und das Menü fehlt, öffne **Systemeinstellungen → Datenschutz & Sicherheit → Bedienungshilfen**, aktiviere Terminal und starte das Skript erneut.
5. Klicke auf die kleine Ⓚ-Schaltfläche am rechten Bildschirmrand. Aktiviere eine Zuordnung im Menü und tippe anschließend in einer beliebigen App.

Das Menü wird beim Start standardmäßig geöffnet. Die Zuordnungen sind zunächst ausgeschaltet. Wähle eine aus, bevor du sie ausprobierst.

### Das Ergebnis

Wenn die Kapitälchen-Zuordnung aktiv ist, wird aus `ABC` zum Beispiel `ᴀʙᴄ`. Das genaue Ergebnis hängt von der gewählten Zuordnung und den unterstützten Zeichen ab. Zeichen ohne passende Zuordnung bleiben unverändert.

## Die Dateien in diesem Repository

| Datei | Bedeutung |
| --- | --- |
| `Full Keyboard Switch - KM PWL Part - Many Options - via Source File - Active TIL Cancelled or Timeout or Mac-Off - 11_12_26_01_03_86105.txt` | Das Hauptprogramm. Es ist ein zsh-Skript, das eine kleine Swift-App erstellt und startet. |
| `SOURCE FOR SCRIPTS - BSPW KEYBOARD-SWITCHING - TO OTHER CHAR-TYPES - 11_12_26_01_03_86104.txt` | Die Zeichentabelle: Jede Zeile verbindet Originalzeichen mit den Zeichen, durch die sie ersetzt werden. |
| `(Optional) KBOARD-SWITCH.kmmacros.txt` | Ein optionaler Keyboard-Maestro-Makroexport. Darin stehen Pfade aus der ursprünglichen Einrichtung. Passe sie vor der Verwendung an deine Dateien an. |
| `mac-zeichenkonvertierung-unicode-werkzeug-deutsch-HTML-20261220T184503Z.html` | Eine eigenständige Webseite mit Erklärung und eingebetteten vollständigen Quelldateien. Du kannst sie lokal im Browser öffnen; sie benötigt weder dieses Repository noch eine Internetverbindung. |
| `LICENSE` | GNU General Public License, Version 3. |

## Werkzeug beenden

Klicke im schwebenden Menü auf **Quit** oder drücke das voreingestellte Tastenkürzel **Umschalt + Ctrl + Option + Command + 2**. Nach der voreingestellten Stunde endet die Sitzung ebenfalls automatisch. Das Menü-Tastenkürzel lautet **Umschalt + Ctrl + Option + Command + 1**.

## Andere Zuordnungen verwenden

Standardmäßig liest das Skript die Zuordnungen aus der Zwischenablage. Wenn es stattdessen eine Datei lesen soll, ändere die Einstellung `MappingSources...` am Anfang des Skripts: Ersetze `CBoard` durch `path=/voller/pfad/zu/deiner/zuordnungsdatei.txt`. Verwende den tatsächlichen Pfad auf deinem Mac und schreibe den Wert in eine Zeile.

Jede Zuordnungszeile hat dieses Format:

```text
⎣Originalzeichen:::::Ersatzzeichen⎤
```

Beide Seiten müssen gleich viele Zeichen enthalten. Zum Beispiel ersetzt `⎣012:::::₀₁₂⎤` die Zeichen `0`, `1` und `2` durch `₀`, `₁` und `₂`.

## Fehler beheben

- **Das Menü erscheint nicht:** Prüfe, ob du macOS verwendest und Terminal oder Keyboard Maestro die Bedienungshilfe-Berechtigung erteilt hast. Starte das Skript erneut.
- **Es wurden keine Zuordnungen gefunden:** Kopiere gültige Zuordnungszeilen vor dem Start in die Zwischenablage oder verweise `MappingSources...` auf eine Zuordnungsdatei. Prüfe die Zeichen `⎣...:::::...⎤` und ob beide Seiten gleich viele Zeichen enthalten.
- **Eine Zuordnung lässt sich nicht aktivieren:** Eine andere aktive Zuordnung verwendet mindestens eines derselben Originalzeichen. Schalte die andere Zuordnung zuerst aus.
- **Das optionale Makro findet Dateien nicht:** Ändere die Dateipfade im Makroexport so, dass sie zu deinem Speicherort passen.

## Was das Skript auf deinem Mac macht

Das Skript erstellt eine Swift-App unter `~/Library/Application Support/Character Conversion/`. Mit der Bedienungshilfe-Berechtigung kann diese App Tastatureingaben lesen und zugeordnete Zeichen ersetzen. Laut Skript werden keine Daten nach außen gesendet. Beende es über **Quit**, wenn du keine Zeichenumwandlung mehr möchtest.

## Lizenz

GNU General Public License, Version 3. Siehe `LICENSE`.
