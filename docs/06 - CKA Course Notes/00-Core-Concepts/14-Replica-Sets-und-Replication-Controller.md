# Replication Controller

Um Hochverfügbarkeit von Anwendungen zu gewährleisten, werden Pods repliziert und mehrfache Instanzen davon gleichzeitig betrieben. Der Replication Controller verwaltet die Anzahl der gleichzeitig aktiven Pods. Er startet automatisch eine neue Instanz, wenn eine crasht, um stets die konfigurierte Anzahl von Pods einer Anwendung aktiv zu halten.

Wenn auf einem Node die Ressourcen knapp werden, kann man mit dem Replication Controller einzelne Instanzen auf andere Nodes übertragen.

Wie alle Kubernetes-Komponenten, werden auch Replication Controller durch eine YAML-Datei beschrieben.

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
	name: myapp-rc
	labels:
		app: myapp
		type: front-end
spec:
	template:
	    metadata:
		  name: myapp-pod
		  labels:
			  app: myapp
			  type: front-end
	    spec:
		  containers:
			  - name: nginx-container
			    image: nginx
			    
	replicas: 3		    
```
Diese Definition erzeugt 3 Repliken eines Pods mit einem Nginx-Container.

# Replica Set

Replica Sets sind die neueren Methoden, um die Funktion des Replication Controllers zu realisieren. Replication Controllers sind nur noch in Legacy Systemen in Betrieb. Replication Controller sollte man darum nicht mehr verwenden. 

Die YAML-Datei für ein Replica Set sieht ein wenig anders aus, insbesondere die API-Version und der Wert in `kind` und `selector`.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
	name: myapp-replicaset
	labels:
		app: myapp
		type: front-end
spec:
	template:
	    metadata:
		  name: myapp-pod
		  labels:
			  app: myapp
			  type: front-end
	    spec:
		  containers:
			  - name: nginx-container
			    image: nginx
			    
	replicas: 3	
	selector: 
		matchLabels:
			type: front-end
		    
```
Unter `selector` muss man angeben, welche Pods damit gestartet werden sollen. Das hat den Effekt, dass das Replica Set auch jene Pods mit berücksichtigt, die ggf. bereits mit demselben Namen laufen, bevor das Replica Set erzeugt wurde. Bspw. soll das Replica Set 10 Instanzen am Laufen halten. Wenn zum Zeitpunkt des Starts aber bereits 3 Pods laufen, braucht das Replica Set nur 7 neue anzulegen.

Im Beispiel oben, ist der Selector der Wert `type: front-end` unter dem Feld `labels`. Auf diese Weise kann man angeben, welche Pods zusammengehören.
### Labels und Selectors

Labels sind ein Wert, nach dem man eine Liste von Pods filtern kann, um zu kennzeichnen, dass sie zu demselben Replica Set gehören. Was der Name und der Wert eines Labels sein soll, ist frei bestimmbar. Da gibt es viele Möglichkeiten.

* tier: front-end
* type: database
* app: application-name
* this: that
### Wichtige Kommandos
Replica Set aus Datei anlegen
```bash
$ kubectl create -f replicaset-definition.yaml
```

Replica Sets anzeigen
```bash
$ kubectl get replicaset
```

Replica Set löschen (löscht auch die darunter liegenden Pods)
```bash
$ kubectl delete replicaset myapp-replicaset
```

Replica Set aktualisieren mit Inhalt der YAML-Datei
```bash
$ kubectl replace -f replicaset-definition.yaml
```
## Skalierung
Man kann die Anzahl der Replicas direkt in einem Replica Set ändern. Z. B. von 3 auf 6 erhöhen, indem man das folgende Kommando verwendet:
```bash
$ kubectl scale --replicas=6 -f replicaset-definition.yaml
```
Das verwendet die Angaben der Datei `replicaset-definition.yaml` und überschreibt die Anzahl der Replicas mit 6.

Man kann den Namen des Replicasets auch direkt durch ein Paar aus TYPE und NAME angeben, ohne die YAML-Datei zu nutzen: 
```bash
$ kubectl scale --replicas=6 replicaset myapp-replicaset
```

Beide Kommandos werden sofort wirksam. Jedoch wird diese Anzahl von Repliken nirgendwo gespeichert. Um sie dauerhaft zu behalten, sollte man die Anzahl in der YAML-Datei anpassen und dann ausführen: 
```bash
$ kubectl replace -f replicaset-definition.yaml
``` 

Automatische Skalierung basierend auf Systemlast kommt zu einem späteren Zeitpunkt.
