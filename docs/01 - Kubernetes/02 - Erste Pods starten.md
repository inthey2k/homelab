# Lektion 2 Erste Pods starten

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

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](01a%20-%20Kubernetes-Grundlagen.md) · [Nächste Lektion →](03%20-%20Pods%20aus%20YAML-Dateien.md)

## Verwandte Notizen

- [03 - Pods aus YAML-Dateien](03%20-%20Pods%20aus%20YAML-Dateien.md)
- [03 - Pods mit K9s](../02%20-%20K9s/03%20-%20Pods%20mit%20K9s.md)
