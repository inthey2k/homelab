# Pods
Ein Pod ist die kleinste Einheit von Objekten, die man in Kubernetes anlegen kann. Er stellt eine einzelne Instanz einer Anwendung dar.

Er hat üblicherweise eine 1:1-Beziehung zu den Containern, die die Anwendungen enthalten. Eine Skalierung wird durch Replikation eines Pods auf einem Node erreicht, NICHT durch Replikation eines Containers innerhalb eines Pods.

## Multi-Container-Pods
Ein einzelner Pod kann auch mehrere Container enthalten. Dies sind aber nicht mehrere Instanzen desselben Containers, sondern verschiedene Container.

Zum Beispiel könnte ein "Helper Container" bestimmte Prüfungen durchführen, die der "Hauptcontainer" mit der Anwendung braucht.

In der Realität ist es aber sehr selten, dass mehrere Container in einem gemeinsamen Pod laufen.

## Anderer Blickwinkel
Stellen wir uns Docker vor. Dort lässt man einen Container laufen mit `docker run my-app`. Steigt die Last und wir brauchen mehrere Instanzen zur Skalierung, führen wir dasselbe Kommando einfach mehrmals aus, um weitere Container zu starten.
```bash
$ docker run my-app
$ docker run my-app
$ docker run my-app
$ docker run my-app
$ docker run my-app
```
Soweit so gut...

Stellen wir uns jetzt vor, dass die Anwendung wächst, eine Änderung der Architektur erfährt, und wir einen Helper Container brauchen, der der Anwendung von anderer Stelle Daten zuführt. Wir benötigen dann eine 1:1-Beziehung zwischen Helper und App-Instanz und müssten etwas in der Art laufen lassen.
```bash
$ docker run my-app
$ docker run my-app
$ docker run my-app
$ docker run my-app
$ docker run helper -link my-app1
$ docker run helper -link my-app2
$ docker run helper -link my-app3
$ docker run helper -link my-app4
```

Damit die Kommunikation geregelt wird, braucht es jetzt eine Map, um zu wissen, welcher Helper mit welchem App-Container reden muss. Außerdem müssen "shareable volumes" angelegt werden, über die die Container Dateien austauschen können. Netzwerkverbindungen ebenfalls.

Über die gemeinsamen Ressourcen müsste ebenfalls eine Map gepflegt werden.

Das wird dann kompliziert, wenn ein App-Container stirbt und man sicherstellen muss, dass der zugehörige Helper mit gestoppt und die Ressourcen aufgeräumt werden. Beim Deployment eines neuen App-Containers muss ebenfalls ein neuer Helper deployt werden.

Darum die Pods, für die Kubernetes einem genau diese Arbeit abnimmt.

## kubectl run <image>
Was das Kommando wirklich tut:
- Es deployt einen Docker-Container durch Erzeugen eines Pods
- Es holt dafür das Image aus dem dockerhub-Repo anhand des Namens (private Repos gehen aber auch)

## kubectl get pods
Zeigt alle Pods im aktuellen Namespace an


