# Grafana-Passwort ändern
Zum Ändern des Passworts gibt es mehrere Möglichkeiten. Zwei davon sind:
- Passwort über die GUI in den Profileinstellungen ändern
- Passwort in einer `values.yaml`-Datei setzen und Prometheus updaten

Die zweite Möglichkeit ist natürlich für uns auf der Konsole die spannendere. :-)

Wir erzeugen also zunächst eine YAML-Datei mit dem neuen Passwort:
```yaml
grafana:
  adminUser: admin
  adminPassword: mein-neues-passwort
```
Bevor das neue Passwort verwendet werden kann, muss zwingend das alte gelöscht werden.
```console
Saschas-MacBook-Pro:homelab sascha$ vi prometheus/values.yaml

Saschas-MacBook-Pro:homelab sascha$ kubectl delete secret -n monitoring prometheus-stack-grafana 
secret "prometheus-stack-grafana" deleted from monitoring namespace
```
Jetzt kann Prometheus mit dem neuen Passwort in der YAML-Datei aktualisiert werden:
```console
Saschas-MacBook-Pro:homelab sascha$ helm upgrade prometheus-stack prometheus-community/kube-prometheus-stack -n monitoring -f prometheus/values.yaml 
Release "prometheus-stack" has been upgraded. Happy Helming!
NAME: prometheus-stack
LAST DEPLOYED: Mon Dec 14 12:42:24 2026
NAMESPACE: monitoring
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
NOTES:
kube-prometheus-stack has been installed. Check its status by running:
  kubectl --namespace monitoring get pods -l "release=prometheus-stack"

Get Grafana 'admin' user password by running:
  kubectl --namespace monitoring get secrets prometheus-stack-grafana -o jsonpath="{.data.admin-password}" | base64 -d ; echo

Access Grafana local instance:
  export POD_NAME=$(kubectl --namespace monitoring get pod -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=prometheus-stack" -oname)
  kubectl --namespace monitoring port-forward $POD_NAME 3000

Get your grafana admin user password by running:
  kubectl get secret --namespace monitoring -l app.kubernetes.io/component=admin-secret -o jsonpath="{.items[0].data.admin-password}" | base64 --decode ; echo

Visit https://github.com/prometheus-operator/kube-prometheus for instructions on how to create & configure Alertmanager and Prometheus instances using the Operator.
```

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](03%20-%20Grafana%20Dashboard.md) · [Nächste Lektion →](05%20-%20Persistent%20Storage%20f%C3%BCr%20Monitoring.md)

## Verwandte Notizen

- [03 - Grafana Dashboard](03%20-%20Grafana%20Dashboard.md)
