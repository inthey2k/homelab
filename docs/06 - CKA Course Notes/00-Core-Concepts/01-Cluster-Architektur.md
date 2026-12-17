# Cluster-Architektur

## Analogie: Schiffe
Zum leichteren Verständnis des Konzepts von Kubernetes nutzt man gern die Analogie mit Schiffen, da diese sehr schön die gesamte Idee widerspiegeln.

Zweck von Kubernetes ist es, Anwendungen in Form von Containern zu hosten, und zwar auf eine automatisierte Weise, die es ermöglicht, so schnell und so viele Anwendungen wie möglich zu verwalten und die Kommunikation zwischen den Komponenten zu ermöglichen.

Es gibt zwei Arten von Schiffen: Frachter und Kontrollschiffe

### Worker Nodes 
Diese "Schiffe" hosten die Container. Das sind die Frachter.
### Master Node
Irgendwer muss die Container auf die richtigen Schiffe laden und einen Überblick haben, was wo liegt. Das sind die Kontrollschiffe, der **Master Node**. 
### etcd Cluster
Das Gedächtnis über die Container, welcher wo liegt, wann er dort hin verladen wurde, wem er gehört, etc. ist der **etcd Cluster**; eine Datenbank, die diese Information als Key/Value-Paare speichert.
### kube Scheduler
Kräne verladen die Container auf die Schiffe. Sie wissen, 
- welche Container sie verladen dürfen, 
- auf welches Schiff sie gehören, 
- wieviele Container bereits auf dem Schiff stehen 
- welche Kapazität es hat, 
- wohin das Schiff fährt, 
- welche Art von Containern das Schiff aufnehmen darf. 
Basierend auf den Resource-Requirements eines Containers "verlädt" ihn der **Scheduler** auf den richtigen Node.
###  Controller Manager
In diesem "Büro" laufen die Fäden zusammen. Es verwaltet die Planung, wann wo welcher Container sein soll.
Das Operations-Team ist verantwortlich für das Schiff-Handling, Verkehrskontrolle, etc. 
Das Cargo-Team stellt sicher, dass neue Container beschafft werden, wenn sie beschädigt oder zerstört sind.
Das Servicebüro kümmert sich um IT und Kommunikation zwischen den Schiffen. 
#### Node Controller
Ist verantwortlich für die Verfügbarkeit von Nodes im Cluster.
#### Replication Controller
Er stellt sicher, dass immer die richtige Anzahl von Containern zur richtigen Zeit läuft.

## kube-apiserver
Über den API-Server können die oben genannten Komponenten miteinander reden. Er ist im Cluster verantwortlich für die Orchestrierung aller Vorgänge und Transaktionen zwischen Nodes. 
Außerdem können externe User über die API verschiedene Management-Funktionen im Cluster aufrufen.

## Container Runtime Engine
Container sind überall! Anwendungen sind Container, und sogar sämtliche Komponenten, die zur Verwaltung im Master Node laufen, können ebenfalls durch Container dargestellt werden. DNS-Services, Netzwerk-Services etc... alle können Container sein. Deshalb braucht es als Unterbau eine **Container Runtime Engine**. Am populärsten ist natürlich Docker. Kubernetes unterstützt aber auch andere, wie z. B. "containerd" order "rkt" (Rocket).

## kubelet
Kubelets sind Agents, die auf den Schiffen (**Worker Nodes**) als Captain fungieren. Sie lauschen auf Instruktionen des API-Servers. Der API-Server fragt regelmäßig Statusreports ab.

## kube-proxy
Damit Container über verschiedene Nodes hinweg miteinander reden können, stellt der kube-proxy-Service sicher, dass auf jedem **Worker Node** die entsprechenden Regeln umgesetzt sind, damit die Kommunikation zu anderen Nodes möglich ist.

# Zusammenfassung
Die Übersichtsgrafik zeigt noch mal die oben erwähnten Komponenten an ihrer jeweiligen Stelle im Cluster
<img src="../../images/06%20-%20CKA%20Course%20Notes/00-Core-Concepts/01-Cluster-Architektur/file-20261217101650658.png" style="width:66vw;">