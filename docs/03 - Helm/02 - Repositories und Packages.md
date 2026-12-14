# Packages mit Helm installieren
Wie Linux-Package-Manager verwendet auch Helm **Repositories**, die für eine Installation durchsucht werden können. Diese
Repos muss Helm sich zuerst einmal merken. Schauen wir mal, welche Repos es bisher kennt.
```console
Saschas-MacBook-Pro:homelab sascha$ helm repo list
no repositories to show
```
Wir haben also bisher noch gar keine Repos, aus denen Helm irgendwelche Packages laden könnte.

## Repo hinzufügen
Für die App "Homarr" fügen wir ein neues Repo hinzu. 

Homarr ist eine Anwendung, um auf einem Dashboard andere Anwendungen aus seinem Homelab zu verlinken. Da können wir 
später dann z. B. Mealie einhängen. Legen wir los:
```console
Saschas-MacBook-Pro:homelab sascha$ helm repo add oben01 https://oben01.github.io/charts/
"oben01" has been added to your repositories
Saschas-MacBook-Pro:homelab sascha$ helm repo list
NAME  	URL                             
oben01	https://oben01.github.io/charts/
Saschas-MacBook-Pro:homelab sascha$ helm repo update 
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "oben01" chart repository
Update Complete. ⎈Happy Helming!⎈
```
Wie bei `apt update` lädt `helm repo update` erst einmal die neuesten Inhalte des Repos herunter.

## Package installieren
Jetzt können wir endlich das Package installieren. 

> ACHTUNG: Damit Helm die Anwendung nicht in unseren aktuell aktiven Namespace, sondern **in einen eigenen Namespace** 
> installiert, müssen wir diesen beim Installationskommando mit `--namespace homarr --create-namespace` angeben.
```console
Saschas-MacBook-Pro:homelab sascha$ helm install homarr oben01/homarr --namespace homarr --create-namespace
NAME: homarr
LAST DEPLOYED: Fri Dec 11 13:23:31 2026
NAMESPACE: mealie
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
NOTES:
1. Get the application URL by running these commands:
  http://chart-example.local/
```
Wenn wir JETZT noch mal in k9s nachgucken, sehen wir auch schon den neuen Pod in unserem Namespace.
> Anmerkung: Neu angelegte Namespaces zeigt k9s nicht automatisch oben om Menü zur Auswahl an (siehe Screenshot), sondern erst, wenn man sie
> einmal aktiv genutzt hat. Um das zu forcieren kann man `:ns` eingeben, um sich alle Namespaces anzeigen zu lassen, und 
> dann den bisher noch nicht sichtbaren Namespace mit `ENTER` 'betreten'. Dann fügt k9s ihn auch oben zum Menü hinzu.

Ups! Da sehen wir auch schon den ersten Fehler:

![Error nach Homarr-Installation](../images/k9s-Overview-homarr-error.png "Homarr Error")
> Noch eine Anmerkung: Der Screenshot passt nicht zum aktuellen Kommando, sondern zeigt den Error im Namespace mealie aus einem 
> anderen Installationsversuch, da ich von dem hier konkret aufgetretenen Fehler keinen Screenshot gemacht habe.

Ein Druck auf `l` zeigt uns das Log, und dort sehen wir einen konkreten Error, dass eine erforderliche Datenbank nicht 
existiert.
```console
Saschas-MacBook-Pro:homelab sascha$ k logs -n homarr homarr-59b54cc5d9-lx7qn 
Exporting hostname...
Migrating database...
yarn run v1.22.19
$ tsx ./migrate.ts
/app/migrate/node_modules/better-sqlite3/lib/database.js:65
		throw new TypeError('Cannot open database because the directory does not exist');
		      ^

TypeError: Cannot open database because the directory does not exist
```
Der Grund ist wohl, dass in dem Image kein persistenter Speicher dafür konfiguriert wurde, in dem die DB hätte angelegt 
werden können.

Wenn wir in k9s auf dem Service `d` für "describe" drücken und uns das YAML dazu anschauen, sehen wir warum.

Also holen wir uns die Werte mal direkt aus dem Repository mit `helm show values`.
```yaml
Saschas-MacBook-Pro:homelab sascha$ helm show values oben01/homarr --version 1.4.0
# -- Default values for homarr
# -- Declare variables to be passed into your templates.

# -- Number of replicas
replicaCount: 1

image:
  # -- Image repository
  repository: ghcr.io/ajnart/homarr
  # -- Image pull policy
  pullPolicy: IfNotPresent
  # -- Overrides the image tag whose default is the chart appVersion
  tag: "0.16.0"

env:
...
# -- Persistent storage configuration
persistence:
  - name: homarr-config
    # -- Enable homarr-config persistent storage
    enabled: false
    # -- homarr-config storage class name
    storageClassName: "local-path"
    # -- homarr-config access mode
    accessMode: "ReadWriteOnce"
    # -- homarr-config storage size
    size: "50Mi"
    # -- homarr-config mount path inside the pod
    mountPath: "/app/data/configs"
  - name: homarr-database
    # -- Enable homarr-database persistent storage
    enabled: false
    # -- homarr-database storage class name
    storageClassName: "local-path"
    # -- homarr-database access mode
    accessMode: "ReadWriteOnce"
    # -- homarr-database storage size
    size: "50Mi"
    # -- homarr-database mount path inside the pod
    mountPath: "/app/database"
  - name: homarr-icons
    # -- Enable homarr-icons persistent storage
    enabled: false
    # -- homarr-icons storage class name
    storageClassName: "local-path"
    # -- homarr-icons access mode
    accessMode: "ReadWriteOnce"
    # -- homarr-icons storage size
    size: "50Mi"
    # -- homarr-icons mount path inside the pod
    mountPath: "/app/public/icons"
...
```
Da steht ein Haufen Zeug drin, aber der spannende Teil ist hier der Abschnitt `persistence`, wo alle drei Elemente nicht 
enabled sind. Darum pipen wir den Inhalt von `helm show values oben01/homarr --version 1.4.0` in eine Datei und bearbeiten 
diese, wobei wir aus "enabled: false" ein "enabled: true" machen.

Um sicherzugehen, dass in unserem Cluster eine Storage Class vorhanden ist, verifizieren wir das noch mal mit:
```console
Saschas-MacBook-Pro:homelab sascha$ k get storageclass
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  69d
```
Wo hätte die auch hin sein sollen? :-) Also gut, aktualisieren wir die existierende Installation mit unserer modifizierten
Description:
```console
Saschas-MacBook-Pro:homelab sascha$ helm upgrade homarr oben01/homarr -n homarr --version 1.4.0 -f homarr/homarr-values.yaml
Release "homarr" has been upgraded. Happy Helming!
NAME: homarr
LAST DEPLOYED: Fri Dec 11 13:57:27 2026
NAMESPACE: homarr
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
TEST SUITE: None
NOTES:
1. Get the application URL by running these commands:
  http://chart-example.local/
```
Scheint erfolgreich gewesen zu sein. Das heißt, es müssten jetzt drei neue PersistentVolumeClaims existieren. Checken
wir das mal:
```console
Saschas-MacBook-Pro:homelab sascha$ k get pvc -n homarr
NAME              STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
homarr-config     Bound    pvc-83b73a90-efe5-48a5-af90-08107e9c4f15   50Mi       RWO            local-path     <unset>                 22s
homarr-database   Bound    pvc-bc912442-6895-4e95-af69-edb4a288acbb   50Mi       RWO            local-path     <unset>                 22s
homarr-icons      Bound    pvc-d10dfd3a-943b-4b42-b9ba-0667f15af539   50Mi       RWO            local-path     <unset>                 22s
```
Yippie! Und siehe da: Jetzt zeigt auch k9s den Pod als "Running" an. 
![Homarr läuft endlich](../images/k9s-Overview-homarr-success.png "Homarr läuft endlich")
Weiter im Text...

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](01%20-%20Installation%20von%20Helm.md) · [Nächste Lektion →](03%20-%20Helm-Ressourcen.md)

## Verwandte Notizen

- [09b - Persistent Storage](../01%20-%20Kubernetes/09b%20-%20Persistent%20Storage.md)
- [04 - Customizing einer Helm-Installation](04%20-%20Customizing%20einer%20Helm-Installation.md)
