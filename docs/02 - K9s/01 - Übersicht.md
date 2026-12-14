# Übersicht
Wenn man `k9s` startet, sieht man zunächst diese Übersichtstabelle:

![Die Übersichtstabelle nach Start von k9s](../images/k9s-Overview.png "Übersichtstabelle des default-Namespaces")

Sie zeigt die Ressourcen im aktuellen Namespace. In der zweiten Spalte im Header sieht man eine Auswahl der existierenden 
Namespaces mit einer Zuordnung zu Ziffern, über die man die Liste danach filtern kann. Im Screenshot ist der `default`-
Namespace ausgewählt. Drückt man die '0' für 'all', sieht man auch die Ressourcen im `mealie`- und `kube-system`-Namespace:

![Aktualisierte Tabelle nach Drücken von 0, um alle Ressourcen anzuzeigen](../images/k9s-Overview-all.png "Übersichtstabelle mit allen Namespaces")
Jetzt wird auch unsere laufende Mealie-Anwendung mit aufgelistet.

Oben links im Fenster sehen wir den aktuellen Kontext, Cluster und User sowie ein paar kleine Metriken zum Zustand des 
Clusters, wie CPU- und Speicherverbrauch.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](../01%20-%20Kubernetes/09b%20-%20Persistent%20Storage.md) · [Nächste Lektion →](02%20-%20Tastenkommandos.md)

## Verwandte Notizen

- [06 - Namespaces](../01%20-%20Kubernetes/06%20-%20Namespaces.md)
