# Grundlegendes
Jeder Pod ist ja quasi eine kleine VM im Cluster. Per Default ist jeder Pod in einem Cluster auch aus anderen Namespaces erreichbar. Das ist sehr fein granular konfigurierbar, sodass man z. B. definieren kann, dass Pods nur andere Pods in demselben Namespace sehen können, oder sogar nur bestimmte Container über ihre jeweiligen Ports.

Innerhalb eines Pods sind die Container durch die Ports netzwerktechnisch voneinander getrennt. Kein Pod kann denselben Port haben wie ein anderer. Untereinander sind die Container über "localhost:<port>" innerhalb des Pods erreichbar.

Die technische Verwaltung der Netzwerkschicht übernimmt in Kubernetes das CNI (Container Networking Interface). Es stellt die Netzwerkverbindungen bereit, konfiguriert die virtuellen Netzwerkkarten in den Containern und weist die IP-Adressen in entsprechenden Routen zu (IPTables auf den Nodes).

Ein CNI wird umgesetzt durch ein Plugin. Davon gibt es am Markt verschiedene mit unterschiedlich großem Funktionsumfang:
- Cilium (läuft direkt im Linux Kernel, schnell, ideal für moderne Linux-Cluster)
- Calico (setzt auf IPTables, breite Kompatibilität, geeignet für heterogene Umgebungen (z.B. mit Windows))
- Flannel (minimalistisch, nur grundlegende Netzwerk-Konnektivität (bis L3))

Flannel ist eine einfache Basislösung für reine Pod-Konnektivität ohne Sicherheitsregeln, Calico der Allrounder mit Fokus auf BGP-Routing und umfangreiche Firewall-Policies, und Cilium die moderne High-Performance-Plattform, die tiefgehende Layer-7-Sicherheit mitbringt.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](06%20-%20Namespaces.md) · [Nächste Lektion →](07b%20-%20Services.md)

## Verwandte Notizen

- [07b - Services](07b%20-%20Services.md)
