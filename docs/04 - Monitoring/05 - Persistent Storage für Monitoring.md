# Persistent Storage aktivieren
Normalerweise läuft Grafana in Clustern 'stateless' und hat keinen eigenen Persistent Storage. Aber für unsere Zwecke im
Homelab möchten wir den Aufwand mit einem Sidecar-Container und Config-Maps erst einmal sparen. Darum fügen wir der `values.yaml` noch
die Angabe für `persistence` hinzu:
```yaml
grafana:
  adminUser: admin
  adminPassword: mein-neues-passwort
  persistence:
    enabled: true
    type: sts
    storageClassName: "local-path"
    accessModes:
      - ReadWriteOnce
    size: 2Gi
    finalizers:
      - kubernetes.io/pvc-protection
```
Damit bekommt Grafana zwei GB im "local-path"-Storage. Jetzt ist wieder ein Update fällig.
```console
Saschas-MacBook-Pro:homelab sascha$ helm upgrade prometheus-stack prometheus-community/kube-prometheus-stack -n monitoring -f prometheus/values.yaml 
Release "prometheus-stack" has been upgraded. Happy Helming!
NAME: prometheus-stack
LAST DEPLOYED: Mon Dec 14 12:54:30 2026
NAMESPACE: monitoring
STATUS: deployed
REVISION: 3
DESCRIPTION: Upgrade complete
NOTES:
kube-prometheus-stack has been installed. Check its status by running:
  kubectl --namespace monitoring get pods -l "release=prometheus-stack"
...
```

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](04%20-%20Grafana%20Passwort%20%C3%A4ndern.md) · [Nächste Lektion →](06%20-%20LoadBalancer%20f%C3%BCr%20Monitoring.md)

## Verwandte Notizen

- [09b - Persistent Storage](../01%20-%20Kubernetes/09b%20-%20Persistent%20Storage.md)
- [04 - Customizing einer Helm-Installation](../03%20-%20Helm/04%20-%20Customizing%20einer%20Helm-Installation.md)
