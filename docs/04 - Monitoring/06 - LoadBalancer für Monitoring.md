# Port-Forwarding durch LoadBalancer ersetzen
Weiter oben hatten wir für die Erreichbarkeit des Grafana-Dashboards ein Port-Forwarding aktiviert. Das ist natürlich 
keine Dauerlösung. Es muss also stattdessen ein Loadbalancer-Service her, der das Forwarding übernimmt.

Wir müssen dafür eine YAML-Datei für einen Loadbalancer-Service anlegen. Fast genau wie bei Mealie:
```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app: grafana-pfw
  name: grafana-pfw
  namespace: monitoring
spec:
  ports:
    - port: 3000
      protocol: TCP
      targetPort: 3000
  selector:
    app: grafana-pfw
    type: Loadbalancer
```
Unten steht jetzt noch bei `selector:` für `app` der Phantasiewert 'grafana-pw'. Den müssen wir durch den richtigen 
Namen der Anwendung ersetzen. Wie finden wir den? Indem wir z. B. in k9s auf dem bestehenden Grafana-Service `d` für 
'describe' drücken, oder per `kubectl` die Beschreibung ansehen:
```console
Saschas-MacBook-Pro:homelab sascha$ k describe service prometheus-stack-grafana
Name:                     prometheus-stack-grafana
Namespace:                monitoring
Labels:                   app.kubernetes.io/instance=prometheus-stack
                          app.kubernetes.io/managed-by=Helm
                          app.kubernetes.io/name=grafana
                          app.kubernetes.io/version=13.4.0
                          helm.sh/chart=grafana-15.0.0
Annotations:              meta.helm.sh/release-name: prometheus-stack
                          meta.helm.sh/release-namespace: monitoring
Selector:                 app.kubernetes.io/instance=prometheus-stack,app.kubernetes.io/name=grafana
Type:                     ClusterIP
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.43.214.163
IPs:                      10.43.214.163
Port:                     http-web  80/TCP
TargetPort:               grafana/TCP
Endpoints:                10.42.0.232:3000
Session Affinity:         None
Internal Traffic Policy:  Cluster
Events:                   <none>
```
Hier stehen als Selector sogar **zwei** Namen drin. Die müssen in der YAML-Datei dann **untereinander** aufgelistet werden:
```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app: grafana-pfw
  name: grafana-pfw
  namespace: monitoring
spec:
  ports:
    - port: 3000
      protocol: TCP
      targetPort: 3000
  selector:
      app.kubernetes.io/instance: prometheus-stack 
      app.kubernetes.io/name: grafana 
  type: LoadBalancer
```
Jetzt können wir die YAML-Datei mit `kubectl` anwenden, um den Service anzulegen.
```console
Saschas-MacBook-Pro:homelab sascha$ k apply -f monitoring/loadbalancer.yaml 
service/grafana-pfw configured

Saschas-MacBook-Pro:prometheus sascha$ k get svc
NAME                                        TYPE           CLUSTER-IP      EXTERNAL-IP    PORT(S)                      AGE
alertmanager-operated                       ClusterIP      None            <none>         9093/TCP,9094/TCP,9094/UDP   4h28m
grafana-pfw                                 LoadBalancer   10.43.114.193   192.168.64.6   3000:31709/TCP               28m
prometheus-operated                         ClusterIP      None            <none>         9090/TCP                     4h28m
prometheus-stack-grafana                    ClusterIP      10.43.214.163   <none>         80/TCP                       4h28m
prometheus-stack-grafana-headless           ClusterIP      None            <none>         9094/TCP                     57m
prometheus-stack-kube-prom-alertmanager     ClusterIP      10.43.209.210   <none>         9093/TCP,8080/TCP            4h28m
prometheus-stack-kube-prom-operator         ClusterIP      10.43.114.102   <none>         443/TCP                      4h28m
prometheus-stack-kube-prom-prometheus       ClusterIP      10.43.49.212    <none>         9090/TCP,8080/TCP            4h28m
prometheus-stack-kube-state-metrics         ClusterIP      10.43.66.13     <none>         8080/TCP                     4h28m
prometheus-stack-prometheus-node-exporter   ClusterIP      10.43.100.187   <none>         9100/TCP                     4h28m
```
Der neue Loadbalancer-Service läuft! Als EXTERNAL-IP sieht man hier die 192.168.64.6, über die das Grafana-Dashboard 
jetzt auch mit dem Browser erreichbar sein sollte.

BINGO!
![Grafana-Seite via External IP](../images/Grafana-auf-Loadbalancer.png "Grafana per External IP erreichbar")
Beim ersten Besuch der Grafana Dashboards haben wir gesehen, dass leider einige Daten mit den Default-Dashboards nicht 
angezeigt wurden. Darum liegt im [GitHub-Repo von Mischa Van Der Burg](https://github.com/mischavandenburg/lab/blob/main/kubernetes/grafana/dashboards/simple-namespace-overview.json) 
eine JSON-Datei, die eine Übersichtsseite konfiguriert, auf der wir unseren Cluster beobachten können.

Dazu gehen wir in Grafana links auf den Menüpunkt "Dashboards" und klicken dann in der nächsten Seite in der rechten,
oberen Ecke auf den Button "New" und dann "Import Dashboard". Auf der folgenden Seite fügen wir den Inhalt des JSON-Codes
direkt in das Textfeld unten ein und klicken "Import".

Danach sehen wir dann dieses schöne Dashboard:
![Grafana Custom Dashboard](../images/Grafana-Custom-Dashboard.png "Grafana Custom Dashboard")

Tja. Und damit sind wir am Ende dieses Kurses angelangt. Für einen anderen Kurs lege ich ein neues Projekt an.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](05%20-%20Persistent%20Storage%20f%C3%BCr%20Monitoring.md)

## Verwandte Notizen

- [07b - Services](../01%20-%20Kubernetes/07b%20-%20Services.md)
- [03 - Grafana Dashboard](03%20-%20Grafana%20Dashboard.md)
