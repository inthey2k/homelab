# Services
Ein Service stellt eine konsistente Adresse bereit, über die ein Pod erreichbar ist. 
## Warum das ganze?
Pods haben keine lange Lebensdauer. Sie werden ständig skaliert/repliziert, gelöscht, aktualisiert, geändert, auf andere Nodes verschoben... 

Darum muss das System einen Überblick darüber behalten, unter welcher Adresse ein Pod tatsächlich erreichbar ist.

# Was ist ein Service?
Ein Service bildet nach außen als Endpoint den "Ansprechpartner" für die Instanzen der Pods. So leitet er beispielsweise den Netzwerkverkehr während eines Deployments, Updates oder Re-Scalings an die jeweils aktiven Pods, während die anderen Pods gerade nicht erreichbar sind. Ich muss mich also um diese Details nicht kümmern.

Es gibt verschiedene Arten von Services. 
- `ClusterIP` - Standard, erzeugt Cluster-weite IP-Adresse für den Service.
- `NodePort` - Exponiert einen Port auf jedem Node, auf dem der Service direkt über den Port auf der IP-Adresse des Nodes erreichbar ist.
- `LoadBalancer` - Für Cloud-Provider. Erzeugt einen Azure Load Balancer, um Traffic in den Cluster zu routen. Kann aber auch in k3s/Rancher Desktop verwendet werden.

# Service erstellen
Beispiel: Wir haben einen Pod namens "frontend" für einen Apache-Server mit 10 Replicas:
```console
Saschas-MacBook-Pro:deployments sascha$ cat frontend.yaml 
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: frontend
  name: frontend
spec:
  replicas: 10
  selector:
    matchLabels:
      app: frontend
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 2
      maxSurge: 2
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - image: httpd:2-alpine3.24
        name: httpd
        resources: {}
status: {}
```
Diese starten wir mit ```k apply -f frontend.yaml```. Dann sehen wir die zehn laufenden Pods:
```console
Saschas-MacBook-Pro:utm-backup-manager sascha$ kgp
NAME                       READY   STATUS    RESTARTS   AGE
frontend-ff5bd4cc9-42t7c   1/1     Running   0          3s
frontend-ff5bd4cc9-6gbxj   1/1     Running   0          3s
frontend-ff5bd4cc9-bgswm   1/1     Running   0          3s
frontend-ff5bd4cc9-gdxmd   1/1     Running   0          3s
frontend-ff5bd4cc9-gmfzx   1/1     Running   0          3s
frontend-ff5bd4cc9-hcrt6   1/1     Running   0          3s
frontend-ff5bd4cc9-plh87   1/1     Running   0          3s
frontend-ff5bd4cc9-sl9d6   1/1     Running   0          3s
frontend-ff5bd4cc9-tfgbq   1/1     Running   0          3s
frontend-ff5bd4cc9-vdwjp   1/1     Running   0          3s
```
Zuerst schauen wir uns die existierenden Services an:
```console
Saschas-MacBook-Pro:utm-backup-manager sascha$ k get service
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.43.0.1       <none>        443/TCP   68d
my-app       ClusterIP   10.43.223.180   <none>        80/TCP    67d
```
Einen eigenen Service können wir jetzt manuell anlegen mit ```k expose```:
```console
Saschas-MacBook-Pro:utm-backup-manager sascha$ k expose deployment frontend --port 8081 
service/frontend exposed
Saschas-MacBook-Pro:utm-backup-manager sascha$ k get service -o wide
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE    SELECTOR
frontend     ClusterIP   10.43.166.194   <none>        8081/TCP   102s   app=frontend
kubernetes   ClusterIP   10.43.0.1       <none>        443/TCP    68d    <none>
my-app       ClusterIP   10.43.223.180   <none>        80/TCP     67d    app=my-app
```
Der Service lauscht nun auf dem Port 8081, den wir ihm mitgegeben haben. Er stellt ebenfalls einen Loadbalancer zwischen den Pods dar. Der Service hat eine eigene IP-Adresse und einen eigenen Namen. Also ein einziger Endpoint, über den andere Anwendungen oder Services die Pods erreichen können.

Ein Fully Qualified Name für einen Service-Host setzt sich zusammen aus:

`<servicename>.<namespace>.svc.cluster.local`

Also zum Beispiel: `frontend.default.svc.cluster.local` in unserem Fall hier.

# Existierenden Pod mit existierendem Service verknüpfen
Damit ein Service (nachträglich) einen existierenden Pod exposen kann, muss im YAML des Services als `selector` das Label stehen, das den Pod identifiziert.

## Beispiel-Pod:
```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    tier: db
  name: redis
spec:
  containers:
  - image: redis:alpine
    name: redis
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```
## Beispiel-Service:
```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app: redis
    tier: db
  name: redis-service
spec:
  ports:
  - port: 6379
    protocol: TCP
    targetPort: 6379
  selector:
    tier: db
  type: ClusterIP
status:
  loadBalancer: {}
```
Über das Label `tier: db` kann der Service die Verknüpfung zum Pod herstellen.

# Pod anlegen und direkt exposen
Man kann auch direkt beim Anlegen eines Pods implizit einen Service mit anlegen. 

Die aufwendigere Form ist:
```bash
$ kubectl run httpd --image=httpd:alpine && kubectl expose pod httpd --port=80
```

Einfacher geht es mit:
```
$ kubectl run httpd --image=httpd:alpine --port=80 --expose
```
# Service löschen
Ganz simpel mit `k delete svc <servicename>`. Also z. B.:
```console
Saschas-MacBook-Pro:utm-backup-manager sascha$ k delete svc my-app
service "my-app" deleted from default namespace
```


# NodePort-Service
Wenn man einen NodePort-Service verwendet, dann kann man mit der Portnummer die Pods direkt über die IP-Adresse des Nodes erreichen. Schauen wir uns das mal an:

```console
Saschas-MacBook-Pro:utm-backup-manager sascha$ k get nodes -o wide
NAME                   STATUS   ROLES           AGE   VERSION        INTERNAL-IP    EXTERNAL-IP    OS-IMAGE             KERNEL-VERSION           CONTAINER-RUNTIME
lima-rancher-desktop   Ready    control-plane   68d   v1.36.4+k3s1   192.168.5.15   192.168.64.6   Alpine Linux v3.24   6.18.60-0-virt (arm64)   docker://29.9.2
```
Der aktuelle Node "lima-rancher-desktop" hat nach außen die IP-Adresse 192.168.64.6. Wenn ich also zum Beispiel den Port 7070 in einem NodePort-Service verwenden würde, könnte ich direkt über 192.168.64.6:7070 auf meine Apache-Server zugreifen.

_Achtung:_ Da Kubernetes den ganzen Netzwerk-Traffic schon handhabt, muss/sollte man NodePorts in Produktivumgebungen nicht verwenden. In einem Homelab gern, aber ansonsten lieber vermeiden.

# LoadBalancer-Service
Im Beispiel "frontend" von oben sehen wir, dass dieser Service vom Typ "ClusterIP" keine EXTERNAL-IP hat. Ein LoadBalancer wäre von außen erreichbar und hat dann eine externe IP-Adresse.

Legt man einen LoadBalancer-Service an, so erzeugt der Cloud-Controller in Azure dafür einen Zugang über eine externe IP-Adresse. In Rancher Desktop geht das aber auch:
```console
Saschas-MacBook-Pro:deployments sascha$ k edit svc frontend 
# Please edit the object below. Lines beginning with a '#' will be ignored,
# and an empty file will abort the edit. If an error occurs while saving this file will be
# reopened with the relevant failures.
#
apiVersion: v1
kind: Service
metadata:
  creationTimestamp: "2026-12-09T15:30:44Z"
  labels:
    app: frontend
  name: frontend
  namespace: default
  resourceVersion: "54972"
  uid: 2120211c-d21a-4aa0-bef7-95e368e83c57
spec:
  clusterIP: 10.43.166.194
  clusterIPs:
  - 10.43.166.194
  internalTrafficPolicy: Cluster
  ipFamilies:
  - IPv4
  ipFamilyPolicy: SingleStack
  ports:
  - port: 8081
    protocol: TCP
    targetPort: 8081
  selector:
    app: frontend
  sessionAffinity: None
  type: ClusterIP
status:
  loadBalancer: {}
```
Hier ändern wir die Zeile "spec.type: ClusterIP" in "LoadBalancer" und speichern mit `:wq`.
Anschließend schauen wir uns die Services noch mal an:

```console
Saschas-MacBook-Pro:deployments sascha$ k get svc
NAME         TYPE           CLUSTER-IP      EXTERNAL-IP    PORT(S)          AGE
frontend     LoadBalancer   10.43.166.194   192.168.64.6   8081:30331/TCP   30m
kubernetes   ClusterIP      10.43.0.1       <none>         443/TCP          68d
```
Wir sehen: Jetzt hat unser Service "frontend" die externe IP-Adresse 192.168.64.6" und lauscht auf dem Port 30331.

# Mealie-Anwendung von außen erreichbar machen
Im mealie-Namespace hatten wir bei der Übung ein Deployment eines Pods mit einer Replica angelegt, das auf dem Port 9000 hört.
```console 
$ cat ~/Project/Kubernetes-Course/homelab/mealie/deployment.yaml
```
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: mealie
  name: mealie
  namespace: mealie
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mealie
  template:
    metadata:
      labels:
        app: mealie
    spec:
      containers:
      - image: ghcr.io/mealie-recipes/mealie:v3.32.0
        name: mealie
        ports: 
        - containerPort: 9000
```
Den Port können wir jetzt exponieren.
```console 
Saschas-MacBook-Pro:mealie sascha$ k get service
No resources found in mealie namespace.

Saschas-MacBook-Pro:mealie sascha$ k expose deployment mealie --port 9000
service/mealie exposed
```
Jetzt existiert ein Service vom Typ "ClusterIP", der eine IP-Adresse und den Port 9000 zur Anwendung bereitstellt.
```console 
Saschas-MacBook-Pro:mealie sascha$ k get service
NAME     TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
mealie   ClusterIP   10.43.233.75   <none>        9000/TCP   4m58s
```
Die Anwendung hat also die Cluster-IP-Adresse `10.43.233.75:9000`. 

Analog zu unserem direkten Port-Forwarding auf den Pod können wir ein Port-Forwarding auch auf den Service einrichten.

```console
Saschas-MacBook-Pro:mealie sascha$ k port-forward services/mealie 9000:9000 
Forwarding from 127.0.0.1:9000 -> 9000
Forwarding from [::1]:9000 -> 9000
```  
Wenn man den Prozess oben abbricht, ist das Port-Forwarding aber futsch und die Anwendung ist nicht mehr erreichbar. Es muss also ein LoadBalancer-Service her, der das Forwarding übernimmt.

```console
Saschas-MacBook-Pro:mealie sascha$ k get service mealie -o yaml > service.yaml
Saschas-MacBook-Pro:mealie sascha$ vi service.yaml
```
```yaml
apiVersion: v1
kind: Service
metadata:
  creationTimestamp: "2026-12-09T16:25:35Z"
  labels:
    app: mealie
  name: mealie
  namespace: mealie
  resourceVersion: "56405"
  uid: 4bad4349-efd5-4045-bb15-6ba9bd16ece8
spec:
  clusterIP: 10.43.67.52
  clusterIPs:
  - 10.43.67.52
  internalTrafficPolicy: Cluster
  ipFamilies:
  - IPv4
  ipFamilyPolicy: SingleStack
  ports:
  - port: 9000
    protocol: TCP
    targetPort: 9000
  selector:
    app: mealie
  sessionAffinity: None
  type: ClusterIP
status:
  loadBalancer: {}
```
Hier löschen wir eine Reihe nicht benötigter Zeilen und ändern den Typ "ClusterIP" in "LoadBalancer"...
```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app: mealie
  name: mealie
  namespace: mealie
spec:
  ports:
  - port: 9000
    protocol: TCP
    targetPort: 9000
  selector:
    app: mealie
  type: LoadBalancer
``` 
Speichern wieder mit `:wq`.

Den bereits existierenden Service vom Typ "ClusterIP" müssen wir nun löschen, bevor wir ihn als "LoadBalancer" neu anlegen:
```console
Saschas-MacBook-Pro:mealie sascha$ k get svc
NAME     TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)    AGE
mealie   ClusterIP   10.43.67.52   <none>        9000/TCP   5m37s
Saschas-MacBook-Pro:mealie sascha$ k delete svc mealie
service "mealie" deleted from mealie namespace
Saschas-MacBook-Pro:mealie sascha$ k apply -f service.yaml 
service/mealie created
Saschas-MacBook-Pro:mealie sascha$ k get svc
NAME     TYPE           CLUSTER-IP      EXTERNAL-IP    PORT(S)          AGE
mealie   LoadBalancer   10.43.238.128   192.168.64.6   9000:30101/TCP   2m15s
```
Ab sofort ist unsere Mealie-Anwendung auch im Netzwerk über "192.168.64.6:9000" erreichbar. Ohne laufenden Prozess für das Port-Forwarding.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](07a%20-%20Networking-Grundlagen.md) · [Nächste Lektion →](08%20-%20Ingresses.md)

## Verwandte Notizen

- [06 - Namespaces](06%20-%20Namespaces.md)
- [07a - Networking-Grundlagen](07a%20-%20Networking-Grundlagen.md)
- [08 - Ingresses](08%20-%20Ingresses.md)
- [05 - Services mit K9s](../02%20-%20K9s/05%20-%20Services%20mit%20K9s.md)
- [06 - LoadBalancer für Monitoring](../04%20-%20Monitoring/06%20-%20LoadBalancer%20f%C3%BCr%20Monitoring.md)
- [03 - Helm-Ressourcen](../03%20-%20Helm/03%20-%20Helm-Ressourcen.md)
