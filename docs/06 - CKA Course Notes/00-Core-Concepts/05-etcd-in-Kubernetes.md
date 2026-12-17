# etcd in Kubernetes
Der etcd Data Store dient in Kubernetes dazu, alle Informationen über die Ressourcen im Cluster zu speichern:
- Nodes
- Pods
- Konfigurationen
- Passwörter
- Konten
- Rollen
- Bindings
- u.a.

Jede Antwort auf ein `kubectl get ...`-Kommando kommt aus diesem Data Store, und jede Änderung die ich am Cluster mache, wird dort auch wieder gespeichert.

 Es gibt zwei verschiedene Wege, den Data Store mit Kubernetes zu deployen:
 - "from scratch" als komplette Neuinstallation
 - Mit "kubeadm"

Später in diesem Kurs wird eine etcd-Datenbank "from scratch" aufgesetzt.

