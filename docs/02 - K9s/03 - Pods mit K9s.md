# Pods
Direkt nach dem Start von k9s öffnet sich standardmäßig die Liste der Pods. 
## Shift+A Sortieren nach Alter
Mit `Shift+A` kann man die Liste auf- und absteigend nach Alter des Pods (letzte Spalte) sortieren. Das kann in einem
großen Cluster mit vielen Pods hilfreich sein, bevor man ein Deployment startet.
## Shift+S Sortieren nach Status
Zum Sortieren nach dem Status drückt man `Shift+S`. Damit kann man sehr schnell sehen, ob Pods noch am Starten sind, ob
sie abgeschlossen oder in einem Fehlerstatus sind etc.
## L zum Anzeigen der Logs
Eine der am häufigsten genutzten Funktionen ist, sich die Logs eines laufenden Pods anzusehen. Markiert man einen Pod und
drückt dann `l`, zeigt k9s das Log dieses Pods an. Im Header des Fensters sehen wir zudem den Hinweis auf das Kommando
`s`, das das automatische Scrollen ein- und ausschaltet, womit wir das Log live beobachten können.

![Log-View des mealie-Pods](../images/k9s-Log-View-mealie.png "Log-View des mealie-Pods")

Hier kann man jetzt genau wie in vi mit Eingabe von `/` eine Suche öffnen (ein Eingabefeld zwischen Header und Tabelle öffnet sich) und z. B. nach "user" suchen. 
![Log-View mit Suche](../images/k9s-Log-View-search.png "Log-View mit Suche")
Die Suche funktioniert übrigens auch in der Übersichtstabelle der Pods.

## Y zum Anzeigen des yaml-Files
Wenn man in der Übersichtstabelle einen Eintrag markiert und dann `y` drückt, zeigt k9s den yaml-Descriptor für die 
ausgewählte Ressource an.

## S zum Öffnen einer Shell im Pod
Man kann von der Übersichtstabelle aus direkt in die Shell des Containers des gewählten Pods gehen, indem man den Pod auswählt und 
dann `s` drückt. Das ist das gleiche wie z. B. mit `kubectl exec -it mealie-767874775d-r4b8p -- /bin/bash`. Dort können
wir uns beispielsweise ansehen, auf welcher Linux-Version dieser Container/Pod läuft.
```console
<<K9s-Shell>> Pod: mealie/mealie-767874775d-r4b8p | Container: mealie 
root@mealie-767874775d-r4b8p:/# cat /etc/os-release 
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
DEBIAN_VERSION_FULL=13.7
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
root@mealie-767874775d-r4b8p:/#
```
Hat ein Pod mehrere Container, so fordert k9s nach Drücken von `s` zur Auswahl des gewünschten Containers auf. Um von 
der Shell zurück zur Übersicht zu kommen, drückt man wie gewohnt `Ctrl+D` zum Beenden der Session.

## Ctrl+K zum Neustarten
Mit der Tastenkombination `Ctrl+K` kann man einen ausgewählten Pod neu starten, falls das notwendig sein sollte.

## Ctrl+D zum Löschen
ACHTUNG: Wenn man nicht aufpasst und eigentlich nur `d` drücken will, um die Beschreibung eines Pods anzuzeigen, und 
stattdessen `Ctrl+D` drückt, wird der Pod gelöscht. Das gleiche gilt dafür, wenn man eine Shell mit `Ctrl+D` verlassen hat
und wieder zurück in der Übersicht ist. Drückt man die Tasten dann erneut, weil es vielleicht nicht schnell genug ging... 

Zum Glück fragt k9s vorher noch einmal zurück, ob man die Ressource wirklich löschen will.
![Delete Pod?](../images/k9s-Overview-delete-pod.png "Pod löschen")

## Shift+F für Port-Forwarding
Sehr nett ist die Möglichkeit, das Port-Forwarding direkt aus der Übersicht zu bearbeiten. Pod auswählen und `Shift+F` 
drücken:
![Port Forwarding konfigurieren](../images/k9s-Overview-port-forward.png "Port Forwarding konfigurieren")

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](02%20-%20Tastenkommandos.md) · [Nächste Lektion →](04%20-%20Deployments%20mit%20K9s.md)

## Verwandte Notizen

- [02 - Erste Pods starten](../01%20-%20Kubernetes/02%20-%20Erste%20Pods%20starten.md)
- [04 - Interaktionen mit Pods](../01%20-%20Kubernetes/04%20-%20Interaktionen%20mit%20Pods.md)
- [03 - Grafana Dashboard](../04%20-%20Monitoring/03%20-%20Grafana%20Dashboard.md)
