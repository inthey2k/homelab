# Kube Proxy

In einem Cluster kann grundsätzlich JEDER Pod JEDEN anderen Pod erreichen. Das wird durch eine Pod-Netzwerklösung im Cluster erreicht.

Ein Pod-Netzwerk ist ein internes Netzwerk für die Pods.

Z. B. eine Web-Applikation auf einem Pod A kann einen Datenbank-Server auf einem Pod B erreichen. Da nicht sichergestellt ist, dass Pod B immer dieselbe IP-Adresse hat, muss ein Service erstellt werden, der die Datenbank dem Cluster gegenüber zur Verfügung stellt. Die Datenbank kann dann über den im Service konfigurierten Namen "db" erreicht werden, ohne die IP-Adresse zu kennen.

## Service
Ein Service ist keine reale Komponente im Cluster wie ein Pod oder ein Container. Er hat keine Schnittstellen und keine aktiven Prozesse. Er lebt nur im Kubernetes-Speicher.  

Wie ist also ein Service über den gesamten Cluster erreichbar?

An dieser Stelle kommt der Proxy ins Spiel.

## Kube Proxy läuft als Prozess einem Node 
Der kube-proxy ist ein Prozess auf jedem Node im Cluster. Sein Job ist nach neuen Services zu suchen und bei Fund einen Satz Regeln anzulegen, um den Netzverkehr an den richtigen Pod im Node zu routen.

Das geht z. B. über IPTable-Regeln.

![](../../images/06%20-%20CKA%20Course%20Notes/00-Core-Concepts/11-Kube-Proxy/kube-proxy-overview.jpeg)

## Installation

Bei Verwendung des kubeadm-Tools, wird der Proxy automatisch als Pod auf dem Node deployt. 

Ansonsten wie immer: manuell herunterladen, auspacken und als Service starten.

```bash
$ wget https://storage.googleapis.com/kubernetes-relase/release/v1.xx.0/bin/linux/amd64/kube-prox
ExecStart=/usr/local/bin/kube-proxy \\
	--config=/var/lib/kube-proxy/kube-proxy-config.yaml 
	Restart=on-failure
	RestartSec=5
```

Den laufenden Prozess sieht man als Pod auf dem Worker Node:

```bash
$ kubectl get pods -n kube-system
NAME                                       READY   STATUS      RESTARTS     AGE
coredns-b665f9f77-pxmp5                    1/1     Running     1 (9h ago)   28h
helm-install-gateway-api-crd-j6mjx         1/1     Running     0            0s
helm-install-traefik-c7g6v                 0/1     Completed   0            28h
helm-install-traefik-crd-kpv9r             0/1     Completed   0            28h
local-path-provisioner-56c6584955-7d28n    1/1     Running     1 (9h ago)   28h
metrics-server-7ff696777f-4s2rf            1/1     Running     1 (9h ago)   28h
svclb-traefik-1a9e7a4b-2dwg7               2/2     Running     2 (9h ago)   28h
traefik-587fc9b5d6-n4qlq                   1/1     Running     1 (9h ago)   28h
kube-proxy-lzt6f                           1/1     Running     0            28h
kube-proxy-zm5qd                           1/1     Running     0            28h
```

Tatsächlich ist der Proxy als "Daemon Set" installiert, sodass sichergestellt ist, dass ein einzelner Pod auf jedem Node im Cluster deployt wird.
```bash
$ kubectl get daemonset -n kube-system
NAME                                 DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR                         AGE
kube-proxy                           2         2         2       2            2           beta.kubernetes.io/arch=amd64         13d

```

