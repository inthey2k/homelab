# Kubernetes Course Notes

## Lektion 1 Installation von Rancher Desktop, kubectl und k9s

```console
Saschas-MacBook-Pro:utm-backup-manager sascha$ brew install rancher-desktop kubectl k9s
```

- Anschließend überprüfen, ob alles läuft.

- Desktop starten über Application Menü in MacOS

- kubectl testen mit:

```console
Saschas-MacBook-Pro:utm-backup-manager sascha$ kubectl get pods -A
NAMESPACE     NAME                                      READY   STATUS      RESTARTS      AGE
kube-system   coredns-54996dc9b4-4rf9r                  1/1     Running     1 (61d ago)   63d
kube-system   helm-install-traefik-crd-fm7tx            0/1     Completed   0             63d
kube-system   helm-install-traefik-dfmch                0/1     Completed   2 (63d ago)   63d
kube-system   local-path-provisioner-77b9867795-h7lhm   1/1     Running     1 (61d ago)   63d
kube-system   metrics-server-6dc596dfb8-68drn           1/1     Running     1 (61d ago)   63d
kube-system   svclb-traefik-1a9e7a4b-fbgmm              2/2     Running     2 (61d ago)   63d
kube-system   traefik-59b7647586-56gxw                  1/1     Running     1 (61d ago)   63d
```

- k9s testen mit:

```console
Saschas-MacBook-Pro:~ sascha$ k9s
Context: rancher-desktop [RW]                     <0> all       <a>       Attach       <ctrl-k>  Kill            <o> Show Node             ____  __ ________
Cluster: rancher-desktop                          <1> default   <ctrl-d>  Delete       <l>       Logs            <f> Show PortForward     |    |/  /   __   \______
User:    rancher-desktop                                        <d>       Describe     <p>       Logs Previous   <t> Transfer             |       /\____    /  ___/
K9s Rev: v0.51.0                                                <e>       Edit         <shift-f> Port-Forward    <w> Warp To Namespace    |    \   \  /    /\___  \
K8s Rev: v1.36.4+k3s1                                           <?>       Help         <z>       Sanitize        <y> YAML                 |____|\__ \/____//____  /
CPU:     9%                                                     <shift-j> Jump Owner   <s>       Shell                                             \/           \/
MEM:     32%
┌────────────────────────────────────────────────────────────────────────── pods(all)[7] ───────────────────────────────────────────────────────────────────────────┐┐
│ NAMESPACE    NAME↑                                    PF READY STATUS     RESTARTS CPU %CPU/R %CPU/L MEM %MEM/R %MEM/L IP           NODE                   AGE    ││
│ kube-system  coredns-54996dc9b4-4rf9r                 ●  1/1   Running           1   2      2    n/a  80    115     47 10.42.0.21   lima-rancher-desktop   63d    ││
│ kube-system  helm-install-traefik-crd-fm7tx           ●  0/1   Completed         0   0      0      0   0      0      0 n/a          lima-rancher-desktop   63d    ││
│ kube-system  helm-install-traefik-dfmch               ●  0/1   Completed         2   0      0      0   0      0      0 n/a          lima-rancher-desktop   63d    ││
│ kube-system  local-path-provisioner-77b9867795-h7lhm  ●  1/1   Running           1   1    n/a    n/a  57    n/a    n/a 10.42.0.19   lima-rancher-desktop   63d    ││
│ kube-system  metrics-server-6dc596dfb8-68drn          ●  1/1   Running           1   6      6    n/a  90    129    n/a 10.42.0.22   lima-rancher-desktop   63d    ││
│ kube-system  svclb-traefik-1a9e7a4b-fbgmm             ●  2/2   Running           2   0    n/a    n/a   3    n/a    n/a 10.42.0.18   lima-rancher-desktop   63d    ││
│ kube-system  traefik-59b7647586-56gxw                 ●  1/1   Running           1   1    n/a    n/a 179    n/a    n/a 10.42.0.20   lima-rancher-desktop   63d    ││
│                                                                                                                                                                   ││
│                                                                                                                                                                   ││
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘┘
<pod>
```

- "0" drücken, um alle Pods anzuzeigen, auch die nicht aktiven

- ":q", wie in vi, um k9s zu verlassen

### Command Completion (siehe auch https://kubernetes.io/docs/reference/kubectl/quick-reference/)

- Damit die Kommandos für kubectl kann man mit der Tab-Taste vervollständigen, kann (z. B. "kubectl r" + Tab --> "kubectl run"), muss man die .bashrc bearbeiten und folgende Zeilen einfügen.

```bash
[[ -r "/opt/homebrew/etc/profile.d/bash_completion.sh" ]] && . "/opt/homebrew/etc/profile.d/bash_completion.sh"

     ### Kubernetes Completion
     source <(kubectl completion bash)

     ### kubectl completion
     complete -o default -F __start_kubectl k
```

## Lektion 2 Was ist Kubernetes und wofür braucht man das?

- Im Grunde ist Kubernetes eine Sammlung von VMs, die geordnet miteinander kommunizieren können, um die Arbeitslast aufzuteilen.

- Darüber gibt es eine Steuerungsschicht, und die VMs sind jetzt Worker Nodes

- Als Admin kann man dann sagen "Ich möchte von Image XY jetzt 40 Replicas haben und starten". Das Image wird durch eine YAML-Datei beschrieben.

- Kubernetes kann dann berechnen, wieviele Nodes für die Anwendung benötigt werden, den Cluster skalieren und sie nach Bedarf erzeugen, um die Instanzen der Anwendung XY laufen zu lassen.

- Wenn dann z. B. ein Container crasht, kann Kubernetes automatisch einen neuen starten, um die Zahl 40 einzuhalten

- Man kann auch regel- oder zeitplangesteuert automatisch neue Nodes hinzufügen oder sie entfernen, je nach Last auf dem System

## Lektion 3 Erste Pods starten

- Ein Pod ist eine Sammlung bzw. Gruppierung von Containern und enthält Netzwerk- und Storage-Info, die sich die Container teilen.

- Es gibt:

- "Single Container" - Am häufigsten, da Kubernetes keine Container direkt verwaltet

- "Multiple Container" - Ein Pod mit mehreren Containern, die zusammen gehören

- "Init-Container" - kann z. B. prüfen, ob bestimmte Voraussetzungen für einen Start gegeben sind. Z. B., ob eine DB erreichbar ist. Schlägt das fehl, wird der Pod nicht gestartet, weil sinnlos.

- "Ephemeral Container" - Kann in einen laufenden Pod 'injiziert' werden zum Debugging

- Starten eines Pods auf der shell: `$> kubectl run <name> --image=<image>`

- hier ist der Name frei bestimmbar, das Image muss in der Docker-Registry auffindbar sein.

Beispiel: `kubectl run apache2 --image=httpd` startet einen Pod mit Apache2 (httpd) Webserver

Kubernetes sorgt dafür, dass das Ding läuft. Wenn ich den Pod im Rancher Desktop stoppe, wird der automatisch neu gestartet.

- Wenn ich den Pod nicht automatisch neustarten lassen will, dann muss ich die Option `--restart=Never` mitgeben.

- `kubectl get pods`  Zeigt alle Pods im aktuellen Namespace

- `kubectl describe pod apache2`  Zeigt die Infos über den laufenden Pod dieses Namens

## Lektion 4 Pod aus YAML-Datei anlegen.

Um das Grundgerüst für eine solche YAML-Datei zu bekommen, lassen wir Kubernetes ein Beispiel erzeugen.

```bash
kubectl run my-nginx-from-yaml --image=nginx --dry-run=client -o yaml > nginx-from-yaml.yaml
```

Dieses Kommando simuliert den Request an den Cluster, einen neuen Pod zu erzeugen.

`my-nginx-from-yaml` ist der Name des Pods

`--image=nginx` bestimmt, welches Image aus dem Repository dafür verwendet wird

`--dry-run=client` bedeutet, dass der Request ausgegeben wird, ohne diesen abzusenden

`-o yaml` ist das Outputformat

Das ganze wird dann umgeleitet in die Datei `nginx-from-yaml.yaml`

Ergebnis:

```console
Saschas-MacBook-Pro:homelab sascha$ cat nginx-from-yaml.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: nginx-from-yaml
  name: nginx-from-yaml
spec:
  containers:
  - image: nginx
    name: nginx-from-yaml
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```

Davon braucht man aber effektiv minimal nur:

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: nginx-from-yaml
    method: from-code
  name: nginx-from-yaml
spec:
  containers:
  - image: nginx
    name: nginx-from-yaml
```

- Um aus der YAML-Datei einen Pod zu erzeugen, gibt es zwei Möglichkeiten:

- `kubectl create --save-config -f nginx-from-yaml.yaml` (Legt den Pod neu an) oder

- `kubectl apply -f nginx-from-yaml.yaml`  (Wendet Änderungen an der Datei an, legt aber auch neue Pods an, wenn der Name noch nicht existiert)

- `kubectl describe pod nginx-from-yaml`  Zeigt dann die Infos über den laufenden Pod

## Lektion 5 Interaktionen mit einem Pod

- Erweiterte Auflistung der aktuellen Pods in dem Namespace:

```console
Saschas-MacBook-Pro:homelab sascha$  k get pods -o wide
NAME              READY   STATUS    RESTARTS   AGE   IP           NODE                   NOMINATED NODE   READINESS GATES
apache            1/1     Running   0          23h   10.42.0.36   lima-rancher-desktop   <none>           <none>
nginx-from-docs   1/1     Running   0          11m   10.42.0.40   lima-rancher-desktop   <none>           <none>
nginx-from-yaml   1/1     Running   0          27m   10.42.0.38   lima-rancher-desktop   <none>           <none>
Saschas-MacBook-Pro:homelab sascha$ k delete pod nginx-from-yaml
pod "nginx-from-yaml" deleted from default namespace
```

- Kommando IN EINEM Pod ausführen:

Die Option "`-it`" bedeutet quasi "interaktive Shell", dabei ist i=StdIn wird an Container geleitet, und t=StdIn ist ein TTY

```console
Saschas-MacBook-Pro:homelab sascha$ k exec -it nginx-from-docs -- /bin/bash
root@nginx-from-docs:/#
```

- Jetzt ist man IM pod

```console
root@nginx-from-docs:/# cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 9 (stretch)"
NAME="Debian GNU/Linux"
VERSION_ID="9"
VERSION="9 (stretch)"
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"

root@nginx-from-docs:/# cd /etc/nginx
root@nginx-from-docs:/etc/nginx# ls -la
total 48
drwxr-xr-x 3 root root 4096 Mar 27  2019 .
drwxr-xr-x 1 root root 4096 Dec  5 16:26 ..
drwxr-xr-x 2 root root 4096 Mar 27  2019 conf.d
-rw-r--r-- 1 root root 1007 Dec  4  2018 fastcgi_params
-rw-r--r-- 1 root root 2837 Dec  4  2018 koi-utf
-rw-r--r-- 1 root root 2223 Dec  4  2018 koi-win
-rw-r--r-- 1 root root 5170 Dec  4  2018 mime.types
lrwxrwxrwx 1 root root   22 Dec  4  2018 modules -> /usr/lib/nginx/modules
-rw-r--r-- 1 root root  643 Dec  4  2018 nginx.conf
-rw-r--r-- 1 root root  636 Dec  4  2018 scgi_params
-rw-r--r-- 1 root root  664 Dec  4  2018 uwsgi_params
-rw-r--r-- 1 root root 3610 Dec  4  2018 win-utf
root@nginx-from-docs:/etc/nginx#
```

- Man sieht: es ist hier ein voll funktionsfähiges Linux-Betriebssystem. In diesem Fall Debian

- Verlassen des Pods mit Ctrl+D, dann ist man zurück auf der Shell des Hosts

- Man kann auch von einem Pod aus einen anderen anfunken. Z. B. ein ping vom apache-Pod auf den nginx-Pod:

```console
Saschas-MacBook-Pro:homelab sascha$ k exec -it apache -- /bin/bash
root@apache:/usr/local/apache2# apt upgrade && apt install curl iputils-ping
root@apache:/usr/local/apache2# ping -c2 10.42.0.40
PING 10.42.0.40 (10.42.0.40) 56(84) bytes of data.
64 bytes from 10.42.0.40: icmp_seq=1 ttl=64 time=0.120 ms
64 bytes from 10.42.0.40: icmp_seq=2 ttl=64 time=0.150 ms

--- 10.42.0.40 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1064ms
rtt min/avg/max/mdev = 0.120/0.135/0.150/0.015 ms
root@apache:/usr/local/apache2# curl 10.42.0.40
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
        body {
                width: 35em;
                margin: 0 auto;
                font-family: Tahoma, Verdana, Arial, sans-serif;
        }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
root@apache:/usr/local/apache2#
```

Ctrl+D zum Beenden

## Lektion 6 Deployments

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

- Das erzeugte YAML anwenden:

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

- Replica Sets werden vom Deployment gesteuert. Das sind die tatsächlichen Repliken der Pods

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

- Ein sehr schönes Feature ist das Rolling Update, bei dem Kubernetes bei Änderungen einen Pod nach dem anderen aktualisiert. Die Alternative wäre "Recreate". Da werden dann alle gekillt und neu gebaut.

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

## Lektion 7 Namespaces

Namespaces sind eine logische Gruppierung von Ressourcen in einem Kubernetes Cluster. Mit ihnen kann man auch Zugriffe zwischen Ressourcen trennen, die in verschiedenen Namespaces laufen. Z. B. für verschiedene User oder Teams. Kubernetes selbst empfiehlt, Namespaces erst bei Clustern mit sehr vielen Usern zu verwenden. Bei nur wenigen Dutzend soll man das vermeiden.

Auf Produktionsumgebungen jedoch sollen Anwendungen nach Möglichkeit NICHT im Namespace „default“ laufen, sondern einen eigenen bekommen. So sieht ein Create als Dry Run aus:

```console
Saschas-MacBook-Pro:homelab sascha$ k create namespace mealie --dry-run=client -o yaml
```

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: mealie
spec: {}
status: {}
```

Um einen Pod in einem bestimmten Namespace anzulegen:

```console
Saschas-MacBook-Pro:homelab sascha$ k run mischa-mealie --image=httpd --namespace mealie
pod/mischa-mealie created
```

Den Namespace im aktuellen Kontext ändern, sonst sieht man „default“:

```console
Saschas-MacBook-Pro:homelab sascha$ k config current-context
rancher-desktop
Saschas-MacBook-Pro:homelab sascha$ k config set-context --current --namespace=mealie
Context "rancher-desktop" modified.
Saschas-MacBook-Pro:homelab sascha$ k get pods
NAME            READY   STATUS    RESTARTS   AGE
mischa-mealie   1/1     Running   0          2m59s
```

Jetzt endlich die Mealie-App in dem neuen Namespace deployen.

Dazu erzeugen wir uns erst einmal ein Grundgerüst mit

```bash
k create deployment mealie –dry-run=client -o yaml > deployment.yaml
```

Das Ergebnis bearbeiten wir dann so:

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
      - image: ghcr.io/mealie-recipes/mealie:v3.30.0
        name: mealie
        ports:
        - containerPort: 9000
```

Das Image liegt auf github und nicht im Docker-Hub. Hier geben wir jetzt mal absichtlich nicht die neueste Version von Mealie an, sondern eine ältere Version 3.30, um später ein Update testen zu können.

Zusätzlich fügen wir die Eigenschaft „ports“ ein, um den Port 9000 nach außen zu exposen.

Damit die Anwendung dann auch über den Port 9000 erreichbar ist, müssen wir ein Port-Forwarding konfigurieren:

```console
Saschas-MacBook-Pro:mealie sascha$ k port-forward pods/mealie-6c5cd9fdf4-49lwc 9000:9000
Forwarding from 127.0.0.1:9000 -> 9000
Forwarding from [::1]:9000 -> 9000
```

Das Terminal bleibt an der Stelle offen, weil das Port-Forwarding ein aktiver Vordergrundprozess ist. Wir können derweil im Browser http://localhost:9000 aufrufen, um die Anwendung zu sehen.

![Mealie im Browser](mealie-screenshot.png)

Mit jedem Klick sieht man dann auf der Konsole:

```console
Handling connection for 9000
```

Jetzt aktualisieren wir die Versionsnummer in der `deployment.yaml` auf `v3.32.0` und wenden diese an.

```console
$> k apply -f deployment.yaml
```

Dann sieht man, wenn man die Pod-Liste beobachtet, sehr schön, wie Kubernetes einen neuen Container erzeugt (das Image herunterzuladen dauert ein paar Sekunden), während der erste Container noch läuft. Dann startet es den neuen Container und stoppt den alten. Fertig! MAGIE!

```console
Every 2,0s: kubectl get pods                         Saschas-MacBook-Pro.local: Mo.  7 Dez. 14:18:46 2026
                                                                                            in 0,109s (0)
NAME                      READY   STATUS              RESTARTS   AGE
mealie-6c5cd9fdf4-49lwc   1/1     Running             0          20m
mealie-bcfd4df44-x265p    0/1     ContainerCreating   0          14s
```

Für einen Bruchteil einer Sekunde laufen beide gleichzeitig, während Kubernetes prüft, ob der neue Container korrekt läuft.
