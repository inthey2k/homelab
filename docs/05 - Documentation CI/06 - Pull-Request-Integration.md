# Pull-Request-Integration

Bisher haben wir Änderungen an unserem Repository direkt committet und nach GitHub gepusht.

In einem professionellen Umfeld werden Änderungen aber zunächst in separaten Branches vorgenommen und anschließend über einen Pull Request in den main-Branch übernommen.

GitHub Actions kann auch auf Ereignisse innerhalb solcher Pull Requests reagieren.

## Trigger in unserem GitHub-Actions-Workflow

In unserer Workflow-Definition `.github/workflows/documentation-ci.yaml` haben wir bereits drei unterschiedliche Trigger konfiguriert:

```yaml
on:
  push:
  pull_request:
  workflow_dispatch:
```

Damit wird die CI-Pipeline nicht nur durch Pushes ausgelöst, sondern auch bei bestimmten Ereignissen innerhalb eines Pull Requests.

Für unsere Tests sind insbesondere zwei dieser Ereignisse relevant:

| Ereignis | Bedeutung |
|---|---|
| `opened` | Ein neuer Pull Request wird angelegt |
| `synchronize` | Der Quellbranch eines bestehenden Pull Requests wird durch weitere Commits aktualisiert |

Diese Ereignisse werden beim Trigger `pull_request` standardmäßig berücksichtigt.

## Pull Request anlegen

Für den Funktionstest verwenden wir unseren bereits vorhandenen Branch:

```text
test/documentation-ci-breaking-things
```

Dieser enthält zu diesem Zeitpunkt noch die Markdown-Datei mit den absichtlich ungültigen Referenzen.

In GitHub legen wir also einen Pull Request mit folgenden Einstellungen an:

| Einstellung | Wert |
|---|---|
| Base branch | `main` |
| Compare branch | `test/documentation-ci-breaking-things` |

Der Base Branch ist der Zielbranch, in den die Änderungen übernommen werden sollen. Der Compare Branch enthält die Änderungen.

Der Pull Request ist übrigens öffentlich einsehbar: [Pull Request #1 – Testing an error in the CI detection of broken links](https://github.com/inthey2k/homelab/pull/1)

## Automatische Validierung beim Anlegen

Direkt nach dem Anlegen des Pull Requests wird ein weiterer Workflow-Durchlauf gestartet.

Da der Testbranch zu diesem Zeitpunkt noch die fehlerhaften Verlinkungen enthält, schlägt auch dieser Durchlauf fehl.

Der Fehler wird nicht nur unter GitHub Actions angezeigt, sondern auch direkt live auf der Seite des Pull Requests.

Damit können wir bereits vor dem Merge erkennen, ob die vorgesehenen Änderungen unsere Qualitätsanforderungen erfüllen.

## Aktualisierung eines bestehenden Pull Requests

Ein Pull Request bezieht sich nicht nur auf den Stand des Branches zum Zeitpunkt seiner Erstellung.

Wenn wir weitere Commits in den Quellbranch pushen, wird der bestehende Pull Request automatisch aktualisiert.

Wir korrigieren nun die ungültigen Referenzen in unserer Testdatei, committen die Änderungen und pushen diese erneut.

Dabei werden zwei separate Workflow-Durchläufe ausgelöst:

- Durch das `push`-Ereignis, weil ein neuer Commit nach GitHub gepusht wurde.
- Durch das `pull_request`-Ereignis vom Typ `synchronize`, weil der Quellbranch eines bestehenden Pull Requests aktualisiert wurde.

Beide Workflow-Ausführungen waren nach der Korrektur erfolgreich.

## Warum werden zwei Workflows ausgeführt?

Genau genommen sind es nicht zwei unterschiedliche Workflows, sondern zwei separate Ausführungen derselben Workflow-Definition.

Die beiden Trigger sind unabhängig voneinander konfiguriert.

Ein Push kann auch dann eine Validierung auslösen, wenn für den betreffenden Branch noch kein Pull Request existiert.

Die Pull-Request-Validierung berücksichtigt dagegen den Kontext der beabsichtigten Übernahme in den Zielbranch. Bei einem regulären, mergebaren Pull Request wird dabei standardmäßig der von GitHub erzeugte temporäre Merge-Stand geprüft.

Auf diese Weise erkennt die Pull-Request-Validierung auch Probleme, die erst durch das Zusammenführen der Änderungen mit dem Zielbranch entstehen.

## Quality Gate

Die neue CI-Pipeline wird inzwischen in beiden Situationen automatisch ausgeführt:

- Beim Push von Änderungen in einen Branch.
- Beim Anlegen oder Aktualisieren eines Pull Requests.

Das Ergebnis der Qualitätsprüfung ist schon direkt am Pull Request sichtbar.

Allerdings heißt ein fehlgeschlagener Status-Check nicht zwingend, dass der Pull Request nicht gemerged werden kann.

Darum müssen wir GitHub zusätzlich sagen, dass eine erfolgreiche Validierung eine verbindliche Voraussetzung für den Merge ist.

Das geht mit einem Repository Ruleset, mit dem wir den main-Branch schützen und die CI-Pipeline als verpflichtendes Quality Gate einrichten. Siehe nächster Abschnitt.