# Positiv- und Negativtests

Die CI-Pipeline ist jetzt eingerichtet und funktioniert. Damit wissen wir allerdings zunächst nur, dass die Pipeline bei einer fehlerfreien Dokumentation keinen Fehler meldet.

Wir sollten auch überprüfen, ob sie tatsächlich ungültige Verlinkungen erkennt und den Workflow in diesem Fall zuverlässig fehlschlagen lässt.

Dazu führen wir einen Negativtest und einen anschließenden Positivtest durch.

## Separaten Testbranch anlegen

Die funktionierende Dokumentation im main-Branch möchte ich nicht absichtlich beschädigen, darum lege ich einen separaten Git-Branch für die Tests an.

```bash
git switch -c test/documentation-ci-breaking-things
```

Alle nachfolgenden Änderungen werden zunächst ausschließlich in diesem Branch vorgenommen.

## Negativtest

Wir legen innerhalb des Dokumentationsverzeichnisses eine zusätzliche Markdown-Datei an, in der wir absichtlich zwei ungültige Referenzen hinterlegen.

Dabei testen wir beide Arten von Verlinkungen, die unsere CI-Pipeline überprüfen soll:

- Einen Link auf ein nicht existierendes Markdown-Dokument.
- Eine Referenz auf eine nicht existierende Bilddatei.

Der Inhalt der Testdatei könnte z. B. so aussehen:

```markdown
# Documentation CI – Negative Test

This file intentionally contains broken references
to verify the functionality of the CI pipeline.

## Broken Markdown link

[Non-existing document](does-not-exist.md)

## Broken image reference

![Missing screenshot](../images/does-not-exist.png)
```

### Lokale Validierung

Zuerst führen wir die Prüfung wie gewohnt lokal auf dem MacBook aus.

```bash
lychee --verbose 'README.md' 'docs/**/*.md'
```

Lychee erkennt die ungültigen Referenzen und meldet entsprechende Fehler.

Interessant ist für unsere Automatisierung insbesondere der Exit-Code des Prozesses. Diesen können wir unmittelbar nach dem Aufruf ausgeben lassen:

```bash
echo $?
```

Ein Exit-Code ungleich 0 signalisiert, dass die Prüfung nicht erfolgreich war. Ergebnis: 2. Also "richtig".

### Validierung in GitHub Actions

Nun committen wir die absichtlich fehlerhafte Markdown-Datei und pushen den Testbranch nach GitHub.

Beim erstmaligen Push eines neuen Branches können wir mit der Option `-u` gleichzeitig den zugehörigen Upstream-Branch konfigurieren:

```bash
git push -u origin test/documentation-ci-breaking-things
```

Durch das Push-Ereignis wird automatisch unser Workflow „Documentation CI“ gestartet.

Wie erwartet schlägt dieser fehl.

Der fehlgeschlagene Workflow ist hier öffentlich einsehbar:

[Documentation CI #3 – Negativtest](https://github.com/inthey2k/homelab/actions/runs/49318565994)

GitHub meldet:

```console
Process completed with exit code 2.
```

Zusätzlich erhalte ich eine E-Mail-Benachrichtigung von GitHub über den fehlgeschlagenen Workflow. 

Der Status-Badge in der README.md bleibt weiterhin grün, da er ausschließlich Push-Workflows des main-Branches berücksichtigt.

## Positivtest

Nachdem nachgewiesen ist, dass die Pipeline solche Fehler erkennt, korrigieren wir die ungültigen Links.

Anstelle der nicht existierenden Dateien referenzieren wir jetzt tatsächlich vorhandene Dateien innerhalb unserer Dokumentation.

```markdown
# Documentation CI – Positive Test

This file contains valid references to verify
that the CI pipeline succeeds after fixing broken links.

## Valid Markdown link

[Chapter Index](00%20-%20Index.md)

## Valid image reference

![Homarr Startseite](../images/Homarr-Startseite.png)
```

### Erneute lokale Validierung

```bash
lychee --verbose 'README.md' 'docs/**/*.md'
```

Diesmal meldet Lychee keine Fehler mehr.

```bash
echo $?
```

Bei einer erfolgreichen Ausführung erwarten wir den Exit-Code:

```console
0
```

### Erneute Validierung in GitHub Actions

Die korrigierte Datei wird erneut committed und gepusht.

GitHub startet daraufhin automatisch einen weiteren Workflow-Durchlauf. Dieser ist nach der Korrektur wieder erfolgreich.

## Übersicht über die Workflow-Ausführungen

In der Übersicht unter GitHub Actions können wir die erfolgreichen und fehlgeschlagenen Durchläufe nachvollziehen.

Die Reihenfolge ist von unten nach oben in zeitlicher Abfolge. Der neueste Run steht oben. Es gab also zwei Ereignisse mit je zwei Runs auf dem Test-Branch. Erst die fehlgeschlagenen Läufe für den Push und den offenen Pull Request, und danach die zwei erfolgreichen (ganz oben).
![Übersicht der drei Events mit je zwei Runs](../images/ci-workflow-runs.png)

Die beiden zusätzlichen Workflow-Ausführungen #4 und #6 wurden durch unseren Pull Request ausgelöst. Diesen schauen wir uns im nächsten Kapitel genauer an.
