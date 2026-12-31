
# Deployments
Deployments sind den Pods übergeordnete Objekte und erlauben die Konfiguration von Updates, Änderungen etc. an den Pods. So kann man z. B. mit *Rolling Updates* sicherstellen, dass bei mehreren Instanzen ein Pod nach dem anderen aktualisiert wird und nicht alles gleichzeitig, so dass die Anwendung während eines Updates immer verfügbar bleibt. 

Auch kann man innerhalb eines Deployments ein Errorhandling definieren, falls ein Update einen Fehler verursacht.

"*Everything in Kubernetes is a file*", demzufolge sind auch Deployments durch YAML-Dateien beschrieben. Die Beschreibung ist fast identisch zu der eines Replica Sets

Beispiel:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: myapp-deployment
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

Anlegen, wie gehabt, über 
```bash
$ kubectl create -f deployment-definition.yaml
```

Auflisten der Deployments
```bash
$ kubectl get deployments
```

Deployments legen automatisch auch Replica Sets an, die dann denselben Namen tragen wie das Deployment.

Und die Replica Sets wiederum legen dann die Pods an, wie sie im `spec`-Abschnitt des Deployments beschrieben sind.

