# Kubelet
Das kubelet ist praktisch der Captain an Bord eines Nodes.

Es ist der einzige Ansprechpartner für den Master Node und managt alle Kommunikation und Aktionen auf dem Worker Node. Es sendet außerdem regelmäßig Reports über den Status des Nodes und den Pods darauf.

Das kubelet registriert den Node im Cluster.

Wenn es eine Anweisung erhält, einen Container oder einen Pod zu laden, weist es die zugrundeliegende Container Runtime (meist Docker, vgl. [02-Docker-vs-ContainerD](02-Docker-vs-ContainerD.md)) an, das Image zu holen und den Container zu starten.

Danach überwacht es den Status des Pods (und des Nodes) und sendet die Reports an den Kube API-Server.

## Installation

Bei Verwendung des kubeadm-Tools, wird das kubelet **NICHT** automatisch deployt. Das ist ein Unterschied

Auf jedem Worker Node muss das kubelet darum manuell heruntergeladen, ausgepackt und als Service gestartet werden.

```bash
$ wget https://storage.googleapis.com/kubernetes-relase/release/v1.13.0/bin/linux/amd64/kubelet
ExecStart=/usr/local/bin/kubelet \\
	--config=/var/lib/kubelet/kubelet-config.yaml \\
	--container-runtime=remote \\
	--container-runtime-endpoint=unix:///var/run/containerd/containerd.sock \\
	--image-pull-progress-deadline=2m \\
	--kubeconfig=/var/lib/kubelet/kubeconfig \\
	--network-plugin=cni \\
	--register-node=true \\
	--v=2
```

Den laufenden Prozess sieht man auf dem Worker Node:
```bash
$ ps -aux | grep kubelet
root 2095  1.8  2.3   960676  98788  ?         Ssl 02:45    0:36 /usr/bin/kubelet --bootstrap-
kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf --
config=/var/lib/kubelet/config.yaml --cgroup-driver=cgroupfs --cni-bin-dir=/opt/cni/bin --cni-conf
-dir=/etc/cni/net.d --network-plugin=cni
```

