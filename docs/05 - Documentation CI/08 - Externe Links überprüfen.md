# Externe Link-Validierung

Die bisherige CI-Pipeline überprüft ausschließlich interne Links und Referenzen auf lokal vorhandene Dateien und Bilder.

In dieser Dokumentation finden sich aber auch zahlreiche Verweise auf externe Websites, z. B. die offizielle Kubernetes-Doku oder andere GitHub-Repositories. Auch diese Links können im Laufe der Zeit ungültig werden, ohne dass Änderungen an den Quelldokumenten vorgenommen wurden.

Darum erweitern wir unsere automatisierte Qualitätssicherung um eine regelmäßige Prüfung externer Verlinkungen. Diese externe Linkvalidierung soll unabhängig von der bisherigen CI-Pipeline sein und nicht zu einem Verhindern eines Merge führen. Die Prüfung soll lediglich eine Warnung produzieren.

## Neuen Feature-Branch anlegen

Da unser Hauptbranch inzwischen durch ein Repository Ruleset geschützt ist, müssen wir diese Erweiterung in einem separaten Feature-Branch entwickeln.

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/external-link-validation
```

Damit wenden wir den gerade eingerichteten Entwicklungsprozess jetzt selbst an. Höhö. :-D

## Zweite Lychee-Konfiguration

Die bisherige Konfigurationsdatei `lychee.toml` bleibt unverändert.

Für die externe Linkvalidierung legen wir im Hauptverzeichnis des Repositories eine zusätzliche Konfigurationsdatei namens `lychee-external.toml` an.

```bash
vi lychee-external.toml
```

```toml
# Lychee configuration for external link validation
# Homelab Documentation Quality Assurance

offline = false

# Check HTTP and HTTPS links only
scheme = ["http", "https"]

# Exclude private networks and localhost
exclude_all_private = true
```

Hierbei bedeuten:

|Parameter|Bedeutung|
|---|---|
|`offline = false`|Erlaubt Netzwerkzugriffe|
|`scheme`|Beschränkt die Prüfung auf HTTP und HTTPS|
|`exclude_all_private`|Schließt private IP-Adressbereiche, Loopback- und Link-Local-Adressen aus|

Der letzte Parameter ist für mein Homelab wichtig, da in meiner Kubernetes-Doku auch URLs zu lokal betriebenen Anwendungen stehen.

So soll `http://localhost:9000` nicht als ungültige Referenz gewertet werden, nur weil die Mealie-Anwendung zum Zeitpunkt der Prüfung nicht läuft oder vom GitHub-Runner aus natürlich nicht erreichbar ist.

## Lokaler Funktionstest

Bevor wir einen weiteren GitHub-Actions-Workflow einrichten, überprüfen wir die neue Konfiguration zunächst lokal.

Mit dem Parameter `--config` können wir Lychee mitteilen, welche Konfigurationsdatei anstelle der standardmäßigen `lychee.toml` verwendet werden soll.

```bash
lychee --config lychee-external.toml --verbose 'README.md' 'docs/**/*.md'
```

Die Ausgabe enthält zahlreiche Meldungen vom Typ `EXCLUDED`, da diesmal sämtliche lokalen Dateiverweise bewusst von der Prüfung ausgeschlossen werden.

Unser erster Test war auf Anhieb erfolgreich:

```
🔍 277 Total (in 1s 459ms) 🔗 89 Unique
✅ 21 OK 🚫 0 Errors 👻 256 Excluded
```

Alle 21 geprüften externen Linkverweise sind gültig. Zusätzliche Ausnahmeregeln für einzelne externe Webseiten sind zu diesem Zeitpunkt nicht erforderlich.

## Einrichtung eines zweiten GitHub-Actions-Workflows

Wir legen darum jetzt innerhalb des bereits vorhandenen Workflow-Verzeichnisses eine zweite YAML-Datei an.

```bash
vi .github/workflows/external-link-validation.yaml
```
Der Inhalt ist sehr ähnlich zu der ersten:
```yaml
name: External Link Validation

on:
  schedule:
    - cron: '0 0 * * 1'
  workflow_dispatch:

permissions:
  contents: read

jobs:
  external-link-check:
    name: Validate External Links
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v6
        with:
          persist-credentials: false

      - name: Validate external links
        uses: lycheeverse/lychee-action@v2.9.0
        with:
          args: --config lychee-external.toml --verbose --no-progress 'README.md' 'docs/**/*.md'
          fail: true
          failIfEmpty: true
          jobSummary: true
```

Neu sind hier der Trigger `schedule` und die explizite Angabe der zu verwendenden Lychee-Konfigurationsdatei.

## Zeitgesteuerte Ausführung mit Cron

Da sich externe Webseiten unabhängig von unserem Repository verändern können, ist es sinnvoll, diese Prüfung regelmäßig auszuführen.

GitHub Actions unterstützt hierfür eine Zeitsteuerung mittels Cron-Syntax.

```yaml
on:
  schedule:
    - cron: '0 0 * * 1'
```

Ein Cron-Ausdruck besteht aus fünf Feldern:

```
┌───────────── Minute        (0–59)
│ ┌─────────── Stunde        (0–23)
│ │ ┌───────── Tag im Monat  (1–31)
│ │ │ ┌─────── Monat         (1–12)
│ │ │ │ ┌───── Wochentag     (0–6, Sonntag = 0)
│ │ │ │ │
0 0 * * 1
```

Das Sternchen steht dabei für alle möglichen Werte des jeweiligen Feldes.

Diese Konfiguration bedeutet somit: Jeden Montag um 00:00 Uhr UTC.

Das entspricht in unserer Zeitzone: 01:00 Uhr MEZ bzw. 02:00 Uhr MESZ

GitHub führt zeitgesteuerte Workflows auf dem Default-Branch des Repositories aus. Bei hoher Auslastung der GitHub-Infrastruktur kann sich die Ausführung etwas verzögern.

Weitere Informationen gibt's in der [offiziellen GitHub-Dokumentation zu Workflow-Triggern](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule).

## Manuelle Ausführung

Neben der zeitgesteuerten Ausführung konfigurieren wir zusätzlich den bereits bekannten Trigger `workflow_dispatch`.

Damit kann die externe Linkvalidierung jederzeit manuell gestartet werden, beispielsweise nachdem eine größere Anzahl neuer externer Links in die Dokumentation aufgenommen wurde.

Dazu wählen wir nach dem Merge unter GitHub Actions den Workflow „External Link Validation“ aus und klicken auf „Run workflow“.

## Öffentlicher CI-Status

Auch für den zweiten Workflow können wir einen Status-Badge in der `README.md` hinterlegen.

```markdown
![External Link Validation](https://github.com/inthey2k/homelab/actions/workflows/external-link-validation.yaml/badge.svg?branch=main)](https://github.com/inthey2k/homelab/actions/workflows/external-link-validation.yaml)
```

Im Gegensatz zum Badge unserer internen Dokumentationsprüfung verwenden wir hier keinen Filter für den Event-Typ, da sowohl zeitgesteuerte als auch manuell gestartete Workflow-Ausführungen berücksichtigt werden sollen.

Damit können wir die Ergebnisse beider Prüfungen unabhängig voneinander öffentlich sichtbar machen.

## Integration in den Entwicklungsprozess

Die neue Konfigurationsdatei, die Workflow-Definition und die zugehörige Dokumentation (die Du jetzt gerade liest) werden gemeinsam über einen Pull Request in den main-Branch übernommen.

Unser bereits eingerichtetes Quality Gate überprüft dabei automatisch die Integrität der neu hinzugekommenen Dokumentation.

Die externe Linkvalidierung selbst wird bewusst nicht als verpflichtender Status-Check in das Repository Ruleset aufgenommen.
