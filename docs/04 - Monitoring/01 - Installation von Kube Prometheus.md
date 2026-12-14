# Installation von Kube Prometheus
[Kube Prometheus](https://github.com/prometheus-operator/kube-prometheus) ist ein Helm Chart für einen sehr weit 
verbreiteten Monitoring Stack. Darin enthalten sind
- Prometheus Operator
- Prometheus
- Alertmanager
- Grafana
- kube-state-metrics
- Node Exporter
- Dashboard und Alarmregeln

Zuerst fügen wir das Repo für den Helm Chart der Community Edition hinzu:
```console
Saschas-MacBook-Pro:homelab sascha$ helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
"prometheus-community" has been added to your repositories

Saschas-MacBook-Pro:homelab sascha$ helm repo update
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "oben01" chart repository
...Successfully got an update from the "prometheus-community" chart repository
Update Complete. ⎈Happy Helming!⎈
```
Für Prometheus legen wir _en passant_ einen neuen Namespace an, in dem der Monitoring Stack dann betrieben wird. Der Name
"prometheus-stack" ist unser Name, unter dem wir diesen Release im Cluster betreiben:
```console
Saschas-MacBook-Pro:homelab sascha$ helm ls -A
NAME       	NAMESPACE  	REVISION	UPDATED                                	STATUS  	CHART                      	APP VERSION
homarr     	homarr     	2       	2026-12-11 13:57:27.523155 +0100 CET   	deployed	homarr-1.4.0               	0.16.0     
homarr     	mealie     	4       	2026-12-11 15:10:30.155844 +0100 CET   	deployed	homarr-1.4.0               	0.16.0     
traefik    	kube-system	1       	2026-10-02 13:37:16.911635438 +0000 UTC	deployed	traefik-40.1.4+up40.1.0    	v3.7.1     
traefik-crd	kube-system	1       	2026-10-02 13:36:59.435623222 +0000 UTC	deployed	traefik-crd-40.1.4+up40.1.0	v3.7.1     

Saschas-MacBook-Pro:homelab sascha$ helm install prometheus-stack prometheus-community/kube-prometheus-stack --namespace=monitoring --create-namespace
NAME: prometheus-stack
LAST DEPLOYED: Mon Dec 14 09:23:06 2026
NAMESPACE: monitoring
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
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

Saschas-MacBook-Pro:homelab sascha$ helm ls -A
NAME            	NAMESPACE  	REVISION	UPDATED                                	STATUS  	CHART                       	APP VERSION
homarr          	mealie     	4       	2026-12-11 15:10:30.155844 +0100 CET   	deployed	homarr-1.4.0                	0.16.0     
homarr          	homarr     	2       	2026-12-11 13:57:27.523155 +0100 CET   	deployed	homarr-1.4.0                	0.16.0     
prometheus-stack	monitoring 	1       	2026-12-14 09:23:06.509556 +0100 CET   	deployed	kube-prometheus-stack-96.2.1	v0.95.2    
traefik         	kube-system	1       	2026-10-02 13:37:16.911635438 +0000 UTC	deployed	traefik-40.1.4+up40.1.0     	v3.7.1     
traefik-crd     	kube-system	1       	2026-10-02 13:36:59.435623222 +0000 UTC	deployed	traefik-crd-40.1.4+up40.1.0 	v3.7.1     
```

Sehr schön! Installation erfolgreich, dann schauen wir doch mal nach, welche Pods jetzt laufen:
```console
Saschas-MacBook-Pro:homelab sascha$ kubectl get pod --namespace=monitoring
NAME                                                     READY   STATUS    RESTARTS   AGE
alertmanager-prometheus-stack-kube-prom-alertmanager-0   2/2     Running   0          2m2s
prometheus-prometheus-stack-kube-prom-prometheus-0       2/2     Running   0          2m2s
prometheus-stack-grafana-5d669c866c-db2jx                3/3     Running   0          2m10s
prometheus-stack-kube-prom-operator-58cb58f998-tm4dv     1/1     Running   0          2m10s
prometheus-stack-kube-state-metrics-5c9f5d6cdb-zsc7s     1/1     Running   0          2m10s
prometheus-stack-prometheus-node-exporter-s2gh7          1/1     Running   0          2m10s
```

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](../03%20-%20Helm/04%20-%20Customizing%20einer%20Helm-Installation.md) · [Nächste Lektion →](02%20-%20Monitoring-Komponenten.md)

## Verwandte Notizen

- [04 - Customizing einer Helm-Installation](../03%20-%20Helm/04%20-%20Customizing%20einer%20Helm-Installation.md)
