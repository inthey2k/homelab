# GitHub Automation – Continuous Integration

Nachdem die lokale Validierung der Markdown-Links mit Lychee funktioniert, kann man diese Prüfung jetzt in GitHub mit "Actions" automatisieren. 

Damit können wir bei bestimmten Ereignissen innerhalb unseres Repositories automatisch Prozesse ausführen lassen, ohne einen eigenen Build-Server betreiben zu müssen. Eine solche automatische Prüfung bei Änderungen am Repository ist Bestandteil einer *Continuous Integration* (CI).

## Einrichtung eines Workflows

GitHub sucht innerhalb des Repositories im Verzeichnis `.github/workflows/` nach Workflow-Definitionen im YAML-Format.

Wir legen also dieses Verzeichnis im Hauptverzeichnis unseres Repositories, und darunter die YAML-Datei an:

```bash
mkdir -p .github/workflows
vi .github/workflows/documentation-ci.yaml
```

Analog zu den Kubernetes-Manifesten beschreibt auch dieses YAML deklarativ, was das System für uns tun soll.

```yaml
name: Documentation CI

on:
  push:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  link-check:
    name: Validate Markdown Links
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v6
        with:
          persist-credentials: false

      - name: Validate documentation
        uses: lycheeverse/lychee-action@v2.9.0
        with:
          args: --verbose --no-progress 'README.md' 'docs/**/*.md'
          fail: true
          failIfEmpty: true
          jobSummary: true
```

## Aufbau der Workflow-Definition

### Trigger

Unter `on` definiert man, welche Ereignisse den Workflow auslösen sollen.

- `push` – Bei einem Push in das Repository
- `pull_request` – Bei bestimmten Ereignissen eines Pull Requests, beispielsweise beim Anlegen oder Aktualisieren
- `workflow_dispatch` – Für einen **manuellen** Start über GitHub

### Berechtigungen

Mit `permissions.contents: read` beschränken wir die Berechtigungen des Workflow-Tokens auf nur **lesenden** Zugriff auf das Repository. Für eine Linkvalidierung sind ja auch keine Schreibrechte erforderlich.

### Jobs und Runner

Unter `jobs` werden die auszuführenden Jobs definiert. Unser Workflow besteht zunächst nur aus dem einen Job namens `link-check`.

Mit `runs-on: ubuntu-latest` legen wir fest, dass GitHub für diesen Job einen Ubuntu-Runner bereitstellt.

Man benötiget also weder einen eigenen Linux-Server noch einen permanent laufenden Build-Server. Nice!

### Steps und Actions

Ein Job besteht aus einzelnen Arbeitsschritten (`steps`), die nacheinander ausgeführt werden.

Wir verwenden zwei bereits existierende GitHub Actions:

- [actions/checkout](https://github.com/actions/checkout) – Checkt den Inhalt unseres Repositories auf dem Runner aus.
- [lycheeverse/lychee-action](https://github.com/lycheeverse/lychee-action) – Führt die Linkvalidierung mit Lychee durch.

Mit `uses` geben wir die zu verwendende Action (also den Aufruf des Tools) und deren Version an. Mit `with` übergeben wir die jeweiligen Parameter (s.u.).
### Parameter der Lychee-Action
Die vier Parameter, die die Action mit `with`erhält, sind:

| Parameter     | Bedeutung                                                                                                   |
| ------------- | ----------------------------------------------------------------------------------------------------------- |
| `args`        | CLI-Argumente für Lychee, genau wie bei dem lokalen Aufruf                                                  |
| `fail`        | Der Workflow soll bei erkannten Linkfehlern fehlschlagen                                                    |
| `failIfEmpty` | Die Prüfung soll auch fehlschlagen, wenn gar keine Links gefunden werden (mal schauen, ob sich das bewährt) |
| `jobSummary`  | Erstelle am Ende eine Ergebniszusammenfassung auf GitHub                                                    |
Die bereits lokal getestete Konfigurationsdatei `lychee.toml` liest auch der Runner ein. Damit gelten lokal und innerhalb der CI-Pipeline praktischerweise dieselben Prüfregeln.

## Veröffentlichung des Workflows

Wir fügen die neuen Konfigurationsdateien unserem Git-Repository hinzu, committen diese und pushen sie nach GitHub.

```bash
git add .github/workflows/documentation-ci.yaml lychee.toml
git commit -m "Introducing a link validation for a GitHub automation, using 'lychee'"
git push
```

GitHub erkennt die Workflow-Definition und startet aufgrund des Push-Ereignisses automatisch die erste Ausführung.

## Erster erfolgreicher Durchlauf

Unter dem Reiter [Actions](https://github.com/inthey2k/homelab/actions) des Repositories kann man live die Ausführungen der Workflows beobachten.

Der [erste Workflow-Durchlauf](https://github.com/inthey2k/homelab/actions/runs/49317008115) war auf Anhieb erfolgreich.

- Workflow: Documentation CI
- Job: Validate Markdown Links
- Branch: main
- Trigger: push
- Gesamtlaufzeit: 13 Sekunden
- Ergebnis: Success

## Vorteile der unabhängigen Ausführungsumgebung

Neben der eigentlichen Automatisierung bringt die Ausführung unter Linux einen weiteren Vorteil mit sich.

Das Dateisystem unterscheidet dort im Gegensatz zu einer typischen macOS-Installation zwischen Groß- und Kleinschreibung. Dadurch kann Lychee auch fehlerhafte Dateiverweise erkennen, die bei einer lokalen Prüfung auf dem MacBook möglicherweise unbemerkt bleiben.

Außerdem wird nur der Stand des Repositories geprüft, der tatsächlich in Git eingecheckt wurde. Lokal vorhandene, aber nicht eingecheckte Dateien können somit keine fehlenden Referenzen verdecken.
## Geschafft!

Unsere Dokumentation wird nun bei Änderungen am GitHub-Repository automatisch validiert.

Damit haben wir eine erste funktionierende CI-Pipeline zur automatisierten Qualitätssicherung der Dokumentation.

Ob die Pipeline tatsächlich zuverlässig auf Fehler reagiert, prüfen wir noch mit gezielten Positiv- und Negativtests (Siehe Abschnitt [05 - Tests](05%20-%20Tests.md)).
