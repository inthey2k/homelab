# Services
Services ermöglichen die Kommunikation von Pods miteinander. Aber wie kommt man als externer User an die Website in einem Pod?

Innerhalb des Cluster-Nodes hat ein Pod meist eine Adresse im Raum "10.x.x.x". Also beispielsweise "10.244.0.2". Außerhalb des Cluster-Nodes hat ein Client die IP-Adresse bspw. "192.168.1.10".

Ein Service stellt dafür dann die Verbindung her, um vom Segment 192.168.x.x auf das 10er-Netz innerhalb des Cluster-Nodes über einen designierten Port zu mappen. Das wäre ein sogenannter "**NodePort Service**". Es gibt außerdem noch "**ClusterIP**" und "**LoadBalancer**"-Services.

## Arten von Services

### NodePort Services
Dieser Service macht einen internen Port am Pod über einen Port am Node verfügbar (z. B. 30008). An einer Verbindung sind in der Regel drei Ports beteiligt:
- Der Zielport am Pod ist z. B. 80 für Nginx. 
- Der zweite Port ist der Ausgang am Service selbst, genannt "Port", also z. B. ebenfalls 80
- Der dritte Port ist am Node, über den der Service von außen erreicht werden kann (Range: 30000 bis 32767)
#### NodePort Service anlegen
As always: YAML-Datei
```yaml
apiVersion: v1
kind: Service
metadata:
	name: myapp-service
spec:
	type: NodePort
	ports:
	  - targetPort: 80
	    port: 80
	    nodePort: 30008
```
Nur `port` ist hier verpflichtend. Lässt man `targetPort`weg, ist der Default derselbe Wert wie für `port`, und lässt man `nodePort`weg, vergibt das System einen freien Port zwischen 30000 und 32767.

Mit dieser Definition ist aber noch nicht klar, auf WELCHEN Pod die Kommunikation umgeleitet werden soll. Es könnten etliche Pods auf einem Port 80 lauschen. Darum verwendet man ebenfalls wieder, wie bei den [Replica Sets](./14-Replica-Sets-und-Replication-Controller.md), eine Zuordnung über die Labels. Hierfür setzt man als `selector` genau dieselben Werte ein, die im betreffenden Pod unter den Metadaten stehen.

Beispiel:
```yaml
apiVersion: v1
kind: Service
metadata:
	name: myapp-service
spec:
	type: NodePort
	ports:
	  - targetPort: 80
	    port: 80
	    nodePort: 30008
	selector:
		app: myapp
		type: front-end
```
NodePorts sind eine 1:1-Beziehung eines Ports zu einem Pod. Gibt es von einem Pod mehrere Instanzen, leitet der Service einen Request **per Zufallsprinzip** an einen der verfügbaren Pods. Dabei werden Session-Beziehungen berücksichtigt, so dass innerhalb einer Session die Kommunikation mit demselben Pod bestehen bleibt. 

> Auf gewisse Weise ist ein NodeIP-Service damit so etwas wie ein Load Balancer in kleinem Maßstab. Das funktioniert sogar, wenn die Pods über verschiedene Nodes im Cluster verteilt sind. Jede Cluster-IP der verschiedenen Nodes, zusammen mit der gewählten Portnummer, führt dann zu dem jeweiligen Service, welcher dann zu einem Pod der Anwendung weiterleitet.

### ClusterIP Services
Diese Art Service gibt dem Pod (oder einer Gruppe von Pods) eine virtuelle IP-Adresse im Cluster, über die er/sie mit anderen Services erreicht werden kann. Auf diese Weise ist eine Anwendungsschicht über diese IP-Adresse erreichbar, ganz gleich, wo sich wieviele Pods dieser Schicht befinden.

Beispiel:

| Schicht  | Instanz1 | Instanz2 | Instanz3 | 
| :--- | :---: | :---: | :---: | 
| Frontend |   nginx | nginx | nginx | 
|  | Service | | | 
| Backend | myapp | myapp | myapp | 
|  | Service | | | 
| Database | redis | redis | redis | 

Zwischen `frontend` und `backend` sowie zwischen `backend` und `database` sorgt dann ein Service für die Kommunikation, ohne dass die jeweiligen Schichten Kenntnis darüber haben müssen, wo wieviele Instanzen der jeweiligen Komponenten liegen.

#### Konfiguration

```yaml
apiVersion: v1
kind: Service
metadata:
	name: back-end
	
spec:
	type: ClusterIP
	ports:
	  - targetPort: 80
	    port: 80
	selector:
		app: myapp
		type: back-end

```
 
### LoadBalancer Services
Hiermit kann eine zuverlässige Lastverteilung über dieselbe IP-Adresse auf mehrere Instanzen von Pods erreicht werden.

Stellen wir uns eine App zum Voten vor und eine zum Abfragen der Ergebnisse. Diese Apps laufen in einem Cluster mit 4 Nodes.

Auf Node 1 und 2 läuft die Voting-App, und auf Node 3 und 4 läuft die Result-App.

- Node 1 - IP 192.168.56.70
	- Pod 1 voting-app
- Node 2 - IP 192.168.56.71
	- Pod 2 voting-app
	- Pod 3 voting-app
- Node 3 - IP 192.168.56.72
	- Pod 1  result-app
	- Pod 2 result-app
- Node 4 - IP 192.186.56.73
	- Pod 3 result-app

Die Voting-App wäre über Port 30035 erreichbar und die Result-App über Port 31061. Da alle vier Nodes über die Ports angesprochen werden können, ergeben sich damit 8 verschiedene Kombinationen aus IP-Adresse und Port. Man möchte aber lieber eine zentrale Adresse für die User haben, wie z. B. http://example-vote.com oder http://example-result.com. 

Um das zu managen, nimmt man einen LoadBalancer-Service.

#### Konfiguration

```yaml
apiVersion: v1
kind: Service
metadata:
	name: myapp-service
	
spec:
	type: LoadBalancer
	ports:
	  - targetPort: 80
	    port: 80
	    nodePort: 30008
```