# Lektion 6 Namespaces

Namespaces sind eine logische Gruppierung von Ressourcen in einem Kubernetes Cluster. Mit ihnen kann man auch Zugriffe zwischen Ressourcen trennen, die in verschiedenen Namespaces laufen. Z. B. für verschiedene User oder Teams. Kubernetes selbst empfiehlt, Namespaces erst bei Clustern mit sehr vielen Usern zu verwenden. Bei nur wenigen Dutzend soll man das vermeiden.

Auf Produktionsumgebungen jedoch sollen Anwendungen nach Möglichkeit NICHT im Namespace „default“ laufen, sondern einen eigenen bekommen. So sieht ein Create als Dry Run aus:

```console
Saschas-MacBook-Pro:homelab sascha$ k create namespace mealie --dry-run=client -o yaml
```

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: mealie
spec: {}
status: {}
```

Um einen Pod in einem bestimmten Namespace anzulegen:

```console
Saschas-MacBook-Pro:homelab sascha$ k run mischa-mealie --image=httpd --namespace mealie
pod/mischa-mealie created
```

Den Namespace im aktuellen Kontext ändern, sonst sieht man „default“:

```console
Saschas-MacBook-Pro:homelab sascha$ k config current-context
rancher-desktop
Saschas-MacBook-Pro:homelab sascha$ k config set-context --current --namespace=mealie
Context "rancher-desktop" modified.
Saschas-MacBook-Pro:homelab sascha$ k get pods
NAME            READY   STATUS    RESTARTS   AGE
mischa-mealie   1/1     Running   0          2m59s
```

Jetzt endlich die Mealie-App in dem neuen Namespace deployen.

Dazu erzeugen wir uns erst einmal ein Grundgerüst mit

```console
k create deployment mealie –dry-run=client -o yaml > deployment.yaml
```

Das Ergebnis bearbeiten wir dann so:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: mealie
  name: mealie
  namespace: mealie
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mealie
  template:
    metadata:
      labels:
        app: mealie
    spec:
      containers:
      - image: ghcr.io/mealie-recipes/mealie:v3.30.0
        name: mealie
        ports:
        - containerPort: 9000
```

Das Image liegt auf GitHub und nicht im Docker-Hub. Hier geben wir jetzt mal absichtlich nicht die neueste Version von Mealie an, sondern eine ältere Version 3.30, um später ein Update testen zu können.

Zusätzlich fügen wir die Eigenschaft „ports“ ein, um den Port 9000 nach außen zu exposen.

Damit die Anwendung dann auch über den Port 9000 erreichbar ist, müssen wir ein Port-Forwarding konfigurieren:

```console
Saschas-MacBook-Pro:mealie sascha$ k port-forward pods/mealie-6c5cd9fdf4-49lwc 9000:9000
Forwarding from 127.0.0.1:9000 -> 9000
Forwarding from [::1]:9000 -> 9000
```

Das Terminal bleibt an der Stelle offen, weil das Port-Forwarding ein aktiver Vordergrundprozess ist. Wir können derweil im Browser http://localhost:9000 aufrufen, um die Anwendung zu sehen.

![Mealie im Browser](../images/mealie-screenshot.png)

Mit jedem Klick sieht man dann auf der Konsole:

```console
Handling connection for 9000
```

Jetzt aktualisieren wir die Versionsnummer in der `deployment.yaml` auf `v3.32.0` und wenden diese an.

```console
$> k apply -f deployment.yaml
```

Dann sieht man, wenn man die Pod-Liste beobachtet, sehr schön, wie Kubernetes einen neuen Container erzeugt (das Image herunterzuladen dauert ein paar Sekunden), während der erste Container noch läuft. Dann startet es den neuen Container und stoppt den alten. Fertig! MAGIE!

```console
Every 2,0s: kubectl get pods                         Saschas-MacBook-Pro.local: Mo.  7 Dez. 14:18:46 2026
                                                                                            in 0,109s (0)
NAME                      READY   STATUS              RESTARTS   AGE
mealie-6c5cd9fdf4-49lwc   1/1     Running             0          20m
mealie-bcfd4df44-x265p    0/1     ContainerCreating   0          14s
```

Für einen Bruchteil einer Sekunde laufen beide gleichzeitig, während Kubernetes prüft, ob der neue Container korrekt läuft.

# Lektion 7 Networking

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](05%20-%20Deployments.md) · [Nächste Lektion →](07a%20-%20Networking-Grundlagen.md)

## Verwandte Notizen

- [01 - Übersicht](../02%20-%20K9s/01%20-%20%C3%9Cbersicht.md)
- [07b - Services](07b%20-%20Services.md)
- [09b - Persistent Storage](09b%20-%20Persistent%20Storage.md)
