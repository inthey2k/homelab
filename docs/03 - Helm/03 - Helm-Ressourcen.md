# Was wurde mit der Installation im Cluster angelegt?
Das schöne an Helm ist, dass man damit alles, was die Anwendung braucht, in einem Rutsch anlegen kann, statt nur die 
Container. OK, hier fehlte halt der Storage, aber das haben wir ja schnell repariert. 

Um zu sehen, was genau alles angelegt wurde, lassen wir `kubectl` uns alle Ressourcen in dem Namespace zeigen:
```console
Saschas-MacBook-Pro:homelab sascha$ k get all -n homarr 
NAME                         READY   STATUS    RESTARTS   AGE
pod/homarr-dbbb9d6f6-4dngf   1/1     Running   0          8m34s

NAME             TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
service/homarr   ClusterIP   10.43.12.182   <none>        7575/TCP   32m

NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/homarr   1/1     1            1           32m

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/homarr-59b54cc5d9   0         0         0       32m
replicaset.apps/homarr-dbbb9d6f6    1         1         1       8m34s
```
Mit dem "helm install" wurden also nicht nur ein Pod, sondern auch ein Deployment und ein Service mit angelegt.

> Lektion: Helm Charts sind ein komplettes Paket aller Kubernetes-Ressourcen, um eine Anwendung zu betreiben.

Wir sehen oben in der Liste, dass ein Service mit angelegt wurde, und dass der auf Port 7575 lauscht. Checken 
wir das mal im Browser.

Tadaaa!!
![Homarr Startseite](../images/Homarr-Startseite.png "Homarr Startseite")
Hier kann man jetzt fleißig das Dashboard nach Belieben bearbeiten.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](02%20-%20Repositories%20und%20Packages.md) · [Nächste Lektion →](04%20-%20Customizing%20einer%20Helm-Installation.md)

## Verwandte Notizen

- [05 - Deployments](../01%20-%20Kubernetes/05%20-%20Deployments.md)
- [07b - Services](../01%20-%20Kubernetes/07b%20-%20Services.md)
