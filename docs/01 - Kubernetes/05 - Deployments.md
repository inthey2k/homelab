# Lektion 5 Deployments

Ein Deployment gibt an, wie mit mehreren Pods zu verfahren ist. Man erzeugt es mit dem Kommando "`kubectl create deployment`"

Beispiel: `kubectl create deployment my-test --image=httpd --replicas=3`

Damit erzeugt man drei Pods mit Apache-Servern:

```console
Saschas-MacBook-Pro:homelab sascha$ k create deployment my-test --image=httpd --replicas=3
deployment.apps/my-test created
Saschas-MacBook-Pro:homelab sascha$ kgpw
NAME                       READY   STATUS    RESTARTS   AGE   IP           NODE                   NOMINATED NODE   READINESS GATES
apache                     1/1     Running   0          24h   10.42.0.36   lima-rancher-desktop   <none>           <none>
my-test-75dfc57755-2hx9l   1/1     Running   0          4s    10.42.0.46   lima-rancher-desktop   <none>           <none>
my-test-75dfc57755-vn7tj   1/1     Running   0          4s    10.42.0.44   lima-rancher-desktop   <none>           <none>
my-test-75dfc57755-xclp5   1/1     Running   0          4s    10.42.0.45   lima-rancher-desktop   <none>           <none>
nginx-from-docs            1/1     Running   0          51m   10.42.0.40   lima-rancher-desktop   <none>           <none>
Saschas-MacBook-Pro:homelab sascha$
```

- Analog zum Ausgeben eines YAML files für einen Pod kann man das auch bei Deployments mit einem Dry Run machen:

```console
Saschas-MacBook-Pro:homelab sascha$ k create deployment my-test --dry-run=client --image=httpd --replicas=5 -o yaml > test-deployment.yaml
```

Damit hat man dann eine YAML-Datei wie diese:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: my-test
  name: my-test
spec:
  replicas: 5
  selector:
    matchLabels:
      app: my-test
  strategy: {}
  template:
    metadata:
      labels:
        app: my-test
    spec:
      containers:
      - image: httpd
        name: httpd
        resources: {}
status: {}
```

Was hier unter "template" steht, ist das Manifest, das einen Pod beschreibt

Das erzeugte YAML anwenden:

```console
Saschas-MacBook-Pro:homelab sascha$ k apply -f test-deployment.yaml
Warning: resource deployments/my-test is missing the kubectl.kubernetes.io/last-applied-configuration annotation which is required by kubectl apply. kubectl apply should only be used on resources created declaratively by either kubectl create --save-config or kubectl apply. The missing annotation will be patched automatically.
deployment.apps/my-test configured
Saschas-MacBook-Pro:homelab sascha$ kgpw
NAME                       READY   STATUS    RESTARTS   AGE     IP           NODE                   NOMINATED NODE   READINESS GATES
apache                     1/1     Running   0          24h     10.42.0.36   lima-rancher-desktop   <none>           <none>
my-test-75dfc57755-2hx9l   1/1     Running   0          5m13s   10.42.0.46   lima-rancher-desktop   <none>           <none>
my-test-75dfc57755-9tvbt   1/1     Running   0          18s     10.42.0.47   lima-rancher-desktop   <none>           <none>
my-test-75dfc57755-pcqnv   1/1     Running   0          18s     10.42.0.48   lima-rancher-desktop   <none>           <none>
my-test-75dfc57755-vn7tj   1/1     Running   0          5m13s   10.42.0.44   lima-rancher-desktop   <none>           <none>
my-test-75dfc57755-xclp5   1/1     Running   0          5m13s   10.42.0.45   lima-rancher-desktop   <none>           <none>
nginx-from-docs            1/1     Running   0          56m     10.42.0.40   lima-rancher-desktop   <none>           <none>
```

Es laufen also jetzt die 5 Instanzen des httpd-Pods, wie im YAML beschrieben.

Replica Sets werden vom Deployment gesteuert. Das sind die tatsächlichen Repliken der Pods

```console
Saschas-MacBook-Pro:homelab sascha$ k get replicasets.apps
NAME                 DESIRED   CURRENT   READY   AGE
my-test-75dfc57755   5         5         5       6m54s
Saschas-MacBook-Pro:homelab sascha$ k describe replicasets.apps my-test-75dfc57755
Name:           my-test-75dfc57755
Namespace:      default
Selector:       app=my-test,pod-template-hash=75dfc57755
Labels:         app=my-test
                                pod-template-hash=75dfc57755
Annotations:    deployment.kubernetes.io/desired-replicas: 5
                                deployment.kubernetes.io/max-replicas: 7
                                deployment.kubernetes.io/revision: 1
Controlled By:  Deployment/my-test
Replicas:       5 current / 5 desired
Pods Status:    5 Running / 0 Waiting / 0 Succeeded / 0 Failed
Pod Template:
  Labels:  app=my-test
                   pod-template-hash=75dfc57755
  Containers:
   httpd:
        Image:         httpd
        Port:          <none>
        Host Port:     <none>
        Environment:   <none>
        Mounts:        <none>
  Volumes:         <none>
  Node-Selectors:  <none>
  Tolerations:     <none>
Events:
  Type    Reason            Age    From                   Message
  ----    ------            ----   ----                   -------
  Normal  SuccessfulCreate  8m19s  replicaset-controller  Created pod: my-test-75dfc57755-vn7tj
  Normal  SuccessfulCreate  8m19s  replicaset-controller  Created pod: my-test-75dfc57755-2hx9l
  Normal  SuccessfulCreate  8m19s  replicaset-controller  Created pod: my-test-75dfc57755-xclp5
  Normal  SuccessfulCreate  3m24s  replicaset-controller  Created pod: my-test-75dfc57755-pcqnv
  Normal  SuccessfulCreate  3m24s  replicaset-controller  Created pod: my-test-75dfc57755-9tvbt
Saschas-MacBook-Pro:homelab sascha$
```

WICHTIG: Kubernetes verwaltet die Replica Sets selbst. Die sollte man als User bzw. Admin nicht anfassen. Man KANN es, aber das ist nicht der richtige Weg.

Siehe https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/#when-to-use-a-replicaset

Ein sehr schönes Feature ist das Rolling Update, bei dem Kubernetes bei Änderungen einen Pod nach dem anderen aktualisiert. Die Alternative wäre "Recreate". Da werden dann alle gekillt und neu gebaut.

Beispiel: Wir ändern im YAML file den Namen des Images für Apache in ein bestimmtes Tag (siehe https://hub.docker.com/_/httpd#supported-tags-and-respective-dockerfile-links). Nehmen wir z. B. "alpine3.24".

Wir ändern also die Datei, indem wir das Tag hinter dem Image ergänzen:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: my-test
  name: my-test
spec:
  replicas: 10
  selector:
    matchLabels:
      app: my-test
  strategy: {}
  template:
    metadata:
      labels:
        app: my-test
    spec:
      containers:
      - image: httpd:alpine3.24
        name: httpd
        resources: {}
status: {}
```

In einer Shell setzen wir das folgende Kommando ab, um die Änderungen an den Pods live zu beobachten:

```console
Saschas-MacBook-Pro:homelab sascha$ watch -n 2 "kubectl get pods"
```

Damit wird alle zwei Sekunden das Kommando "kubectl get pods" neu ausgeführt. So sehen wir die Statusänderungen live.

In einem anderen Fenster führen wir aus: `kubectl apply -f test-deployment.yaml`

Dann sehen wir im ersten Fenster die Updates laufen:

```console
Every 2,0s: kubectl get pods                         Saschas-MacBook-Pro.local: Sa.  5 Dez. 19:00:36 2026
                                                                                                                                                                                        in 0,067s (0)
NAME                      READY   STATUS              RESTARTS   AGE
apache                    1/1     Running             0          24h
my-test-588c6b8f8-2fmdq   0/1     ContainerCreating   0          4s
my-test-588c6b8f8-7wtd4   0/1     ContainerCreating   0          1s
my-test-588c6b8f8-clgmc   0/1     ContainerCreating   0          1s
my-test-588c6b8f8-qflpn   1/1     Running             0          4s
my-test-588c6b8f8-rf4z9   1/1     Running             0          4s
my-test-588c6b8f8-ss4tr   0/1     ContainerCreating   0          4s
my-test-588c6b8f8-z7tbp   0/1     ContainerCreating   0          4s
my-test-8b9f9587f-4bpk4   1/1     Terminating         0          6m36s
my-test-8b9f9587f-4wv8k   0/1     Completed           0          6m32s
my-test-8b9f9587f-5phq8   1/1     Running             0          6m40s
my-test-8b9f9587f-cczks   1/1     Running             0          6m40s
my-test-8b9f9587f-d6nlh   1/1     Running             0          6m40s
my-test-8b9f9587f-fcwbn   1/1     Running             0          6m35s
my-test-8b9f9587f-kkdpk   1/1     Running             0          6m33s
my-test-8b9f9587f-l4xrs   1/1     Running             0          6m34s
my-test-8b9f9587f-w2gxl   0/1     Completed           0          6m40s
my-test-8b9f9587f-wqtzn   1/1     Terminating         0          6m40s
nginx-from-docs           1/1     Running             0          93m
```

Nach einer Weile sind dann wieder alle im Status "Running", wenn das Update auf das neue Image fertig ist.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](04%20-%20Interaktionen%20mit%20Pods.md) · [Nächste Lektion →](06%20-%20Namespaces.md)

## Verwandte Notizen

- [04 - Deployments mit K9s](../02%20-%20K9s/04%20-%20Deployments%20mit%20K9s.md)
- [03 - Helm-Ressourcen](../03%20-%20Helm/03%20-%20Helm-Ressourcen.md)
