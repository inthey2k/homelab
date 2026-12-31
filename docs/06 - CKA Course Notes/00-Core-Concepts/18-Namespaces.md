# Namespaces
Namespaces kann man sich vorstellen wie ein Haus, in dem die Familienmitglieder nur mit ihrem Vornamen angesprochen werden müssen, um sie zu identifizieren. Der Haushalt einer Familie Müller kann ein Mitglied Wolfgang haben, aber das Haus nebenan der Familie Schulz ebenso. Im Hause Müller spricht man vom Nachbarn Wolfgang mit seinem ganzen Namen "Wolfgang Schulz". 

Außerhalb der beiden Häuser müssen die Personen namens Wolfgang immer mit dem Nachnamen angesprochen werden, um sie voneinander zu unterscheiden: "Wolfgang Müller" und "Wolfgang Schulz".

Jeder Haushalt hat seine eigenen Regeln und seine eigenen Ressourcen, die ihm zur Verfügung stehen.

In Kubernetes fasst man in Namespaces logisch Ressourcen zu einer Einheit zusammen. Jeder Kubernetes-Cluster hat automatisch immer einen Namespace `default`, der mit der Installation mit angelegt wird. Außerdem gibt es noch die Namespaces `kube-system`und `kube-public`. Für kleine Anwendungsfälle und zum experimentieren genügt der default-Namespaces. Für größere Anwendungsszenarien ist aber die Einteilung in verschiedene Namespaces angeraten. Zum Beispiel in "dev", "test" und "prod".

In jedem Namespace kann man Policies für Zugriffsberechtigungen und Quota für Ressourcen vergeben.

Um von einem Pod aus z. B. konkret einen Pod mit einer Datenbank im `dev`-Namespace anzusprechen würde man den FQN folgendermaßen benutzen:
```java
mysql.connect("db-service.dev.svc.cluster.local")
```

Wenn ein Service angelegt wird, erzeugt Kubernetes auch automatisch einen DNS-Eintrag in diesem Format, über den der Service gefunden werden kann.

Der letzte Teil `cluster.local` ist dabei die Default-Domain im Cluster.
`svc` ist die Subdomain, die zeigt, dass es sich um einen Service handelt
`dev` benennt den Namespace, in dem sich der Service befindet
`db-service` ist der Name des gesuchten Services

## Kommandos

Zeige Pods in einem bestimmten Namespace.
Während `kubectl get pods`die Pods im aktuellen Namespace anzeigt, kann man mit Angabe der Option `--namespace` einen konkreten anderen Namespace wählen.
```bash
$ kubectl get pods --namespace=kube-system
```

Pod in einem bestimmten Namespace (z. B. `dev`) anlegen funktioniert analog dazu.
```bash
$ kubectl create -f pod-definition.yaml --namespace=dev
```

Mann kann die Namespace-Definition auch in der YAML-Datei angeben, um sicherzugehen, dass die Ressource immer in dem gewünschten Namespace angelegt wird.
```yaml
apiVersion: v1
kind: Pod
metadata:
	name: myapp-pod
	namespace: dev
	labels:
		app: myapp
		type: front-end
spec:
	containers:
	  - name: nginx-container
	    image: nginx
```

### Namespace erzeugen

Die YAML-Datei dafür könnte einfacher kaum aufgebaut sein.
```yaml
apiVersion: v1
kind: Namespace
metadata:
	name: dev
```

Diese Datei übergibt man dann wieder dem create-Kommando
```bash
$ kubectl create -f namespace-dev.yaml
```

Oder, noch einfacher:
```bash
$ kubectl create namespace dev
```

### Zwischen Namespaces umschalten

Nehmen wir an, wir haben drei Namespaces "dev", "default" und "prod" und befinden uns aktuell im Namespace "default". 

Um Pods in den anderen Namespaces zu sehen, geben wir jeweils die Option `--namespace` bei den Kommandos mit.
```bash
$ kubectl get pods --namespace=dev
$ kubectl get deployments --namespace=prod
```

Wenn man nun "dauerhaft" in einem bestimmten Namespace arbeiten will, ändert man besser den aktuellen Kontext:
```bash
$ kubectl config set-context ${kubectl config current-context} --namespace=dev
```
Der aktuelle Kontext ist dabei über das geschachtelte Kommando `kubectl config current-context` dynamisch in dieses Kommando als Parameter eingesetzt.

### Ressourcen in allen Namespaces anzeigen

Während man in einem bestimmten Namespace arbeitet, kann man mit der Option `--all-namespaces` Ressourcen in allen verfügbaren Namespaces abrufen. Z. B.
```bash
$ kubectl get pods --all-namespaces
$ kubectl get pods -A
```

## Lab Excercises

```bash
controlplane ~ ✖ kubectl get namespaces 
NAME              STATUS   AGE
default           Active   14m
dev               Active   48s
finance           Active   48s
kube-node-lease   Active   14m
kube-public       Active   14m
kube-system       Active   14m
manufacturing     Active   48s
marketing         Active   48s
prod              Active   48s
research          Active   48s

controlplane ~ ✖ kubectl get ns --no-headers | wc -l 
10

controlplane ~ ➜  k get pods --namespace research
NAME    READY   STATUS      RESTARTS      AGE
dna-1   0/1     Completed   3 (67s ago)   85s
dna-2   0/1     Completed   3 (67s ago)   85s

controlplane ~ ➜  k run redis --image redis --namespace finance
pod/redis created

controlplane ~ ➜  k get pods --namespace finance
NAME      READY   STATUS    RESTARTS   AGE
payroll   1/1     Running   0          2m13s
redis     1/1     Running   0          16s

controlplane ~ ➜  k get pod --all-namespaces
NAMESPACE       NAME                                      READY   STATUS      RESTARTS       AGE
dev             redis-db                                  1/1     Running     0              3m23s
finance         payroll                                   1/1     Running     0              3m23s
finance         redis                                     1/1     Running     0              86s
kube-system     coredns-577d995dff-nkvs4                  1/1     Running     0              17m
kube-system     helm-install-gateway-api-crd-cn86g        0/1     Completed   0              17m
kube-system     helm-install-traefik-crd-fcld6            0/1     Completed   0              17m
kube-system     helm-install-traefik-pg4v8                0/1     Completed   2 (16m ago)    17m
kube-system     local-path-provisioner-6858d854cf-w4j8n   1/1     Running     0              17m
kube-system     metrics-server-778c4649b4-qfbpc           1/1     Running     0              17m
kube-system     svclb-traefik-c3d7ceb3-mfc9c              2/2     Running     0              16m
kube-system     traefik-77b898c5c8-9kl8w                  1/1     Running     0              16m
manufacturing   red-app                                   1/1     Running     0              3m24s
marketing       blue                                      1/1     Running     0              3m23s
marketing       redis-db                                  1/1     Running     0              3m23s
research        dna-1                                     0/1     Completed   5 (90s ago)    3m24s
research        dna-2                                     0/1     Completed   5 (111s ago)   3m24s

controlplane ~ ➜  k get svc --all-namespaces
NAMESPACE       NAME               TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)                      AGE
default         kubernetes         ClusterIP      10.43.0.1       <none>          443/TCP                      18m
dev             redis-db-service   ClusterIP      10.43.54.84     <none>          6379/TCP                     4m23s
finance         payroll-service    NodePort       10.43.229.16    <none>          8080:30083/TCP               4m23s
kube-system     kube-dns           ClusterIP      10.43.0.10      <none>          53/UDP,53/TCP,9153/TCP       18m
kube-system     metrics-server     ClusterIP      10.43.76.40     <none>          443/TCP                      18m
kube-system     traefik            LoadBalancer   10.43.41.117    10.244.154.11   80:32408/TCP,443:31500/TCP   17m
manufacturing   red-service        NodePort       10.43.230.63    <none>          8080:30080/TCP               4m23s
marketing       blue-service       NodePort       10.43.31.84     <none>          8080:30082/TCP               4m23s
marketing       redis-db-service   ClusterIP      10.43.157.183   <none>          6379/TCP                     4m23s

controlplane ~ ➜  k describe svc redis-db-service --namespace dev
Name:                     redis-db-service
Namespace:                dev
Labels:                   <none>
Annotations:              <none>
Selector:                 name=redis
Type:                     ClusterIP
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.43.54.84
IPs:                      10.43.54.84
Port:                     <unset>  6379/TCP
TargetPort:               6379/TCP
Endpoints:                10.22.0.13:6379
Session Affinity:         None
Internal Traffic Policy:  Cluster
Events:                   <none>
```