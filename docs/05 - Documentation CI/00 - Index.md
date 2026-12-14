# Documentation CI – Automatisierte Qualitätssicherung

Ich verwender zur Dokumentation meines Homelabs jetzt Obisidian, statt die md-Datei endlos lange in IntelliJ weiterzuschreiben. Ziel ist, das Docs-as-Code-Prinzip anzuwenden und  das ganze über GitHub zu versionieren und veröffentlichen.

Zur Sicherung der Integrität der Dokumentation auch bei zukünftigen Änderungen, richte ich eine automatisierte QS ein. Quasi als Meta-Übung für einen CI-Workflow.

Ich verwende dazu den Open-Source-Link-Checker [Lychee](https://github.com/lycheeverse/lychee), der sowohl lokal auf dem MacBook als auch innerhalb einer GitHub-Actions-Pipeline ausgeführt werden kann.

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