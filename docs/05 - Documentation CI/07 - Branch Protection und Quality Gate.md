# Branch Protection und Quality Gate

Die bisherige CI-Pipeline erkennt zwar fehlerhafte Links in der Dokumentation und meldet sie, verhindert aber nicht, dass solche Fehler in den main-Branch gelangen können.

Um die erfolgreiche Prüfung zu einer zwingenden Voraussetzung für die Übernahme von Änderungen zu machen, richten wir ein Quality Gate ein.

## Repository Ruleset

In GitHub legt man dafür unter Settings → Rulesets ein neues Branch Ruleset mit dem Namen „Documentation Quality Gate“ an.

Das Ruleset wird auf den Default-Branch `main` angewendet.

Folgende Regeln werden aktiviert:

- Restrict deletions
- Require a pull request before merging
- Require status checks to pass
- Block force pushes

Als verpflichtender Status-Check wird „Validate Markdown Links“ aus unserem Workflow „Documentation CI“ eingerichtet. 

Hier das [exportierte JSON-File mit den Einstellungen](Ruleset%20-%20Documentation%20Quality%20Gate.json)

Da ich in dem Repository allein bin, ist keine zusätzliche Freigabe durch einen Reviewer erforderlich.

## Funktionstest des Quality Gates

Für den Funktionstest verwenden wir den bereits existierenden Branch `test/documentation-ci-breaking-things` und den dazugehörigen [Pull Request #1](https://github.com/inthey2k/homelab/pull/1).

### Test 1 – Fehler provozieren

Wir bauen erneut einen ungültigen Link in eine Markdown-Datei ein, committen die Änderung und pushen sie nach GitHub.

Die CI-Pipeline erkennt den Fehler. Beide Status-Checks schlagen fehl, und GitHub deaktiviert den Merge-Button.

![Quality Gate – Merge blocked](../images/quality-gate-failed.png)

### Test 2 – Fehler korrigieren

Wir korrigieren den fehlerhaften Link und pushen einen weiteren Commit, während die Seite mit dem Pull Request noch geöffnet ist.

GitHub startet automatisch die erneute Validierung. Wo zuvor noch der Error stand, zeigt es jetzt an, dass die Validierung läuft. Während der Ausführung der Checks bleibt der Merge-Button deaktiviert.

![Quality Gate – Checks in progress](../images/quality-gate-pending.png)

### Test 3 – Erfolgreiche Validierung

Nach erfolgreichem Abschluss beider Checks wird der Merge-Button wieder aktiviert.

![Quality Gate – Merge allowed](../images/quality-gate-success.png)

## Ergebnis

Das Quality Gate funktioniert wie beabsichtigt. YES!

Fehlerhafte Änderungen können nicht über den Pull Request in den main-Branch übernommen werden. Auch während einer noch laufenden Validierung bleibt der Merge gesperrt.

Erst nach erfolgreichem Abschluss der erforderlichen Prüfungen ist der Merge freigegeben.

Damit haben wir  eine automatisierte Qualitätssicherung! Und: sie wird beim Merge eines Pull Requests als Voraussetzung erzwungen! 

So soll's sein! :-)