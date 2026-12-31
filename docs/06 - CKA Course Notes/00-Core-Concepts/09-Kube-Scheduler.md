# Kube Scheduler
Der Scheduler ist verantwortlich zu entscheiden, welcher Pod auf welchen Node gehört. Er übernimmt aber NICHT das tatsächliche Deployment, das macht das kubelet auf dem jeweiligen Node.

## Warum überhaupt einen Scheduler?
Wenn man viele Nodes (Schiffe) und viele Container hat, muss man sicher sein, dass jederzeit die richtigen Container auf den richtigen Nodes landen. Zum Beispiel wegen unterschiedlicher Größen von Containern und Nodes. Der Container muss auch auf das Schiff passen.

## Wie arbeitet der Scheduler?
Der Scheduler entscheidet anhand der Resource-Requirements der Pods, welches der beste/richtige Node dafür ist. Beispiel: Der Pod verlangt 10 CPU-Kerne.

In einer ersten Phase "**Filter Nodes**" filtert der Scheduler die Nodes heraus, die nicht zu der Anforderung passen (z. B. jene mit nur 4 oder 6 CPU-Kernen).

Danach ordnet der Scheduler in der Phase "**Rank Nodes**" die in Frage kommenden Nodes nach einem Score von 0 bis 10, z.B. anhand der Berechnung, wie viele Ressourcen auf dem Node noch frei wären, nachdem er den Pod dort hin platziert hat. Wenn nach der ersten Phase oben z. B. noch zwei Nodes mit 12 und 16 CPU-Kernen zur Auswahl stehen, gewinnt der mit 16, weil nach Platzierung des Pods noch 6 frei wären, statt nur 2 wie auf dem anderen Node.

Es gibt noch eine ganze Reihe weiterer Kriterien für die Entscheidung, wohin ein Pod geschickt wird, weshalb es dafür [im nächsten Kapitel](../01-Scheduling/00-Index.md) einen ganzen Abschnitt gibt.

## Installation
Herunterladen und extrahieren
```bash
$ wget https://storage.googleapis.com/kubernetes-release/v1.xx.0/bin/linux/amd64/kube-scheduler
ExecStart=/usr/local/bin/kube-scheduler \\
--config=/etc/kubernetes/config/kube-scheduler.yaml \\
--v=2
```
und als Service starten.

Wenn der Scheduler mit `kubeadm` eingerichtet wurde, dann ist er als Pod im Namespace `kube-system` auf dem Master Node deployt. Die Optionen sieht man in
```bash
$ cat /etc/kubernetes/manifests/kube-scheduler.yaml

spec:
	container:
	- command:
	  - kube-scheduler:
	  - --address=127.0.0.1
	  - --kubeconfig=/etc/kubernetes/scheduler.conf
	  - --leader-elect=true

```

Den laufenden Prozess sieht man auf dem Master Node:
```bash
$ ps -aux | grep kube-scheduler
root 2477  0.8  1.6   48524  34044  ?          Ssl 17:31    0:08 kube-scheduler --address=127.0.0.1 --
kubeconfig=/etc/kubernetes/scheduler.conf --leader-elect=true
```
