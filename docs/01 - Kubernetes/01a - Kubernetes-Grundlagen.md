# Lektion 1 Was ist Kubernetes und wofür braucht man das?

- Im Grunde ist Kubernetes eine Sammlung von VMs, die geordnet miteinander kommunizieren können, um die Arbeitslast aufzuteilen.

- Darüber gibt es eine Steuerungsschicht, und die VMs sind darunter Worker Nodes

- Als Admin kann man z.B. sagen "Ich möchte von Image XY 10 Replicas haben und starten". Das Image wird durch eine YAML-Datei beschrieben.

- Kubernetes kann dann berechnen, wieviele Nodes für die Anwendung benötigt werden, den Cluster skalieren und sie nach Bedarf erzeugen, um die Instanzen der Anwendung XY laufen zu lassen.

- Wenn dann z. B. ein Container crasht, kann Kubernetes automatisch einen neuen starten, um die vorgegebene Zahl der Replicas einzuhalten

- Man kann auch regel- oder zeitplangesteuert automatisch neue Nodes hinzufügen oder sie entfernen, je nach Last auf dem System

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](01b%20-%20Installation%20und%20Command%20Completion.md) · [Nächste Lektion →](02%20-%20Erste%20Pods%20starten.md)
