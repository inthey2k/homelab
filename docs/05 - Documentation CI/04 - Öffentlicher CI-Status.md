# Öffentlicher CI-Status

Nachdem der erste GitHub-Actions-Workflow erfolgreich ausgeführt wurde, möchte ich den aktuellen Status der CI-Pipeline auch direkt in der README.md des Repositories sichtbar machen.

In GitHub gibt es dafür sogenannte Status-Badges. Das sind dynamisch generierte SVG-Grafiken, die den Status eines Workflows anzeigen und automatisch aktualisiert werden.

## Status-Badge einrichten

In der README.md direkt unterhalb der Hauptüberschrift kommt folgende Markdown-Zeile dazu:

```markdown
![Documentation CI](https://github.com/inthey2k/homelab/actions/workflows/documentation-ci.yaml/badge.svg?branch=main&event=push)](https://github.com/inthey2k/homelab/actions/workflows/documentation-ci.yaml)
```

Die Markdown-Zeile enthält zwei Elemente:

- Die eingebettete SVG-Grafik, die den aktuellen Workflow-Status anzeigt.
    
- Einen Link auf die Übersichtsseite des zugehörigen GitHub-Actions-Workflows.
    

Ein Klick auf den Badge führt also direkt zu den bisherigen Workflow-Ausführungen.

### URL-Parameter

Die URL der Grafik enthält zwei Parameter, die den angezeigten Status eingrenzen:

|Parameter|Bedeutung|
|---|---|
|`branch=main`|Zeige ausschließlich den main-Branch|
|`event=push`|Zeige ausschließlich durch Push ausgelöste Workflow-Durchläufe|

Das ist insbesondere für unsere späteren Tests wichtig. Wenn wir in einem separaten Branch absichtlich Fehler provozieren, soll der Status-Badge in der README.md weiterhin den Zustand unseres main-Branches anzeigen.

## Veröffentlichung

```bash
git add README.md
git commit -m "Added a badge to show the CI workflow status for the documentation check"
git push
```

Der Push löst automatisch einen weiteren Workflow-Durchlauf aus. Auch dieser zweite Durchlauf war erfolgreich.

In unserem [Homelab-Repository](https://github.com/inthey2k/homelab) ist der aktuelle CI-Status nun öffentlich sichtbar: 

![](../images/ci-status-badge.png)

## Mögliche Statusanzeigen

Abhängig vom Ergebnis der Workflow-Ausführung kann der Badge unter anderem folgende Zustände anzeigen:

- **passing** – Die letzte relevante Ausführung war erfolgreich.
    
- **failing** – Die letzte relevante Ausführung ist fehlgeschlagen.
    

GitHub aktualisiert die Grafik automatisch mit jedem Aufruf des Workflows.

## Verwendung außerhalb von GitHub

Da die Statusanzeige über eine öffentlich erreichbare URL bereitgestellt wird, kann sie auch auf anderen Webseiten eingebunden werden, beispielsweise auf meiner DevOps-Portfolioseite.

Dort könnte der Badge ebenfalls direkt mit dem GitHub-Workflow verlinkt werden, sodass Besucher den angezeigten Status anhand der tatsächlichen Workflow-Ausführungen nachvollziehen können.