# 9.1 Ephemeral Storage
Was in einem Pod von einem Container im Dateisystem gespeichert wird, ist nur solange vorhanden, wie der Pod lebt. Wird er gestoppt oder gelöscht, sind die Daten verloren.

Gespeichert werden Dateien in Volumes, die **für einen Pod** gemountet werden. Beispiel `nginx-storage.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
  name: nginx-storage
spec:
  containers:
    - image: nginx
      name: nginx
      volumeMounts:
        - mountPath: /scratch
          name: scratch-volume
  volumes:
    - name: scratch-volume
      emptyDir:
        sizeLimit: 500Mi
```
In diesem Beispiel haben wir das Volume namens "scratch-volume", welches im Container "nginx" unter dem Pfad `/scratch` eingehängt ist. Beachte: Die Volumes werden auf Pod-Level, parallel zu den Containern, deklariert.

Kubernetes erzeugt beim Start des Pods ein `emptyDir`-Volume, wenn der Pod einem Node zugeordnet wird. Alle Container in dem Pod können dort dieselben Dateien lesen und schreiben. Der Mount-Pfad kann sich allerdings je Container unterscheiden. Ein Anwendungsfall dafür wäre, dass die Container über dieses Volume Dateien austauschen/teilen können.

Wird der Pod vom Knoten entfernt, werden auch die Daten in dem Volumen permanent gelöscht.

> Wenn ein Container crasht, entfernt das nicht den Pod von dem Node. Die Daten sind in dem Volume sicher, solange der Pod läuft.

Starten wir nun den Pod aus dem obigen Beispiel, können wir darin in der Shell dann das Verzeichnis `/scratch` sehen:

```console
Saschas-MacBook-Pro:deployments sascha$ k exec -it nginx-storage -- bash
root@nginx-storage:/# ls -lh
total 68K
lrwxrwxrwx   1 root root    7 Nov  8 20:20 bin -> usr/bin
drwxr-xr-x   2 root root 4.0K Nov  8 20:20 boot
drwxr-xr-x   5 root root  340 Dec 10 14:23 dev
drwxr-xr-x   1 root root 4.0K Dec  9 21:23 docker-entrypoint.d
-rwxr-xr-x   1 root root 1.6K Dec  9 21:22 docker-entrypoint.sh
drwxr-xr-x   1 root root 4.0K Dec 10 14:23 etc
drwxr-xr-x   2 root root 4.0K Nov  8 20:20 home
lrwxrwxrwx   1 root root    7 Nov  8 20:20 lib -> usr/lib
drwxr-xr-x   2 root root 4.0K Nov 23 00:00 media
drwxr-xr-x   2 root root 4.0K Nov 23 00:00 mnt
drwxr-xr-x   2 root root 4.0K Nov 23 00:00 opt
dr-xr-xr-x 211 root root    0 Dec 10 14:23 proc
drwx------   2 root root 4.0K Nov 23 00:00 root
drwxr-xr-x   1 root root 4.0K Dec 10 14:23 run
lrwxrwxrwx   1 root root    8 Nov  8 20:20 sbin -> usr/sbin
drwxrwxrwx   2 root root 4.0K Dec 10 14:23 scratch
drwxr-xr-x   2 root root 4.0K Nov 23 00:00 srv
dr-xr-xr-x  12 root root    0 Dec 10 14:23 sys
drwxrwxrwt   2 root root 4.0K Nov 23 00:00 tmp
drwxr-xr-x   1 root root 4.0K Nov 23 00:00 usr
drwxr-xr-x   1 root root 4.0K Nov 23 00:00 var
root@nginx-storage:/#
```
Das ist jetzt erst mal ein wenig nutzlos, wenn wir nur einen Container haben. Fügen wir also noch einen zweiten Container "busybox" hinzu:
```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
  name: nginx-storage
spec:
  containers:
    - image: nginx
      name: nginx
      volumeMounts:
        - mountPath: /scratch
          name: scratch-volume
    - image: busybox
      name: busybox
      command: ["/bin/sh", "-c"]
      args: ["sleep 1000"]
      volumeMounts:
        - mountPath: /scratch
          name: scratch-volume
  volumes:
    - name: scratch-volume
      emptyDir:
        sizeLimit: 500Mi
```
Der Container "busybox" schläft nur für 1000 Sekunden, damit Kubernetes ihn mangels Prozess nicht automatisch wieder beendet.

Wenn wir den Pod jetzt starten, können wir uns in die beiden Container einloggen.

```console
Saschas-MacBook-Pro:deployments sascha$ k exec -it nginx-storage --container nginx -- bash
root@nginx-storage:/# cd scratch/
root@nginx-storage:/scratch# echo 'hello from nginx' > hello.txt
```
In einem zweiten Fenster öffnen wir eine Shell in den busybox-Container:
```console
Saschas-MacBook-Pro:mealie sascha$ k exec -it nginx-storage -c busybox -- sh
/ # cd scratch/
/scratch # ls -l
total 4
-rw-rw-rw-    1 root     root            17 Dec 10 14:53 hello.txt
/scratch # echo 'hello from busybox' >> hello.txt 
/scratch # 
```
Wir können hier nicht nur die zuvor angelegte Datei sehen, sondern auch in diese schreiben.

Zurück in der anderen Sesssion:
```console
root@nginx-storage:/scratch# cat hello.txt 
hello from nginx
hello from busybox
root@nginx-storage:/scratch# 
```
Die beiden Container haben also Lese-/Schreibzugriff auf dasselbe Volume und dieselben Dateien.

Wenn wir den Pod mit `kubectl delete pod nginx-storage` löschen, ist auch der Inhalt von `/scratch` weg.

Wenn wir dauerhaft Daten speichern wollen, brauchen wir → Persistent Storage.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](08%20-%20Ingresses.md) · [Nächste Lektion →](09b%20-%20Persistent%20Storage.md)

## Verwandte Notizen

- [09b - Persistent Storage](09b%20-%20Persistent%20Storage.md)
