# etcd for Beginners
Die Datenbank, die alle Kubernetes-Informationen enthält, heißt **etcd**. In diesem Abschnitt soll ein wenig erklärt werden, wie die DB funktioniert.

## Was ist etcd?
Im Vergleich zu einer Relationalen Datenbank werden hier die Daten nicht in Tabellen gespeichert. Stattdessen verwendet **etcd** Paare aus Schlüsseln und Werten.
### Document Stores
Ein Document Store legt die Daten als einzelne "Dateien" ab, die nur genau das enthalten, was sie brauchen. Bei RDBMS hat man durch die Tabellenstruktur häufig leere Felder, wenn nicht jedes Datum einen Wert hat. Document Stores sind dadurch kompakter. Das Format dafür ist häufig JSON. Der Nachteil ist, dass man keine komplexen Abfragen auf diese Dokumente machen kann.
### Key-Value-Stores
Hier gibt es nur paare aus Werten und Schlüsseln, über die sie zu finden sind. Ein Schlüssel kann auch etwas komplexer sein, und der Wert ein JSON-String. Der Vorteil sind eine blitzschnelle Performance und dass man spontan beliebige Daten speichern kann, ohne irgendwelche anderen Daten kaputtzumachen.
### Vergleich
![](../../images/06%20-%20CKA%20Course%20Notes/00-Core-Concepts/04-etcd-for-Beginners/Datenbank-Vergleich.jpeg)

## Wie kann man schnell loslegen?
Herunterladen:
```bash
$ curl -L https://github.com/etcd-io/etcd/releases/download/v3.x.xx/etcs-v3.x.xx-linux-amd64.tar.gz -o etcd-v3.x.xx-linux-amd64.tar.gz
```

Auspacken
```bash
$ tar -xvzf etcd-v3.x.xx-linux-amd64.tar.gz
```

Starten
```bash
$ ./etcd
```

Wenn man etcd startet, läuft es per Default als Service und lauscht auf **Port 2379**. Das ist der **etcd-Server**. Im Cluster läuft das am besten als Pod.

Dann gibt es noch den **etcd-Client**. Den nutzt man für Abfragen, und um Daten hinzuzufügen.

**Beispiele**
Anlegen eines Datensatzes:
```bash
$ ./etcdctl put key1 value1
```
Abfragen eines Datensatzes:
```bash
$ ./etcdctl get key1
```

Optionen anzeigen:
```bash
$ ./etcdctl 
  VERSION:
	  3.x.xx
  API VERSION:
	  3.x
  COMMANDS:
	  get            Gets the key or a range of keys
	  put            Puts the given key into the store
	  del            Removes the specified key or range of keys [key, range_end]
	  txn            Txn processes all the requests in one transaction
	  compaction     Compacts the event history in etcd
	  alarm disarm   Disarms all alarms
```

## etcd-Versionen
| Versionsnummer | Erschienen im |
| :---: | :--- |
| v0.1 | August 2013 |
|v0.5 | Dezember 2014|
|v2.0 | Februar 2015|
|v3.1 | Januar 2017|
|v3.2<br/>v3.3 | November 2018|
|v3.4 | November 2020|
|v3.5 | Juni 2021|

Bis v2.x hießt das Speicher-Kommando noch `set` statt `put`, gelöscht wurde mit `rm`statt `del`, und Transaktionen gibt es auch erst seit v3. Das muss man beachten, wenn man `etcdctl` verwendet.

## Aussicht
Später im Kurs erfahren wir noch, wie die Datenbank auf einem verteilten System läuft, wie sie selbst arbeitet, was das RAFT-Protokoll ist und was die Best Practices sind. 