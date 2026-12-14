# Documentation CI – Automatisierte Qualitätssicherung

Ich verwende zur Dokumentation meines Homelabs jetzt Obisidian, statt die md-Datei endlos lange in IntelliJ weiterzuschreiben. Ziel ist, das Docs-as-Code-Prinzip anzuwenden und  das ganze über GitHub zu versionieren und veröffentlichen.

Zur Sicherung der Integrität der Dokumentation auch bei zukünftigen Änderungen, richte ich eine automatisierte QS ein. Quasi als Meta-Übung für einen CI-Workflow.

Ich verwende dazu den Open-Source-Link-Checker [Lychee](https://github.com/lycheeverse/lychee), der sowohl lokal auf dem MacBook als auch innerhalb einer GitHub-Actions-Pipeline ausgeführt werden kann.
## Inhalt

- [01 - Lychee Installation](01%20-%20Lychee%20Installation.md)
- [02 - Lokale Linkvalidierung](02%20-%20Lokale%20Linkvalidierung.md)
- [03 - GitHub Automation](03%20-%20GitHub%20Automation.md)
- [04 - Öffentlicher CI-Status](04%20-%20%C3%96ffentlicher%20CI-Status.md)
- [05 - Positiv- und Negativtests](05%20-%20Tests.md)
- [06 - Pull-Request-Integration](06%20-%20Pull-Request-Integration.md)
- [07 - Branch Protection und Quality Gate](07%20-%20Branch%20Protection%20und%20Quality%20Gate.md)
- [08 - Externe Links überprüfen](08%20-%20Externe%20Links%20&uuml;berpr&uuml;fen.md)
## Ziele

- Automatisierte Prüfung interner Markdown-Links
- Erkennung fehlender Bilder und Screenshots
- Reproduzierbare Prüfung per zentraler Konfigurationsdatei
- Automatische Ausführung bei Pushes und Pull Requests
- Nachweis der Funktionalität durch Positiv- und Negativtests
- Öffentliche Anzeige des CI-Status in der README.md

## Verwendete Technologien

- Markdown
- Obsidian
- Git und GitHub
- Homebrew
- Lychee
- TOML
- YAML
- GitHub Actions