# Kubernetes Course Notes

## Lektion 1 Installation von Rancher Desktop, kubectl und k9s

```console
Saschas-MacBook-Pro:homelab sascha$ brew install rancher-desktop kubectl k9s
```

- Anschließend überprüfen, ob alles läuft.
- Desktop über Application Menü in macOS starten
- kubectl testen mit:

```console
Saschas-MacBook-Pro:homelab sascha$ kubectl get pods -A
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

### Command Completion aktivieren (siehe auch https://kubernetes.io/docs/reference/kubectl/quick-reference/)

- Damit man die Kommandos für `kubectl` mit der Tab-Taste vervollständigen kann (z. B. "kubectl r" + Tab → "kubectl run"), muss man `.bashrc` bearbeiten und folgende Zeilen einfügen.

```bash
[[ -r "/opt/homebrew/etc/profile.d/bash_completion.sh" ]] && . "/opt/homebrew/etc/profile.d/bash_completion.sh"

     ### Kubernetes Completion
     source <(kubectl completion bash)

     ### kubectl completion
     complete -o default -F __start_kubectl k
```
Damit braucht man nur noch einen Teil eines Kommandos einzutippen und kann den Rest mit der Tab-Taste vervollständigen.
## Lektion 2 Was ist Kubernetes und wofür braucht man das?

- Im Grunde ist Kubernetes eine Sammlung von VMs, die geordnet miteinander kommunizieren können, um die Arbeitslast aufzuteilen.

- Darüber gibt es eine Steuerungsschicht, und die VMs sind darunter Worker Nodes

- Als Admin kann man z.B. sagen "Ich möchte von Image XY 10 Replicas haben und starten". Das Image wird durch eine YAML-Datei beschrieben.

- Kubernetes kann dann berechnen, wieviele Nodes für die Anwendung benötigt werden, den Cluster skalieren und sie nach Bedarf erzeugen, um die Instanzen der Anwendung XY laufen zu lassen.

- Wenn dann z. B. ein Container crasht, kann Kubernetes automatisch einen neuen starten, um die vorgegebene Zahl der Replicas einzuhalten

- Man kann auch regel- oder zeitplangesteuert automatisch neue Nodes hinzufügen oder sie entfernen, je nach Last auf dem System

## Lektion 3 Erste Pods starten

- Ein Pod ist eine Sammlung bzw. Gruppierung von Containern und enthält Netzwerk- und Storage-Info, die sich die Container teilen.

- Es gibt:

  - "Single Container" - Am häufigsten, da Kubernetes keine Container direkt verwaltet

  - "Multiple Container" - Ein Pod mit mehreren Containern, die zusammen gehören

  - "Init-Container" - kann z. B. prüfen, ob bestimmte Voraussetzungen für einen Start gegeben sind. Z. B., ob eine DB erreichbar ist. Schlägt das fehl, wird der Pod nicht gestartet, weil sinnlos.

  - "Ephemeral Container" - "Vergängliche Container" können z. B. in einen laufenden Pod 'injiziert' werden zum Debugging

- Starten eines Pods auf der shell: `$> kubectl run <name> --image=<image>`

- hier ist der Name frei bestimmbar, das Image muss in der Docker-Registry auffindbar sein.

Beispiel: `kubectl run apache2 --image=httpd` startet einen Pod mit Apache2 (httpd) Webserver

Kubernetes sorgt dafür, dass das Ding läuft. Wenn ich den Pod im Rancher Desktop stoppe, wird der automatisch neu gestartet.

- Wenn ich den Pod nicht automatisch neu starten lassen will, dann muss ich die Option `--restart=Never` mitgeben.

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

Das Ganze wird dann umgeleitet in die Datei `nginx-from-yaml.yaml`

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

Um aus der YAML-Datei einen Pod zu erzeugen, gibt es zwei Möglichkeiten: create und apply

- `kubectl create --save-config -f nginx-from-yaml.yaml` (Legt den Pod neu an) oder

- `kubectl apply -f nginx-from-yaml.yaml`  (Wendet Änderungen an der Datei an, legt aber auch neue Pods an, wenn der Name noch nicht existiert)

- `kubectl describe pod nginx-from-yaml`  Zeigt dann die Infos über den laufenden Pod

## Lektion 5 Interaktionen mit einem Pod

Erweiterte Auflistung der aktuellen Pods in dem Namespace:

```console
Saschas-MacBook-Pro:homelab sascha$  k get pods -o wide
NAME              READY   STATUS    RESTARTS   AGE   IP           NODE                   NOMINATED NODE   READINESS GATES
apache            1/1     Running   0          23h   10.42.0.36   lima-rancher-desktop   <none>           <none>
nginx-from-docs   1/1     Running   0          11m   10.42.0.40   lima-rancher-desktop   <none>           <none>
nginx-from-yaml   1/1     Running   0          27m   10.42.0.38   lima-rancher-desktop   <none>           <none>
Saschas-MacBook-Pro:homelab sascha$ k delete pod nginx-from-yaml
pod "nginx-from-yaml" deleted from default namespace
```

Kommando IN EINEM Pod ausführen:

Die Option "`-it`" bedeutet quasi "interaktive Shell", dabei ist i=StdIn wird an Container geleitet, und t=StdIn ist ein TTY

```console
Saschas-MacBook-Pro:homelab sascha$ k exec -it nginx-from-docs -- /bin/bash
root@nginx-from-docs:/#
```

Jetzt ist man IM pod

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

Man sieht: Es ist hier ein voll funktionsfähiges Linux-Betriebssystem. In diesem Fall Debian

Verlassen des Pods mit Ctrl+D, dann ist man zurück auf der Shell des Hosts

Man kann auch von einem Pod aus einen anderen anfunken. Z. B. ein ping vom apache-Pod auf den nginx-Pod:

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

Das Image liegt auf GitHub und nicht im Docker-Hub. Hier geben wir jetzt mal absichtlich nicht die neueste Version von Mealie an, sondern eine ältere Version 3.30, um später ein Update testen zu können.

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

## Lektion 8 Networking
### Grundlegendes
Jeder Pod ist ja quasi eine kleine VM im Cluster. Per Default ist jeder Pod in einem Cluster auch aus anderen Namespaces erreichbar. Das ist sehr fein granular konfigurierbar, sodass man z. B. definieren kann, dass Pods nur andere Pods in demselben Namespace sehen können, oder sogar nur bestimmte Container über ihre jeweiligen Ports.

Innerhalb eines Pods sind die Container durch die Ports netzwerktechnisch voneinander getrennt. Kein Pod kann denselben Port haben wie ein anderer. Untereinander sind die Container über "localhost:<port>" innerhalb des Pods erreichbar.

Die technische Verwaltung der Netzwerkschicht übernimmt in Kubernetes das CNI (Container Networking Interface). Es stellt die Netzwerkverbindungen bereit, konfiguriert die virtuellen Netzwerkkarten in den Containern und weist die IP-Adressen in entsprechenden Routen zu (IPTables auf den Nodes).

Ein CNI wird umgesetzt durch ein Plugin. Davon gibt es am Markt verschiedene mit unterschiedlich großem Funktionsumfang:
- Cilium (läuft direkt im Linux Kernel, schnell, ideal für moderne Linux-Cluster)
- Calico (setzt auf IPTables, breite Kompatibilität, geeignet für heterogene Umgebungen (z.B. mit Windows))
- Flannel (minimalistisch, nur grundlegende Netzwerk-Konnektivität (bis L3))

Flannel ist eine einfache Basislösung für reine Pod-Konnektivität ohne Sicherheitsregeln, Calico der Allrounder mit Fokus auf BGP-Routing und umfangreiche Firewall-Policies, und Cilium die moderne High-Performance-Plattform, die tiefgehende Layer-7-Sicherheit mitbringt.

### Services
Ein Service stellt eine konsistente Adresse bereit, über die ein Pod erreichbar ist. 
#### Warum das ganze?
Pods haben keine lange Lebensdauer. Sie werden ständig skaliert/repliziert, gelöscht, aktualisiert, geändert, auf andere Nodes verschoben... 

Darum muss das System einen Überblick darüber behalten, unter welcher Adresse ein Pod tatsächlich erreichbar ist.

### Was ist ein Service?
Ein Service bildet nach außen als Endpoint den "Ansprechpartner" für die Instanzen der Pods. So leitet er beispielsweise den Netzwerkverkehr während eines Deployments, Updates oder Re-Scalings an die jeweils aktiven Pods, während die anderen Pods gerade nicht erreichbar sind. Ich muss mich also um diese Details nicht kümmern.

Es gibt verschiedene Arten von Services. 
- `ClusterIP` - Standard, erzeugt Cluster-weite IP-Adresse für den Service.
- `NodePort` - Exponiert einen Port auf jedem Node, auf dem der Service direkt über den Port auf der IP-Adresse des Nodes erreichbar ist.
- `LoadBalancer` - Für Cloud-Provider. Erzeugt einen Azure Load Balancer, um Traffic in den Cluster zu routen. Kann aber auch in k3s/Rancher Desktop verwendet werden.

### Service erstellen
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

### Service löschen
Ganz simpel mit `k delete svc <servicename>`. Also z. B.:
```console
Saschas-MacBook-Pro:utm-backup-manager sascha$ k delete svc my-app
service "my-app" deleted from default namespace
```

### NodePort-Service
Wenn man einen NodePort-Service verwendet, dann kann man mit der Portnummer die Pods direkt über die IP-Adresse des Nodes erreichen. Schauen wir uns das mal an:

```console
Saschas-MacBook-Pro:utm-backup-manager sascha$ k get nodes -o wide
NAME                   STATUS   ROLES           AGE   VERSION        INTERNAL-IP    EXTERNAL-IP    OS-IMAGE             KERNEL-VERSION           CONTAINER-RUNTIME
lima-rancher-desktop   Ready    control-plane   68d   v1.36.4+k3s1   192.168.5.15   192.168.64.6   Alpine Linux v3.24   6.18.60-0-virt (arm64)   docker://29.9.2
```
Der aktuelle Node "lima-rancher-desktop" hat nach außen die IP-Adresse 192.168.64.6. Wenn ich also zum Beispiel den Port 7070 in einem NodePort-Service verwenden würde, könnte ich direkt über 192.168.64.6:7070 auf meine Apache-Server zugreifen.

_Achtung:_ Da Kubernetes den ganzen Netzwerk-Traffic schon handhabt, muss/sollte man NodePorts in Produktivumgebungen nicht verwenden. In einem Homelab gern, aber ansonsten lieber vermeiden.

### LoadBalancer-Service
Im Beispiel "frontend" von oben sehen wir, dass dieser Service vom Typ "ClusterIP" keine EXTERNAL-IP hat. Ein LoadBalancer wäre von außen erreichbar und hat dann eine externe IP-Adresse.

Legt man einen LoadBalancer-Service an, so erzeugt der Cloud-Controller in Azure dafür einen Zugang über eine externe IP-Adresse. In Rancher Desktop geht das aber auch:
```bash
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

### Mealie-Anwendung von außen erreichbar machen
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

```bash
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

## Lektion 9 Ingresses
Ein Ingress ist ein "Eingang" in den Cluster. Er exponiert http(s)-Routen von außerhalb des Clusters an Services innerhalb des Clusters. Damit kann man qualifizierte Domainnamen auf eine IP-Adresse im Cluster mappen.

Das Thema ist sehr komplex und nicht Bestandteil des "Fundamentals"-Kurses. Nur so viel:
> Die wichtigste Funktion ist also, das **Routing von URLs** auf die Services/Pods.

Das Routing kann zudem je nach Pfad im URL auf verschiedene Services routen. Z. B. "k9s.fjordkommission.de/mealie" würde auf einen anderen Service zeigen als "k9s.fjordkommission.de/my-app".

Eine Ingress-Ressource wird beschrieben -wie alles- durch ein `.yaml`-File. Implementiert wird der Ingress durch einen Ingress-Controller. Davon gibt es ähnlich der CNI-Plugins verschiedene Varianten:
- NGINX
- Traefik
- Cilium
- Cloud: AGIC
  
Rancher Desktop kommt standardmäßig bereits mit "Traefik" vorkonfiguriert. Vorletzte Zeile:
```console
Saschas-MacBook-Pro:mealie sascha$ k get pods -A -o wide
NAMESPACE     NAME                                      READY   STATUS      RESTARTS        AGE   IP            NODE                   NOMINATED NODE   READINESS GATES
default       frontend-ff5bd4cc9-42t7c                  1/1     Running     0               22h   10.42.0.134   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-6gbxj                  1/1     Running     0               22h   10.42.0.135   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-bgswm                  1/1     Running     0               22h   10.42.0.133   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-gdxmd                  1/1     Running     0               22h   10.42.0.131   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-gmfzx                  1/1     Running     0               22h   10.42.0.130   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-hcrt6                  1/1     Running     0               22h   10.42.0.136   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-plh87                  1/1     Running     0               22h   10.42.0.137   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-sl9d6                  1/1     Running     0               22h   10.42.0.139   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-tfgbq                  1/1     Running     0               22h   10.42.0.132   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-vdwjp                  1/1     Running     0               22h   10.42.0.138   lima-rancher-desktop   <none>           <none>
kube-system   coredns-54996dc9b4-4rf9r                  1/1     Running     3 (2d23h ago)   68d   10.42.0.118   lima-rancher-desktop   <none>           <none>
kube-system   helm-install-traefik-crd-fm7tx            0/1     Completed   0               68d   <none>        lima-rancher-desktop   <none>           <none>
kube-system   helm-install-traefik-dfmch                0/1     Completed   2 (68d ago)     68d   <none>        lima-rancher-desktop   <none>           <none>
kube-system   local-path-provisioner-77b9867795-h7lhm   1/1     Running     3 (2d23h ago)   68d   10.42.0.116   lima-rancher-desktop   <none>           <none>
kube-system   metrics-server-6dc596dfb8-68drn           1/1     Running     3 (2d23h ago)   68d   10.42.0.117   lima-rancher-desktop   <none>           <none>
kube-system   svclb-frontend-2120211c-9v8ch             1/1     Running     0               21h   10.42.0.140   lima-rancher-desktop   <none>           <none>
kube-system   svclb-mealie-494dcdfd-shk97               1/1     Running     0               32m   10.42.0.150   lima-rancher-desktop   <none>           <none>
kube-system   svclb-traefik-1a9e7a4b-fbgmm              2/2     Running     6 (2d23h ago)   68d   10.42.0.114   lima-rancher-desktop   <none>           <none>
kube-system   traefik-59b7647586-56gxw                  1/1     Running     3 (2d23h ago)   68d   10.42.0.115   lima-rancher-desktop   <none>           <none>
mealie        mealie-bcfd4df44-gpkss                    1/1     Running     0               29m   10.42.0.151   lima-rancher-desktop   <none>           <none>
```
Traefik erzeugt selbst einen LoadBalancer-Service (das ist quasi der arbeitende Ingress-Controller), der die Routings handhabt. Vorletzte Zeile:
```console
Saschas-MacBook-Pro:mealie sascha$ k get svc -A -o wide
NAMESPACE     NAME             TYPE           CLUSTER-IP      EXTERNAL-IP    PORT(S)                      AGE   SELECTOR
default       frontend         LoadBalancer   10.43.166.194   192.168.64.6   8081:30331/TCP               22h   app=frontend
default       kubernetes       ClusterIP      10.43.0.1       <none>         443/TCP                      68d   <none>
kube-system   kube-dns         ClusterIP      10.43.0.10      <none>         53/UDP,53/TCP,9153/TCP       68d   k8s-app=kube-dns
kube-system   metrics-server   ClusterIP      10.43.207.129   <none>         443/TCP                      68d   k8s-app=metrics-server
kube-system   traefik          LoadBalancer   10.43.93.235    192.168.64.6   80:30703/TCP,443:31449/TCP   68d   app.kubernetes.io/instance=traefik-kube-system,app.kubernetes.io/name=traefik
mealie        mealie           LoadBalancer   10.43.210.38    192.168.64.6   9000:30971/TCP               37m   app=mealie
```

## Lektion 10 Storage
### 10.1 Epheremal Storage
Was in einem Pod von einem Container im Dateisystem gespeichert wird, ist nur solange vorhanden, wie der Pod lebt. Wird er gestoppt oder gelöscht, sind die Daten verloren.

Gespeichert werden Dateien in Volumes, die **für einen Pod** gemountet werden. Beispiel `nginx-storage.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
  name: nginx-storage
spec:
  containers:
    - image: nginx
      name: nginx
      volumeMounts:
        - mountPath: /scratch
          name: scratch-volume
  volumes:
    - name: scratch-volume
      emptyDir:
        sizeLimit: 500Mi
```
In diesem Beispiel haben wir das Volume namens "scratch-volume", welches im Container "nginx" unter dem Pfad `/scratch` eingehängt ist. Beachte: Die Volumes werden auf Pod-Level, parallel zu den Containern, deklariert.

Kubernetes erzeugt beim Start des Pods ein `emptyDir`-Volume, wenn der Pod einem Node zugeordnet wird. Alle Container in dem Pod können dort dieselben Dateien lesen und schreiben. Der Mount-Pfad kann sich allerdings je Container unterscheiden. Ein Anwendungsfall dafür wäre, dass die Container über dieses Volume Dateien austauschen/teilen können.

Wird der Pod vom Knoten entfernt, werden auch die Daten in dem Volumen permanent gelöscht.

> Wenn ein Container crasht, entfernt das nicht den Pod von dem Node. Die Daten sind in dem Volume sicher, solange der Pod läuft.

Starten wir nun den Pod aus dem obigen Beispiel, können wir darin in der Shell dann das Verzeichnis `/scratch` sehen:

```bash
Saschas-MacBook-Pro:deployments sascha$ k exec -it nginx-storage -- bash
root@nginx-storage:/# ls -lh
total 68K
lrwxrwxrwx   1 root root    7 Nov  8 20:20 bin -> usr/bin
drwxr-xr-x   2 root root 4.0K Nov  8 20:20 boot
drwxr-xr-x   5 root root  340 Dec 10 14:23 dev
drwxr-xr-x   1 root root 4.0K Dec  9 21:23 docker-entrypoint.d
-rwxr-xr-x   1 root root 1.6K Dec  9 21:22 docker-entrypoint.sh
drwxr-xr-x   1 root root 4.0K Dec 10 14:23 etc
drwxr-xr-x   2 root root 4.0K Nov  8 20:20 home
lrwxrwxrwx   1 root root    7 Nov  8 20:20 lib -> usr/lib
drwxr-xr-x   2 root root 4.0K Nov 23 00:00 media
drwxr-xr-x   2 root root 4.0K Nov 23 00:00 mnt
drwxr-xr-x   2 root root 4.0K Nov 23 00:00 opt
dr-xr-xr-x 211 root root    0 Dec 10 14:23 proc
drwx------   2 root root 4.0K Nov 23 00:00 root
drwxr-xr-x   1 root root 4.0K Dec 10 14:23 run
lrwxrwxrwx   1 root root    8 Nov  8 20:20 sbin -> usr/sbin
drwxrwxrwx   2 root root 4.0K Dec 10 14:23 scratch
drwxr-xr-x   2 root root 4.0K Nov 23 00:00 srv
dr-xr-xr-x  12 root root    0 Dec 10 14:23 sys
drwxrwxrwt   2 root root 4.0K Nov 23 00:00 tmp
drwxr-xr-x   1 root root 4.0K Nov 23 00:00 usr
drwxr-xr-x   1 root root 4.0K Nov 23 00:00 var
root@nginx-storage:/#
```
Das ist jetzt erst mal ein wenig nutzlos, wenn wir nur einen Container haben. Fügen wir also noch einen zweiten Container "busybox" hinzu:
```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
  name: nginx-storage
spec:
  containers:
    - image: nginx
      name: nginx
      volumeMounts:
        - mountPath: /scratch
          name: scratch-volume
    - image: busybox
      name: busybox
      command: ["/bin/sh", "-c"]
      args: ["sleep 1000"]
      volumeMounts:
        - mountPath: /scratch
          name: scratch-volume
  volumes:
    - name: scratch-volume
      emptyDir:
        sizeLimit: 500Mi
```
Der Container "busybox" schläft nur für 1000 Sekunden, damit Kubernetes ihn mangels Prozess nicht automatisch wieder beendet.

Wenn wir den Pod jetzt starten, können wir uns in die beiden Container einloggen.

```bash
Saschas-MacBook-Pro:deployments sascha$ k exec -it nginx-storage --container nginx -- bash
root@nginx-storage:/# cd scratch/
root@nginx-storage:/scratch# echo 'hello from nginx' > hello.txt
```
In einem zweiten Fenster öffnen wir eine Shell in den busybox-Container:
```bash
Saschas-MacBook-Pro:mealie sascha$ k exec -it nginx-storage -c busybox -- sh
/ # cd scratch/
/scratch # ls -l
total 4
-rw-rw-rw-    1 root     root            17 Dec 10 14:53 hello.txt
/scratch # echo 'hello from busybox' >> hello.txt 
/scratch # 
```
Wir können hier nicht nur die zuvor angelegte Datei sehen, sondern auch in diese schreiben.

Zurück in der anderen Sesssion:
```bash
root@nginx-storage:/scratch# cat hello.txt 
hello from nginx
hello from busybox
root@nginx-storage:/scratch# 
```
Die beiden Container haben also Lese-/Schreibzugriff auf dasselbe Volume und dieselben Dateien.

Wenn wir den Pod mit `kubectl delete pod nginx-storage` löschen, ist auch der Inhalt von `/scratch` weg.

Wenn wir dauerhaft Daten speichern wollen, brauchen wir -> Persistent Storage.

### 10.2 Persistent Storage
Persistente Volumes werden im Cluster vorgehalten. Sie sind genauso Ressourcen wie Nodes und werden ebenso durch YAML 
beschrieben.

Ein Volume kann entweder vorab wie eine _Festplatte für alle Nodes_ im Cluster definiert werden, oder _on the fly_ bei
Bedarf.

Wenn ein Pod persistenten Speicher braucht, dann gibt er einen "Persistent Storage Claim" aus, um ein Stück von einem 
Volume zu beanspruchen. Handelt es sich um ein existierendes Volume, bekommt der Pod die geforderte Größe davon ab. 
Existiert das Volume noch nicht, legt Kubernetes dies für den Pod an.

Ein fixes Volume würde man in einer Minimalkonfiguration laut Doku so anlegen:
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mealie-pv
spec:
  storageClassName: ""
  claimRef:
    name: mealie-pvc
    namespace: mealie
```
Für unseren Mealie-Pod machen wir das aber etwas anders, denn es ist eher gängige Praxis, die Volumes je Deployment/Pod 
dynamisch zu erzeugen. Darum erzeugen wir einen PersistentVolume**Claim**:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mealie-data
  namespace: mealie
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```
Hier fällt auf, dass wir keinen `storageClassName` angeben, Kubernetes nimmt dann den Default "local-path". 
Stattdessen haben wir [accessModes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) und 
`resources`. Darin geben wir an, dass wir 500MiB an "Plattenplatz" beanspruchen wollen.

```bash
Saschas-MacBook-Pro:mealie sascha$ k apply -f storage.yaml 
persistentvolumeclaim/mealie-data created
Saschas-MacBook-Pro:mealie sascha$ k get persistentvolumeclaims 
NAME          STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
mealie-data   Pending                                      local-path     <unset>                 36s
Saschas-MacBook-Pro:mealie sascha$ k get persistentvolume
No resources found
```
Es gibt also bis jetzt nur einen Pending Claim und noch kein wirkliches Volume. Also müssen wir den Claim noch im Pod 
verdrahten.

Dafür erweitern wir die `deployment.yaml` um die Angaben für den Claim und mounten das Volume in den Container (vgl. [offizielle Doku](https://kubernetes.io/docs/tutorials/configuration/configure-persistent-volume-storage/#create-a-pod)):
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
        volumeMounts:
          - mountPath: /app/data
            name: mealie-storage
      volumes:
        - name: mealie-storage
          persistentVolumeClaim:
            claimName: mealie-data
```
Neu ist jetzt unterhalb von `spec` der Zweig `volumes`, in dem der oben generierte _PersistentVolumeClaim_ referenziert 
ist. Der Name, den wir dem Volume hier geben, muss dann im Container im Zweig `volumeMounts` wieder angegeben werden. 
Der Mount Point ist `/app/data`, sodass alles, was **darin** liegt, in dem Persistent Storage erhalten bleibt. Dieser Ordner
ist der Ort, in dem Mealie seine Logs, Datenbanken, User und alles andere ablegt. 

Das Ganze wenden wir dann an:
```bash
Saschas-MacBook-Pro:mealie sascha$ k apply -f deployment.yaml 
deployment.apps/mealie configured

Saschas-MacBook-Pro:mealie sascha$ k get persistentvolumeclaims 
NAME          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
mealie-data   Bound    pvc-2d8fe208-2486-45a3-9f55-5ff4acaf66f4   500Mi      RWO            local-path     <unset>                 11m

Saschas-MacBook-Pro:mealie sascha$ k get persistentvolumes
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
pvc-2d8fe208-2486-45a3-9f55-5ff4acaf66f4   500Mi      RWO            Delete           Bound    mealie/mealie-data   local-path     <unset>                          3m27s
```
Und siehe da: Jetzt ist nicht nur der Claim gebunden, sondern auch das Volume selbst angelegt! Der Name mit der UUID drin
ist übrigens ein guter Hinweis darauf, dass das ein dynamisch erzeugtes Volume ist und keines, das manuell angelegt wurde.

Das Persistent Volume übersteht dann auch ein `kubectl delete deployment.apps mealie` und ein `kubectl apply -f deployment.yaml`.
Nach so einem Neustart sind dann die Dateien immer noch da.

#### Und wo liegt der Storage jetzt?
Das hängt davon ab, ob der Cluster in der Cloud oder _on-premise_ läuft. In Rancher Desktop können wir uns das z. B. so 
anschauen:
```bash
Saschas-MacBook-Pro:mealie sascha$ k get storageclasses.storage.k8s.io 
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  69d

Saschas-MacBook-Pro:mealie sascha$ k describe storageclasses.storage.k8s.io local-path 
Name:                  local-path
IsDefaultClass:        Yes
Annotations:           defaultVolumeType=local,objectset.rio.cattle.io/applied=H4sIAAAAAAAA/4yRz47UMAyHXwX53JYpnamqSBxg0V4QEhJoObuJOzVN4ypxi0areXeUMqDhwJ9j8ov9xZ+fARd+ophYAhhIKhHPVE1dqlhebjUUMHFwYODTj+jBY0pQwEyKDhXBPAOGIIrKElI+Ohpw9fokfp3p82UhMODFoocCpP9KVhNpFVkqi6qeMokz4i+5fAsUy/M2gYGpSXfJVhcv3nNwr984J+GfLQLOv/5T3sb9r6K0oM2V09pTmS5JaYbipzCbrVQ5ioGUdnmcypuJco/BgMaV4FqAx5787upP3BHTCAbqrhmak21Pw9Db5tAe20MzHJuhPnUH19m2w1cOe3fMTX+bbEEd8+USZeO8XIpgIGKwI8UMuHtWQMwD8PxRPNsLGHhHnjRr2fYdvuXgOJw/iMuAL8j6KPGRY9IHCWmdKcL1ewAAAP//KQ1Ko0kCAAA,objectset.rio.cattle.io/id=,objectset.rio.cattle.io/owner-gvk=k3s.cattle.io/v1, Kind=Addon,objectset.rio.cattle.io/owner-name=local-storage,objectset.rio.cattle.io/owner-namespace=kube-system,storageclass.kubernetes.io/is-default-class=true
Provisioner:           rancher.io/local-path
Parameters:            <none>
AllowVolumeExpansion:  <unset>
MountOptions:          <none>
ReclaimPolicy:         Delete
VolumeBindingMode:     WaitForFirstConsumer
Events:                <none>
```

Unterschieden werden die tatsächlichen Speicherorte mit den sogenannten [StorageClasses](https://kubernetes.io/docs/concepts/storage/storage-classes/), 
die definieren, welcher Dienst (Hypervisor, Azure, etc.) für die Datenhaltung verwendet wird.
