# Lektion 3 Pod aus YAML-Datei anlegen.

Um das Grundgerüst für eine solche YAML-Datei zu bekommen, lassen wir Kubernetes ein Beispiel erzeugen.

```console
kubectl run my-nginx-from-yaml --image=nginx --dry-run=client -o yaml > nginx-from-yaml.yaml
```

Dieses Kommando simuliert den Request an den Cluster, einen neuen Pod zu erzeugen.

`my-nginx-from-yaml` ist der Name des Pods

`--image=nginx` bestimmt, welches Image aus dem Repository dafür verwendet wird

`--dry-run=client` bedeutet, dass der Request ausgegeben wird, ohne diesen abzusenden

`-o yaml` ist das Outputformat

Das Ganze wird dann umgeleitet in die Datei `nginx-from-yaml.yaml`

Ergebnis:

```console
Saschas-MacBook-Pro:homelab sascha$ cat nginx-from-yaml.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: nginx-from-yaml
  name: nginx-from-yaml
spec:
  containers:
  - image: nginx
    name: nginx-from-yaml
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```

Davon braucht man aber effektiv minimal nur:

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: nginx-from-yaml
    method: from-code
  name: nginx-from-yaml
spec:
  containers:
  - image: nginx
    name: nginx-from-yaml
```

Um aus der YAML-Datei einen Pod zu erzeugen, gibt es zwei Möglichkeiten: create und apply

- `kubectl create --save-config -f nginx-from-yaml.yaml` (Legt den Pod neu an) oder

- `kubectl apply -f nginx-from-yaml.yaml`  (Wendet Änderungen an der Datei an, legt aber auch neue Pods an, wenn der Name noch nicht existiert)

- `kubectl describe pod nginx-from-yaml`  Zeigt dann die Infos über den laufenden Pod

## Pod bearbeiten
Man kann die YAML-Datei bearbeiten und die Änderungen mit `kubectl apply -f <filename>` anwenden, aber man kann den laufenden Pod auch direkt bearbeiten mit `kubectl edit pod <name>`. Man landet dann in einer temporären YAML-Datei, die beim Speichern automatisch angewendet wird. Stoppt man den Pod, ist diese Änderung aber verloren.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](02%20-%20Erste%20Pods%20starten.md) · [Nächste Lektion →](04%20-%20Interaktionen%20mit%20Pods.md)

## Verwandte Notizen

- [02 - Erste Pods starten](02%20-%20Erste%20Pods%20starten.md)
