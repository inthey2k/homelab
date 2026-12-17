# Docker vs. ContainerD

Docker war das erste Werkzeug zum Verwalten und wurde dadurch der Quasi-Standard.

Dann kam Kubernetes und unterstützte anfangs nur Docker. Doch mit der Zeit kamen immer mehr Container Runtime Engines dazu. Also musste Kubernetes auch irgendwann zu diesen kompatibel werden und führte darum ein *Container Runtime Interface* ein.

## Container Runtime Interface - CRI
Es ermöglicht die Anbindung aller Container Runtime Engines, die sich an die OCI-Standards (Open Container Initiative) halten. Dafür gibt es zwei Spezifikationen:
- imagespec - Wie Images aufgebaut sein müssen
- runtimespec - Wie Container Runtimes gebaut sein müssen

Ironischerweise hat Docker zu Anfang die OCI-Standards gar nicht erfüllt, weil es schon existierte, bevor die Standards überhaupt geschaffen wurden. Aber da Docker zu dem Zeitpunkt noch die dominierende Engine war, stellte Kubernetes die **dockershim** zur Verfügung, eine spezielle Docker-Schnittstelle.

## Komponenten in Docker
Docker besteht aus mehreren Tools, die die Container-Verwaltung bilden:
- CLI
- API
- Build-Tools für Images
- Volumes
- Auth
- Security
- Container Daemon (kompatibel mit CRI)

Da der Container Daemon mit dem CRI kompatibel ist, kann man diesen praktisch auch alleine mit Kubernetes nutzen.

Ab Version 1.24 wurde *dockershim* aufgegeben, und Docker ist via ContainerD vollständig CRI-kompatibel.

## ContainerD
Wenn man nur Container laufen lassen will und auf alle anderen Docker-Features verzichten kann, dann kann man auch ContainerD allein installieren. 

Die offiziellen Binaries liegen in https://github.com/containerd/containerd/releases 

Es kommt mit seinem eigenen CLI Tool namens `ctr`, damit man keine `docker`-Kommandos braucht.

**Beispiel**

```bash
$ ctr images pull docker.io/library/redis:alpine

$ ctr run docker.io/library/redis:alpine
```

### Nerd Control
Das CLI von ContainerD ist nicht sehr nutzerfreundlich und bietet sonst keine Hilfsfunktionen. 

Darum empfiehlt sich zur Steuerung das sogenannte "**Nerd Control Tool**" `nerdctl`. Es bietet ein CLI ähnlich zu Docker und unterstützt die meisten der Docker-Kommandos, inklusive `docker compose`. 

Es kann außerdem:
- Verschlüsselte Container Images
- Lazy Pulling
- P2P Image Distribution
- Image Signierung und Verifikation
- Namespaces in Kubernetes (gibt's in Docker z. B. nicht)

**Beispiel**

Analog zum Erzeugen und Starten eines Containers in Docker nutzt man das `run`-Kommando, auf mit Port-Mappings, wie in Docker:
```bash
$ nerdctl run --name redis redis:alpine

$ nerdctl run --name webserver -p 80:80 -d nginx
```

## crictl
Eine generische CLI für CRI-kompatible Runtimes. Wird von der Kubernetes Community gepflegt und muss separat installiert werden.

Damit kann man Container Runtimes inspizieren und debuggen, aber keine Container anlegen.

> Hint: es redet mit kubelets auf den Nodes.

Im Gegensatz zu Docker CLI kann crictl auch Pods sehen und ihre Eigenschaften anzeigen.

Um zu bestimmen, mit welcher Runtime crictl konkret "reden" soll, muss man diesen Endpoint konfigurieren. Entweder beim Aufruf des Kommandos oder durch Setzen einer Umgebungsvariable.

```bash
$ crictl --runtime-endpoint ...

$ export CONTAINER_RUNTIME_ENDPOINT ...
```

Gibt man keinen Endpoint an, so versucht crictl die folgenden Endpoints der Reihe nach von oben nach unten, bis es einen findet, der ansprechbar ist:
- `unix:///var/run/dockershim.sock`
- `unix:///run/containerd/containerd.sock`
- `unix:///run/crio/crio.sock`
- `unix:///var/run/cri-dockerd.sock`

## Recap
Die drei CLI-Tools haben ganz unterschiedliche Ziele und Funktionen

<table>
  <thead>
    <tr style="background-color: #f0f0f0;">
      <th align="left"></th>
      <th align="center">ctr</th>
      <th align="center">nerdctl</th>
      <th align="center">crictl</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><strong>Zweck</strong></td>
      <td align="center">Debugging</td>
      <td align="center">Allgemeine Nutzung</td>
      <td align="center">Debugging</td>
    </tr>
    <tr>
      <td align="left"><strong>Community</strong></td>
      <td align="center">ContainerD</td>
      <td align="center">ContainerD</td>
      <td align="center">Kubernetes</td>
    </tr>
    <tr>
      <td align="left"><strong>Funktioniert mit</strong></td>
      <td align="center">ContainerD</td>
      <td align="center">ContainerD</td>
      <td align="center">Allen CRI-kompatiblen Runtimes</td>
    </tr>
  </tbody>
</table>

