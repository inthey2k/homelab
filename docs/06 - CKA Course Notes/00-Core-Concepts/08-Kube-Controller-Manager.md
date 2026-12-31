# Kube Controller Manager
Dies ist eine Komponente, die dafür zuständig ist, fortlaufend den Status des Clusters zu überwachen und den Ist- mit dem Sollzustand zu vergleichen.

Crasht ein Container, soll ein neuer Node gestartet, oder eine andere Komponente gestoppt werden, etc., so ist der Controller Manager dafür die erste Ansprechadresse.

Der Controller Manager besteht aus mehreren Teilen

## Node Controller
Überwacht den Status der Nodes und stellt ihre Funktion sicher. Er fragt alle 5 Sekunden (Node Monitor Period) über den [kube-apiserver](./07-Kube-API-Server.md) den Status der Nodes ab. Wenn ein Node keinen Heartbeat mehr schickt, markiert der Node Controller den Node nach 40 Sekunden (Node Monitor Grace Period) als "unreachable" (Status `NotReady`). Wenn der Node nach 5 Minuten (Pod Eviction Timeout) nicht wieder erreichbar ist, verschiebt der Node Controller alle Pods, die diesem Node zugewiesen sind, auf einen anderen Node, sofern die Pods Teil eines Replica Sets sind.

## Replication Controller
Stellt den Zustand der Replica Sets sicher, damit zu jeder Zeit die eingestellte Anzahl von Replicas der Pods betriebsbereit ist. Crasht ein Pod, legt der Replication Controller einen neuen an.

## Weitere Controller
Die beiden vorgenannten Controller sind nur zwei Beispiele. Es gibt darüber hinaus zahlreiche andere Controller.  
- Deployment Controller
- Namespace Controller
- Endpoint Controller
- Job Controller
- Service Account Controller
- PV Binder Controller
- PV Protection Controller
- Stateful Set
- Replica Set
- Cron Job
- u.a.
## Wo sieht man diese Controller?
Alle o. g. Controller laufen in einem einzigen Prozess namens "kube-controller-manager".

Herunterladen und als Service starten
```bash
$ wget https://storage.googleapis.com/kubernetes-release/release/v1.xx.0/bin/linux/amd64/kube-apiserver

```

![](../../images/06%20-%20CKA%20Course%20Notes/00-Core-Concepts/08-Kube-Controller-Manager/Installing-cube-controller-manager.jpeg)
Hier kann man die rechts im Bild gezeigten Werte dem Aufruf am Ende als zusätzliche Parameter hinzufügen. Zum Beispiel:
```yaml
--node-monitor-period=5s
--node-monitor-grace-period=40s
--pod-eviction-timeout=5m0s
```
Mit dem Parameter `--controllers` kann man zudem eine Liste der Controller mitgeben, die man mit dem Controller Manager starten möchte. Per Default sind ALLE Controller mit aktiviert. 
DEAKTIVIERT per Default sind lediglich `bootstrapsigner`und `tokencleaner`.
