# Tips zum Auffinden von Informationen über Ressourcen

## Liste alle Ressourcen auf
Dieses Kommando zeigt eine Liste der Ressourcen mit 
* Name 
* Kurzname
* API-Version
* Namespace-abhängig ja/nein
* Kind (Art)
```bash
$ kubectl api-resources
```
Wenn man mal einen Namen oder Kurznamen vergisst, und/oder nicht in der Doku findet, hilft diese Liste beim Suchen.

## Einzelheiten über eine Ressource anzeigen
Das Kommando `kubectl describe ...` zeigt Infos über eine bestimmte Instanz einer Ressource. Aber wenn man wissen will, wie eine Ressource *prinzipiell* funktioniert, und was es darüber zu wissen gibt, verwendet man stattdessen `explain`, z. B. für Pods:
```bash
$ kubectl explain pods
```

Das gibt eine Erklärung aus mit den Top-Level-Feldern, die zu einer Ressource gehören. Das ist sehr hilfreich, wenn man eine Manifestdatei erstellen oder bearbeiten muss.

Braucht man detaillierte Informationen zu einem bestimmten Feld, so gibt man das `explain`-Kommando mit der Notation `ressource.feld` an. Also zum Beispiel:

```bash
$ kubectl explain pods.spec
```

Das gibt dann eine genauere Beschreibung des Feldes "spec" in einem Pod. Aber das ist noch immer nicht sehr ausführlich.

Will man eine komplette Doku aller Felder einer Ressource sehen, so gibt man die Option `--recursive` mit an. Beispiel:
```bash
$ kubectl explain pods --recursive
```

Das Kommando zeigt dann eine vollständige Liste aller möglichen Felder und Sub-Felder einer Ressource mit deren Typen an. Praktisch wie eine YAML-Datei.
