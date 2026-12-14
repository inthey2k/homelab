# Lektion 8 Ingresses
Ein Ingress ist ein "Eingang" in den Cluster. Er exponiert http(s)-Routen von außerhalb des Clusters an Services innerhalb des Clusters. Damit kann man qualifizierte Domainnamen auf eine IP-Adresse im Cluster mappen.

Das Thema ist sehr komplex und nicht Bestandteil des "Fundamentals"-Kurses. Nur so viel:
> Die wichtigste Funktion ist also, das **Routing von URLs** auf die Services/Pods.

Das Routing kann zudem je nach Pfad im URL auf verschiedene Services routen. Z. B. "k9s.fjordkommission.de/mealie" würde auf einen anderen Service zeigen als "k9s.fjordkommission.de/my-app".

Eine Ingress-Ressource wird beschrieben -wie alles- durch ein `.yaml`-File. Implementiert wird der Ingress durch einen Ingress-Controller. Davon gibt es ähnlich der CNI-Plugins verschiedene Varianten:
- NGINX
- Traefik
- Cilium
- Cloud: AGIC
  
Rancher Desktop kommt standardmäßig bereits mit "Traefik" vorkonfiguriert. Vorletzte Zeile:
```console
Saschas-MacBook-Pro:mealie sascha$ k get pods -A -o wide
NAMESPACE     NAME                                      READY   STATUS      RESTARTS        AGE   IP            NODE                   NOMINATED NODE   READINESS GATES
default       frontend-ff5bd4cc9-42t7c                  1/1     Running     0               22h   10.42.0.134   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-6gbxj                  1/1     Running     0               22h   10.42.0.135   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-bgswm                  1/1     Running     0               22h   10.42.0.133   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-gdxmd                  1/1     Running     0               22h   10.42.0.131   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-gmfzx                  1/1     Running     0               22h   10.42.0.130   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-hcrt6                  1/1     Running     0               22h   10.42.0.136   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-plh87                  1/1     Running     0               22h   10.42.0.137   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-sl9d6                  1/1     Running     0               22h   10.42.0.139   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-tfgbq                  1/1     Running     0               22h   10.42.0.132   lima-rancher-desktop   <none>           <none>
default       frontend-ff5bd4cc9-vdwjp                  1/1     Running     0               22h   10.42.0.138   lima-rancher-desktop   <none>           <none>
kube-system   coredns-54996dc9b4-4rf9r                  1/1     Running     3 (2d23h ago)   68d   10.42.0.118   lima-rancher-desktop   <none>           <none>
kube-system   helm-install-traefik-crd-fm7tx            0/1     Completed   0               68d   <none>        lima-rancher-desktop   <none>           <none>
kube-system   helm-install-traefik-dfmch                0/1     Completed   2 (68d ago)     68d   <none>        lima-rancher-desktop   <none>           <none>
kube-system   local-path-provisioner-77b9867795-h7lhm   1/1     Running     3 (2d23h ago)   68d   10.42.0.116   lima-rancher-desktop   <none>           <none>
kube-system   metrics-server-6dc596dfb8-68drn           1/1     Running     3 (2d23h ago)   68d   10.42.0.117   lima-rancher-desktop   <none>           <none>
kube-system   svclb-frontend-2120211c-9v8ch             1/1     Running     0               21h   10.42.0.140   lima-rancher-desktop   <none>           <none>
kube-system   svclb-mealie-494dcdfd-shk97               1/1     Running     0               32m   10.42.0.150   lima-rancher-desktop   <none>           <none>
kube-system   svclb-traefik-1a9e7a4b-fbgmm              2/2     Running     6 (2d23h ago)   68d   10.42.0.114   lima-rancher-desktop   <none>           <none>
kube-system   traefik-59b7647586-56gxw                  1/1     Running     3 (2d23h ago)   68d   10.42.0.115   lima-rancher-desktop   <none>           <none>
mealie        mealie-bcfd4df44-gpkss                    1/1     Running     0               29m   10.42.0.151   lima-rancher-desktop   <none>           <none>
```
Traefik erzeugt selbst einen LoadBalancer-Service (das ist quasi der arbeitende Ingress-Controller), der die Routings handhabt. Vorletzte Zeile:
```console
Saschas-MacBook-Pro:mealie sascha$ k get svc -A -o wide
NAMESPACE     NAME             TYPE           CLUSTER-IP      EXTERNAL-IP    PORT(S)                      AGE   SELECTOR
default       frontend         LoadBalancer   10.43.166.194   192.168.64.6   8081:30331/TCP               22h   app=frontend
default       kubernetes       ClusterIP      10.43.0.1       <none>         443/TCP                      68d   <none>
kube-system   kube-dns         ClusterIP      10.43.0.10      <none>         53/UDP,53/TCP,9153/TCP       68d   k8s-app=kube-dns
kube-system   metrics-server   ClusterIP      10.43.207.129   <none>         443/TCP                      68d   k8s-app=metrics-server
kube-system   traefik          LoadBalancer   10.43.93.235    192.168.64.6   80:30703/TCP,443:31449/TCP   68d   app.kubernetes.io/instance=traefik-kube-system,app.kubernetes.io/name=traefik
mealie        mealie           LoadBalancer   10.43.210.38    192.168.64.6   9000:30971/TCP               37m   app=mealie
```

# Lektion 9 Storage

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](07b%20-%20Services.md) · [Nächste Lektion →](09a%20-%20Ephemeral%20Storage.md)

## Verwandte Notizen

- [07b - Services](07b%20-%20Services.md)
