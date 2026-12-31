# Imperative vs. Declarative 
Stellen wir uns vor, wir wollen in einer Stadt von A nach B kommen und müssen dem Taxifahrer sagen, wohin er fahren soll.

In einer **imperativen** Herangehensweise würde man sagen "an der ersten Straße links, dann an der nächsten rechts, dann wieder an der 4. Straße links" usw. Diese Beschreibung führt zum Ziel, wenn man sich an Punkt A befindet. Das funktioniert aber nicht mehr, wenn man von einem Punkt C aus zu B will. Darum wählt man besser die **deklarative** Notation, die nur das Ziel vorgibt, und den Weg findet der Fahrer dann selbst.

Es geht also darum, zu beschreiben, WAS zu tun ist, nicht WIE es zu tun ist.

## Infrastructure as Code

Imperativ wäre z. B. eine Anleitung wie:
1. Stelle eine VM mit dem Namen "Webserver" bereit
2. Installiere Nginx darauf
3. Bearbeite die Konfiguration so, dass der Webserver Port 8080 nutzt
4. Bearbeite die Konfiguration so, dass der Webserver den Pfad "/var/www/nginx" als Document Root nutzt
5. Lade die Website nach "/var/www/nginx" aus dem git-Repo XY
6. Starte den Nginx-Server

Schöner ist aber der deklarative Ansatz, der die Beschreibung viel übersichtlicher macht, weil man nur noch angibt, WAS man möchte:
1. VM Name: Webserver
2. Package: nginx:1.18
3. Port: 8080
4. Pfad: /var/www/nginx
5. Code: git-Repo XY

Alles, was gemacht werden muss, um das gewünschte Ergebnis zu erhalten, übernimmt das System.

## In Kubernetes

Übertragen auf einen Kubernetes-Cluster heißt das, dass der imperative Teil durch die `kubectl`-Kommandos realisiert wird, während der deklarative Teil durch die YAML-Dateien ausgedrückt wird.
### Imperativ

Objekte anlegen mit `kubectl` + `run`, `create`, `expose`. Objekte aktualisieren mit `edit`, `scale` und `set <option>`:

```bash
$ kubectl run nginx -image=nginx 
$ kubectl create deployment nginx --image=nginx
$ kubectl expose deployment nginx --port 80
$ kubectl edit deployment nginx
$ kubectl scale deployment nginx --replicas=5
$ kubectl set image deployment nginx nginx=nginx:1.
```
Wir sagen hiermit also dem System, WIE es agieren muss, um zu einem Ziel zu kommen.

> Die Kommandos für die Objekte, die auf diese Weise erzeugt oder verändert wurden, sind nur in der Session des Users bekannt, der die Kommandos ausgeführt hat. Für andere User, die den Cluster bearbeiten, ist damit nicht erkennbar, wie die existierenden Objekte erzeugt wurden.

Eine Verbesserung ist, dem System mit YAML-Dateien zu sagen, was es tun muss. Diese Konfigurationsdateien werden auch Manifeste genannt.
Man verwendet dann `create` zum Anlegen und `replace` zum Aktualisieren einer Ressource mit dem Inhalt des Manifests.

```bash
$ kubectl create -f nginx.yaml
$ kubectl replace -f nginx.yaml
$ kubectl delete -f nginx.yaml 
```

Das ist dann aber immer noch eine imperative Herangehensweise. Beim `create` muss man sicherstellen, dass das Objekt nicht schon existiert, und gleichermaßen beim `replace`, DASS es existiert. Es gibt also zahlreiche Fehlerquellen. Als Administrator muss man also immer den aktuellen Status im Auge haben, um sicher zu sein, dass die gewünschten Aktionen erfolgreich sind.

### Deklarativ

Wenn man stattdessen nur sagen will, WAS man will, nutzt man YAML-Dateien mit dem `apply`-Kommando, und das System findet selbst heraus. 

Existiert die Ressource noch nicht, wird sie neu angelegt, ansonsten werden die im YAML gemachten Angaben auf die Ressource angewendet.

```bash
$ kubectl apply -f nginx.yaml
```

