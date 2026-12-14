# Wie sehen wir das Dashboard?
Natürlich über einen Service! Schauen wir erst einmal, was es da so gibt:
```console
Saschas-MacBook-Pro:homelab sascha$ k get svc --namespace monitoring -o wide
NAME                                        TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE   SELECTOR
alertmanager-operated                       ClusterIP   None            <none>        9093/TCP,9094/TCP,9094/UDP   48m   app.kubernetes.io/name=alertmanager
prometheus-operated                         ClusterIP   None            <none>        9090/TCP                     48m   app.kubernetes.io/name=prometheus
prometheus-stack-grafana                    ClusterIP   10.43.214.163   <none>        80/TCP                       48m   app.kubernetes.io/instance=prometheus-stack,app.kubernetes.io/name=grafana
prometheus-stack-kube-prom-alertmanager     ClusterIP   10.43.209.210   <none>        9093/TCP,8080/TCP            48m   alertmanager=prometheus-stack-kube-prom-alertmanager,app.kubernetes.io/name=alertmanager
prometheus-stack-kube-prom-operator         ClusterIP   10.43.114.102   <none>        443/TCP                      48m   app=kube-prometheus-stack-operator,release=prometheus-stack
prometheus-stack-kube-prom-prometheus       ClusterIP   10.43.49.212    <none>        9090/TCP,8080/TCP            48m   app.kubernetes.io/name=prometheus,operator.prometheus.io/name=prometheus-stack-kube-prom-prometheus
prometheus-stack-kube-state-metrics         ClusterIP   10.43.66.13     <none>        8080/TCP                     48m   app.kubernetes.io/instance=prometheus-stack,app.kubernetes.io/name=kube-state-metrics
prometheus-stack-prometheus-node-exporter   ClusterIP   10.43.100.187   <none>        9100/TCP                     48m   app.kubernetes.io/instance=prometheus-stack,app.kubernetes.io/name=prometheus-node-exporter
```
Der dritte von oben, `prometheus-stack-grafana`, ist unser Ansprechpartner. Für diesen richten wir ein Port Forwarding ein.

Das geht am einfachsten in k9s, wo wir zuerst mit `:svc` die Liste der Services öffnen und dann auf dem ausgewählten 
Service "prometheus-stack-grafana" `Shift+f` drücken:

![Port Forwarding für Grafana](../images/k9s-Prometheus-svc-pf.png "Grafana erhält standardmäßig Port 3000")

Damit müsste die Grafana-Seite jetzt über `localhost:3000` erreichbar sein.

Bingo!
![Grafana Loginseite](../images/Grafana-Loginseite.png "Loginseite von Grafana")
Öhm! Woher bekommen wir jetzt die Zugangsdaten?

Das Passwort wird während der Installation generiert. Der User ist "admin". Aber wir erfahren wir, welches Passwort 
aktuell gilt?

Easy: Steht ja weiter oben direkt im Output mit der Erfolgsmeldung nach der Installation. Brauchen wir nur dort herauszukopieren, zwinky-zwonky. :-) 
```console
Saschas-MacBook-Pro:homelab sascha$ kubectl get secret --namespace monitoring -l app.kubernetes.io/component=admin-secret -o jsonpath="{.items[0].data.admin-password}" | base64 --decode ; echo
[GRAFANA-PASSWORT ENTFERNT]
```
Damit kommen wir rein!
![Grafana Dashboard](../images/Grafana-Dashboard.png "Dashboard von Grafana")
Das Passwort ändern wir gleich nach dem ersten Login.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](02%20-%20Monitoring-Komponenten.md) · [Nächste Lektion →](04%20-%20Grafana%20Passwort%20%C3%A4ndern.md)

## Verwandte Notizen

- [03 - Pods mit K9s](../02%20-%20K9s/03%20-%20Pods%20mit%20K9s.md)
- [04 - Grafana Passwort ändern](04%20-%20Grafana%20Passwort%20%C3%A4ndern.md)
- [06 - LoadBalancer für Monitoring](06%20-%20LoadBalancer%20f%C3%BCr%20Monitoring.md)
