# Pods mit YAML
Kubernetes nutzt YAML-Dateien für die Deklaration praktisch aller Objekte im Cluster.

## Aufbau der YAML-Dateien
Allen YAML-Dateien sind vier Top-Level-Felder gemeinsam:
```yaml
apiVersion:
kind:
metadata:


spec:


```
Diese Felder sind PFLICHTFELDER in jeder YAML-Datei

### apiVersion
Je nachdem, was wir erzeugen wollen (angegeben in `kind`), variiert die Versionsnummer, die unter `apiVersion` einzutragen ist:
- Pod: v1
- Service: v1
- ReplicaSet: apps/v1
- Deployment: apps/v1

### kind
Die Art des Objekts, die durch die Datei beschrieben ist. Beispiele, siehe oben.

### metadata
Das sind Informationen über das Objekt selbst. Metadaten sind keine String-Literale wie `apiVersion` oder `kind`, sondern werden in der Form eines "Dictionary" geschrieben. Sie bestehen also ihrerseits wieder aus Unter-Feldern.
> WICHTIG: Die Einrückung beachten, damit immer den Elementen, die auf derselben Ebene liegen, dieselbe Anzahl von Leerzeichen vorausgeht, um sie als Geschwister zu kennzeichnen. Kind-Elemente müssen immer mit mehr Leerzeichen eingerückt werden als ihre Eltern-Elemente.

Zum Beispiel:
```yaml 
metadata:
	name: myapp-pod
	labels:
		app: myapp
```
Die Labels sind ebenfalls Dictionary-Elemente, die beliebige Key/Value-Paare enthalten können. Die Werte können je Anwendung frei vergeben werden.

### spec
Hier wird's interessant, weil in diesem Abschnitt die Eigenschaften des Pods angegeben werden. Je nach Objekt unterscheidet sich die Struktur in diesem Abschnitt.

#### Listen
Zum Beispiel:
```yaml 
spec:
	containers:
		- name: nginx-container
		  image: nginx
```

Das Element `containers` ist eine Liste, da ein Pod mehrere Container enthalten kann. Die Elemente in einer Liste können ihrerseits aus mehreren Feldern bestehen, darum wird das ERSTE Feld eines Listenelements immer mit einem `-`eingeleitet. In dem Beispiel oben gibt es nur ein einziges Listenelement mit den zwei Feldern `name` und `image`.

## Pod erzeugen
Wenn die YAML-Datei fertig ist, kann der Pod mit dem folgenden Kommando erzeugt werden:

```bash
$ kubectl create -f pod-definition.yaml
```

Kubernetes liest dann die YAML-Datei ein, und erzeugt den Pod anhand der darin enthaltenen Specs.

Anschließend kann man sich den Pod auflisten lassen:
```bash
$ kubectl get pods
```

Man kann sich die Details eines einzelnen Pods anzeigen lassen:
```bash
$ kubectl describe pod myapp-pod
```
Dies gibt ausführliche Informationen über den Pod zurück, wie z. B.:
- Wann der Pod erzeugt wurde
- Welche Labels er hat
- Welche Container darin enthalten sind
- Auf welche Events er reagiert
- u.v.m.

## Demo mit selbst geschriebener YAML-Datei

Mit vi habe ich diese Datei "from scratch" geschrieben: [13-sample-pod.yaml](./13-sample-pod.yaml).  Sie beschreibt einen simplen Pod mit dem Namen "nginx" und einem einzigen Container "nginx" darin.

Um den Pod in dem separaten k3d-cka-Cluster zu erzeugen, müssen wir erst einmal sicherstellen, dass wir im richtigen Kontext (Cluster und Namespace) sind:

```bash
$ kubectl config current-context
rancher-desktop
$ kubectl config use-context k3d-cka
Switched to context "k3d-cka".
$ kubectl config set-context --current --namespace=default
Context "k3d-cka" modified.
```

Jetzt, wo sicher ist, dass wir uns im Cluster `k3d-cka`und im Namespace `default`befinden, können wir den Pod starten:
```bash
$ kubectl apply -f 13-sample-pod.yaml -n default
pod/nginx created
```

Den neuen Pod schauen wir uns in der Liste an:
```bash
$ kubectl get pods
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          91s
```

Hurra! Er läuft. Und die Details?
```bash
$ kubectl describe pod nginx
Name:             nginx
Namespace:        default
Priority:         0
Service Account:  default
Node:             k3d-cka-server-0/172.18.0.2
Start Time:       Tue, 22 Dec 2026 19:06:57 +0100
Labels:           app=nginx
                  tier=frontend
Annotations:      <none>
Status:           Running
IP:               10.42.0.31
IPs:
  IP:  10.42.0.31
Containers:
  nginx-container:
    Container ID:   containerd://58d6cb1d1cab55071e34c1747203d9eccb6c0fc9cce9e87a175b2ada907965e2
    Image:          nginx
    Image ID:       docker.io/library/nginx@sha256:d7651a0bea498cc758e97b83fd83bfd43971169f4a5ef8009ccda1cec48813e7
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Tue, 22 Dec 2026 19:07:02 +0100
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-czsr8 (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  kube-api-access-czsr8:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  10m   default-scheduler  Successfully assigned default/nginx to k3d-cka-server-0
  Normal  Pulling    10m   kubelet            spec.containers{nginx-container}: Pulling image "nginx"
  Normal  Pulled     10m   kubelet            spec.containers{nginx-container}: Successfully pulled image "nginx" in 3.944s (3.944s including waiting). Image size: 62353339 bytes.
  Normal  Created    10m   kubelet            spec.containers{nginx-container}: Container created
  Normal  Started    10m   kubelet            spec.containers{nginx-container}: Container started
```
