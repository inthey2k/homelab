# Installation von Lychee

Lychee ist ein in Rust geschriebener Open-Source-Link-Checker, der interne und externe Verlinkungen in Markdown- und HTML-Dateien automatisiert überprüfen kann.

Das Projekt wird auf [GitHub](https://github.com/lycheeverse/lychee) entwickelt.

## Installation unter macOS

Die Installation erfolgt wie gewohnt über Homebrew:

```bash
Saschas-MacBook-Pro:homelab sascha$ brew install lychee
==> Downloading Homebrew API data
✔︎ JSON API packages.arm64_golden_gate.jws.json                                                                                                                                           Downloaded   17.4MB/ 17.4MB
==> Downloading bottle manifests
✔︎ Bottle Manifest lychee (0.24.2)                                                                                                                                                        Verified     14.6KB/ 14.6KB
==> Fetching downloads for: lychee
✔︎ Bottle lychee (0.24.2)                                                                                                                                                                 Downloaded    8.1MB/  8.1MB
==> Pouring lychee--0.24.2.arm64_golden_gate.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/lychee/0.24.2: 9 files, 24.1MB
```

Anschließend kann die installierte Version überprüft werden:

```bash
Saschas-MacBook-Pro:homelab sascha$ lychee --version
lychee 0.24.2
```

Lychee steht damit als Kommandozeilenwerkzeug zur Verfügung und kann unabhängig von Obsidian verwendet werden.

Für die spätere Integration in unsere CI-Pipeline existiert zudem eine eigene GitHub Action.