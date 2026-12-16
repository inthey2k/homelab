# Lokale Linkvalidierung

Bevor wir eine automatisierte Pipeline in GitHub einrichten, testen wir zuerst lokal, ob alle Links in unserer Dokumentation gültig sind.

## Erster Funktionstest

Im Hauptverzeichnis des homelab-Repositories führen wir folgendes Kommando aus:

```bash
lychee --offline --verbose 'README.md' 'docs/**/*.md'
```

### Bedeutung der Parameter

|Parameter|Funktion|
|---|---|
|`--offline`|Beschränkt die Prüfung auf lokale Datei- und Bildverweise|
|`--verbose`|Erweiterte Ausgabe der Prüfergebnisse|
|`README.md`|Prüfung der README im Hauptverzeichnis|
|`docs/**/*.md`|Rekursive Prüfung der Markdown-Dateien im Dokumentationsverzeichnis|

## Ergebnis des ersten Tests

```
🔍 249 Total (in 6ms) 🔗 64 Unique
✅ 239 OK 🚫 0 Errors 👻 10 Excluded
```

Alle 239 geprüften Links sind gültig. Die zehn ausgeschlossenen Links zeigen auf externe Websites (kubernetes.io, docker.com und github.com) oder lokale URLs (localhost:9000), die im Offline-Modus bewusst ignoriert werden sollen. Um die kümmern wir uns später in [Abschnitt 8](08%20-%20Externe%20Links%20&uuml;berpr&uuml;fen.md).

## Konfigurationsdatei 'lychee.toml'

Damit lokal und später auch in der CI-Pipeline dieselben Prüfregeln gelten, legen wir im Hauptverzeichnis des Repositories eine Datei namens `lychee.toml` an.

Die enthält vorerst nur diesen einen Hinweis:
```bash
# Lychee configuration for the Homelab repository
# Documentation Quality Assurance

# Check local file and image references only
offline = true
```

Lychee liest diese Datei automatisch ein. Wir können dadurch künftig auf den Parameter `--offline` verzichten:

```bash
lychee --verbose 'README.md' 'docs/**/*.md'
```

Der erneute Test liefert dasselbe erfolgreiche Ergebnis.

## Läuft

Die lokale Linkvalidierung funktioniert. Die zentrale Konfiguration bildet die Grundlage für die anschließende Automatisierung mit GitHub Actions.