# Customizing einer Helm-Installation
Den tatsächlichen Helm Chart dieser Anwendung finden wir in GitHub auf:
https://github.com/oben01/charts/tree/main/charts/homarr

Dort können wir uns die `Chart.yaml` ansehen. Die ist relativ übersichtlich:
```yaml
apiVersion: v2
name: homarr
description: A Helm chart to deploy homarr for Kubernetes
home: https://oben01.github.io/charts/charts/homarr/
type: application
version: 1.4.0
# renovate datasource=docker depName=ghcr.io/ajnart/homarr
appVersion: "0.16.0"
icon: https://raw.githubusercontent.com/oben01/charts/main/charts/homarr/icon.svg
kubeVersion: ">=1.22.0-0"
keywords:
  - homarr
  - dashboard
sources:
  - https://github.com/ajnart/homarr
annotations:
  artifacthub.io/signKey: |
    fingerprint: FA3F63F603B62356663A88F073AE49623786E060
    url: https://oben01.github.io/charts/pgp_keys.asc
  artifacthub.io/changes: |-
    - kind: changed
      description: Update ghcr.io/ajnart/homarr docker tag to v0.16.0
  artifacthub.io/links: |-
    - name: App Source
      url: https://github.com/ajnart/homarr
    - name: Chart Source
      url: https://github.com/oben01/charts/tree/main/charts/homarr
```
Wichtiger sind aber `values.yaml` und der Ordner `templates`.

Die Values haben wir oben schon gesehen, als wir unser Problem mit dem Persistent Storage hatten.

Wenn man bei einer "Custom Installation" bestimmte Werte aus der `values.yaml` ändern möchte, kann man diese in
einer eigenen Datei überschreiben und im Aufruf der Installation mitgeben. 

Beispiel:
```console
Saschas-MacBook-Pro:homelab sascha$ mkdir helm
Saschas-MacBook-Pro:homelab sascha$ cd helm && vi values.yaml
Saschas-MacBook-Pro:helm sascha$ cat values.yaml 
replicaCount: 2
```
Unsere eigene `values.yaml` setzt allein die Anzahl der Replicas auf 2 (statt 1 wie im Original).

Gucken wir zuerst noch einmal, was es schon alles gibt:
```console
Saschas-MacBook-Pro:helm sascha$ helm ls -A
NAME       	NAMESPACE  	REVISION	UPDATED                                	STATUS  	CHART                      	APP VERSION
homarr     	homarr     	2       	2026-12-11 13:57:27.523155 +0100 CET   	deployed	homarr-1.4.0               	0.16.0     
homarr     	mealie     	1       	2026-12-11 13:23:31.245164 +0100 CET   	deployed	homarr-1.4.0               	0.16.0     
traefik    	kube-system	1       	2026-10-02 13:37:16.911635438 +0000 UTC	deployed	traefik-40.1.4+up40.1.0    	v3.7.1     
traefik-crd	kube-system	1       	2026-10-02 13:36:59.435623222 +0000 UTC	deployed	traefik-crd-40.1.4+up40.1.0	v3.7.1
```
Das sind die installierten Helm Charts.

Den in dem Namespace "homarr" wollen wir nicht kaputtmachen, da das Dashboard schon konfiguriert wurde. Darum üben wir an 
dem im "mealie"-Namespace. Löschen wir den zuerst mal mit:
```console
Saschas-MacBook-Pro:helm sascha$ helm uninstall -n mealie homarr 
release "homarr" uninstalled

Saschas-MacBook-Pro:helm sascha$ k get all -n mealie 
NAME                          READY   STATUS    RESTARTS   AGE
pod/mealie-767874775d-r4b8p   1/1     Running   0          21h
NAME             TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)          AGE
service/mealie   LoadBalancer   10.43.210.38   192.168.64.6   9000:30971/TCP   24h
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/mealie   1/1     1            1           21h
NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/mealie-767874775d   1         1         1       21h
```
Sehr gut. Alles weg, außer Mealie. Jetzt können wir den Helm Chart mit unserer eigenen `values.yaml` installieren.

Dazu fügen wir am Ende `--values=values.yaml` hinzu, wobei die Datei natürlich im aktuellen Verzeichnis liegen muss, 
ansonsten muss man den gesamten Pfad dafür angeben.
```console
Saschas-MacBook-Pro:helm sascha$ helm install homarr oben01/homarr --namespace mealie --values=values.yaml 
NAME: homarr
LAST DEPLOYED: Fri Dec 11 14:46:49 2026
NAMESPACE: mealie
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
NOTES:
1. Get the application URL by running these commands:
  http://chart-example.local/
Saschas-MacBook-Pro:helm sascha$ k get all -n mealie 
NAME                          READY   STATUS    RESTARTS   AGE
pod/homarr-59b54cc5d9-n2rm4   0/1     Running   0          12s
pod/homarr-59b54cc5d9-twqnp   0/1     Running   0          12s
pod/mealie-767874775d-r4b8p   1/1     Running   0          22h

NAME             TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)          AGE
service/homarr   ClusterIP      10.43.247.55   <none>         7575/TCP         13s
service/mealie   LoadBalancer   10.43.210.38   192.168.64.6   9000:30971/TCP   24h

NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/homarr   0/2     2            0           14s
deployment.apps/mealie   1/1     1            1           22h

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/homarr-59b54cc5d9   2         2         0       14s
replicaset.apps/mealie-767874775d   1         1         1       22h
Saschas-MacBook-Pro:helm sascha$ 
```
Wir sehen: Helm hat unseren eigenen Wert für ReplicaCount übernommen, und es gibt jetzt ZWEI homarr-Pods in unserem 
Cluster im mealie-Namespace. Yay! 

Aber: Bei dieser Neuinstallation fehlen wieder wie oben die "enabled"-Werte für `persistence`. Darum laufen die 
Pods wieder nicht.

![Zwei homarr Pods im Error State](../images/k9s-Helm-error-test.png "Zwei homarr Pods im Error State")

OK, dann spielen wir noch ein bisschen weiter damit. Die fehlenden true-Flags bauen wir mit ein und fügen zum Spaß noch ein
Label für die Pods hinzu.
> Anmerkung: Bei einem Array aus Objekten wie "persistence" muss man ALLE Felder mit angeben, nicht nur die, die man 
> ändern möchte. Also reicht es nicht, hier nur das Flag "enabled: true" einzufügen, sonst stimmt die Liste nicht mehr.
```console
Saschas-MacBook-Pro:helm sascha$ vi values.yaml 
Saschas-MacBook-Pro:helm sascha$ cat values.yaml 
``` 
```yaml
replicaCount: 2
podLabels:
  fjord: kommission
persistence:
  - name: homarr-config
    enabled: true
    storageClassName: "local-path"
    accessMode: "ReadWriteOnce"
    size: "50Mi"
    mountPath: "/app/data/configs"
  - name: homarr-database
    enabled: true
    storageClassName: "local-path"
    accessMode: "ReadWriteOnce"
    size: "50Mi"
    mountPath: "/app/database"
  - name: homarr-icons
    enabled: true
    storageClassName: "local-path"
    accessMode: "ReadWriteOnce"
    size: "50Mi"
    mountPath: "/app/public/icons"
```
Diese geänderte Konfiguration kann man nun mit `helm upgrade` anwenden:

```console
Saschas-MacBook-Pro:helm sascha$ helm upgrade -n mealie homarr oben01/homarr --values=values.yaml 
Release "homarr" has been upgraded. Happy Helming!
NAME: homarr
LAST DEPLOYED: Fri Dec 11 15:10:30 2026
NAMESPACE: mealie
STATUS: deployed
REVISION: 4
DESCRIPTION: Upgrade complete
TEST SUITE: None
NOTES:
1. Get the application URL by running these commands:
  http://chart-example.local/
Saschas-MacBook-Pro:helm sascha$
```
Während das Upgrade läuft, beobachten wir das parallel dazu in k9s.

Der erste Pod läuft schon, der zweite ist noch nicht da. Während der aktualisiert und gestartet wird, gibt es 
eine Instanz im Status "CrashLoopBackOff" und eine in "ContainerCreating". Die Instanz im Status "Terminating" 
ist die "kaputte", die durch den neuen Pod ersetzt wurde und noch dabei ist zu stoppen.

![Neustart nach Upgrade](../images/k9s-Helm-restart-1.png "Neustart nach Upgrade")

Jetzt laufen beide. Hurra!
![Jetzt laufen beide Pods korrekt](../images/k9s-Helm-restart-2.png "Die Pods laufen jetzt korrekt")

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](03%20-%20Helm-Ressourcen.md) · [Nächste Lektion →](../04%20-%20Monitoring/01%20-%20Installation%20von%20Kube%20Prometheus.md)

## Verwandte Notizen

- [02 - Repositories und Packages](02%20-%20Repositories%20und%20Packages.md)
- [01 - Installation von Kube Prometheus](../04%20-%20Monitoring/01%20-%20Installation%20von%20Kube%20Prometheus.md)
- [05 - Persistent Storage für Monitoring](../04%20-%20Monitoring/05%20-%20Persistent%20Storage%20f%C3%BCr%20Monitoring.md)
