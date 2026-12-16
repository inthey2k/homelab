# Öffentlicher CI-Status

In anderen Repos habe ich schon öfter solche Böbbel gesehen, die den Status eines CI-Laufs wiedergeben. Das will ich auch. Am besten gleich ganz oben in der README.md, damit man sie sofort beim Öffnen des Repos sieht.

In GitHub gibt es dafür die sogenannten *Status-Badges*. Das sind dynamisch generierte SVG-Grafiken, die den Status eines Workflows anzeigen und von GitHub automatisch aktualisiert werden.

## Status-Badge einrichten

In der README.md direkt unterhalb der Hauptüberschrift muss man eine Markdown-Zeile ergänzen:

```markdown
![Documentation CI](https://github.com/inthey2k/homelab/actions/workflows/documentation-ci.yaml/badge.svg?branch=main&event=push)](https://github.com/inthey2k/homelab/actions/workflows/documentation-ci.yaml)
```

Die Markdown-Zeile enthält zwei Elemente:

- Die eingebettete SVG-Grafik, die den aktuellen Workflow-Status anzeigt.
    
- Einen Link auf die Übersichtsseite des zugehörigen GitHub-Actions-Workflows. 
  Der URL enthält dabei die Teile `https://github.com/<user>/<repo>/actions/workflows/<workflow-name>/badge.svg?branch=<branch>`
	- user: "inthey2k" (das bin ich :-))
	- repo: hier "homelab"
	- workflow-name: "documentation-ci" haben wir das Ding genannt

Auf diese Weise kann man jede Action direkt in einem Badge verlinken. Ein Klick auf den Badge führt dann direkt zu den bisherigen Workflow-Ausführungen.

### URL-Parameter

Die URL der Grafik enthält zudem zwei Parameter, die den angezeigten Status filtern:

|Parameter|Bedeutung|
|---|---|
|`branch=main`|Zeige ausschließlich den main-Branch|
|`event=push`|Zeige ausschließlich durch Push ausgelöste Workflow-Durchläufe|

Das ist für unsere späteren Tests wichtig. Wenn wir in einem separaten Branch absichtlich Fehler provozieren, soll der Status-Badge in der README.md weiterhin den intakten Zustand unseres main-Branches anzeigen.

## Veröffentlichung

```bash
git add README.md
git commit -m "Added a badge to show the CI workflow status for the documentation check"
git push
```

Dieser Push löst schon automatisch einen Workflow-Durchlauf aus. Auch dieser zweite Durchlauf war erfolgreich.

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