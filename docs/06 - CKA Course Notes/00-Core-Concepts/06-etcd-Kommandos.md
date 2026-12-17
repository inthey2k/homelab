# etcd-Kommandos
`etcdctl` ist das CLI-Tool zur Interaktion mit etcd.  
  
`etcdctl` kann mit dem etcd-Server über 2 verschiedene API-Versionen kommunizieren: Version 2 und Version 3.  Per Default ist es auf Version 2 eingestellt. Jede Version hat unterschiedliche Kommandos.  

Zum Beispiel unterstützt `etcdctl` Version 2 die folgenden Kommandos:
1. etcdctl backup
2. etcdctl cluster-health
3. etcdctl mk
4. etcdctl mkdir
5. etcdctl set

Während die Kommandos in Version 3 andere sind:
1. etcdctl snapshot save 
2. etcdctl endpoint health
3. etcdctl get
4. etcdctl put
  
Um die richtige Version der API zu setzen, verwendet man die Umgebungsvariable `ETCDCTL_API`.
Z. B.
`export ETCDCTL_API=3`

Wenn die API-Version *nicht* gesetzt ist, nimmt `etcdctl` die Version 2 an, und die Version-3-Kommandos funktionieren nicht. Wird die API-Version 3 gesetzt, funktionieren wiederum die Version-2-Kommandos nicht.

Außerdem muss man noch den Pfad zu Zertifikatsdateien angeben, so dass `etcdctl` den ETCD API Server authentifizieren kann. Die Zertifikatsdateien liegen im etcd-master im folgenden Pfad. 

```bash
1. --cacert /etc/kubernetes/pki/etcd/ca.crt     
2. --cert /etc/kubernetes/pki/etcd/server.crt     
3. --key /etc/kubernetes/pki/etcd/server.key
```

Zertifikate werden später noch im Abschnitt [06 - CKA Course Notes/05-Security](06%20-%20CKA%20Course%20Notes/05-Security) behandelt.

Das vollständige Kommando zum Spezifizieren der API-Version 3 sieht folgendermaßen aus:

```bash 
$ kubectl exec etcd-master -n kube-system -- sh -c "ETCDCTL_API=3 etcdctl get / --prefix --keys-only --limit=10 --cacert /etc/kubernetes/pki/etcd/ca.crt --cert /etc/kubernetes/pki/etcd/server.crt  --key /etc/kubernetes/pki/etcd/server.key"
```
