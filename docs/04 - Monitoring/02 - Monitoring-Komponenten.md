# Was machen diese neuen Pods? 
Der Monitoring Stack besteht aus mehreren Komponenten, die zusammenarbeiten.

- **prom-alertmanager** (2 Instanzen) - 
  Wird konfiguriert, um bei bestimmten Werten einen Alert auszulösen. Z. B. eine Mail bei bestimmten RAM-Verbrauch.
- **prom-prometheus** (2 Instanzen) - 
  Sammelt und speichert die Metriken als "Time Series" mit Zeitstempel, sodass man die Werte über die Zeit beobachten kann.
- **grafana** (3 Instanzen) - 
  Die Visualisierungskomponente, mit der die Dashboards angezeigt werden
- **kube-prom-operator** (1 Instanz) - 
  Vereinfacht den Betrieb von Prometheus und Grafana in Kubernetes, da diese Anwendungen ursprünglich standalone-Anwendungen sind.
- **kube-state-metrics** (1 Instanz) - 
  Lauscht auf den Kube-API-Server und generiert die Metriken über den Status von Objekten (Deployments, Pods, etc.) und gibt diese and Prometheus weiter. 
- **prometheus-node-exporter** (1 Instanz) - 
  Läuft als Agent direkt auf den Nodes und sammelt Performance-Daten über die Nodes selbst.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](01%20-%20Installation%20von%20Kube%20Prometheus.md) · [Nächste Lektion →](03%20-%20Grafana%20Dashboard.md)
