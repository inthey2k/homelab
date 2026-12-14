# 9.2 Persistent Storage
Persistente Volumes werden im Cluster vorgehalten. Sie sind genauso Ressourcen wie Nodes und werden ebenso durch YAML 
beschrieben.

Ein Volume kann entweder vorab wie eine _Festplatte für alle Nodes_ im Cluster definiert werden, oder _on the fly_ bei
Bedarf.

Wenn ein Pod persistenten Speicher braucht, dann gibt er einen "Persistent Storage Claim" aus, um ein Stück von einem 
Volume zu beanspruchen. Handelt es sich um ein existierendes Volume, bekommt der Pod die geforderte Größe davon ab. 
Existiert das Volume noch nicht, legt Kubernetes dies für den Pod an.

Ein fixes Volume würde man in einer Minimalkonfiguration laut Doku so anlegen:
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mealie-pv
spec:
  storageClassName: ""
  claimRef:
    name: mealie-pvc
    namespace: mealie
```
Für unseren Mealie-Pod machen wir das aber etwas anders, denn es ist eher gängige Praxis, die Volumes je Deployment/Pod 
dynamisch zu erzeugen. Darum erzeugen wir einen PersistentVolume**Claim**:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mealie-data
  namespace: mealie
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```
Hier fällt auf, dass wir keinen `storageClassName` angeben, Kubernetes nimmt dann den Default "local-path". 
Stattdessen haben wir [accessModes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) und 
`resources`. Darin geben wir an, dass wir 500 MiB an "Plattenplatz" beanspruchen wollen.

```console
Saschas-MacBook-Pro:mealie sascha$ k apply -f storage.yaml 
persistentvolumeclaim/mealie-data created
Saschas-MacBook-Pro:mealie sascha$ k get persistentvolumeclaims 
NAME          STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
mealie-data   Pending                                      local-path     <unset>                 36s
Saschas-MacBook-Pro:mealie sascha$ k get persistentvolume
No resources found
```
Es gibt also bis jetzt nur einen Pending Claim und noch kein wirkliches Volume. Also müssen wir den Claim noch im Pod 
verdrahten.

Dafür erweitern wir die `deployment.yaml` um die Angaben für den Claim und mounten das Volume in den Container (vgl. [offizielle Doku](https://kubernetes.io/docs/tutorials/configuration/configure-persistent-volume-storage/#create-a-pod)):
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
      - image: ghcr.io/mealie-recipes/mealie:v3.32.0
        name: mealie
        ports: 
        - containerPort: 9000
        volumeMounts:
          - mountPath: /app/data
            name: mealie-storage
      volumes:
        - name: mealie-storage
          persistentVolumeClaim:
            claimName: mealie-data
```
Neu ist jetzt unterhalb von `spec` der Zweig `volumes`, in dem der oben generierte _PersistentVolumeClaim_ referenziert 
ist. Der Name, den wir dem Volume hier geben, muss dann im Container im Zweig `volumeMounts` wieder angegeben werden. 
Der Mount Point ist `/app/data`, sodass alles, was **darin** liegt, in dem Persistent Storage erhalten bleibt. Dieser Ordner
ist der Ort, in dem Mealie seine Logs, Datenbanken, User und alles andere ablegt. 

Das Ganze wenden wir dann an:
```console
Saschas-MacBook-Pro:mealie sascha$ k apply -f deployment.yaml 
deployment.apps/mealie configured

Saschas-MacBook-Pro:mealie sascha$ k get persistentvolumeclaims 
NAME          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
mealie-data   Bound    pvc-2d8fe208-2486-45a3-9f55-5ff4acaf66f4   500Mi      RWO            local-path     <unset>                 11m

Saschas-MacBook-Pro:mealie sascha$ k get persistentvolumes
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
pvc-2d8fe208-2486-45a3-9f55-5ff4acaf66f4   500Mi      RWO            Delete           Bound    mealie/mealie-data   local-path     <unset>                          3m27s
```
Und siehe da: Jetzt ist nicht nur der Claim gebunden, sondern auch das Volume selbst angelegt! Der Name mit der UUID drin
ist übrigens ein guter Hinweis darauf, dass das ein dynamisch erzeugtes Volume ist und keines, das manuell angelegt wurde.

Das Persistent Volume übersteht dann auch ein `kubectl delete deployment.apps mealie` und ein `kubectl apply -f deployment.yaml`.
Nach so einem Neustart sind dann die Dateien immer noch da.

## Und wo liegt der Storage jetzt?
Das hängt davon ab, ob der Cluster in der Cloud oder _on-premise_ läuft. In Rancher Desktop können wir uns das z. B. so 
anschauen:
```console
Saschas-MacBook-Pro:mealie sascha$ k get storageclasses.storage.k8s.io 
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  69d

Saschas-MacBook-Pro:mealie sascha$ k describe storageclasses.storage.k8s.io local-path 
Name:                  local-path
IsDefaultClass:        Yes
Annotations:           defaultVolumeType=local,objectset.rio.cattle.io/applied=H4sIAAAAAAAA/4yRz47UMAyHXwX53JYpnamqSBxg0V4QEhJoObuJOzVN4ypxi0areXeUMqDhwJ9j8ov9xZ+fARd+ophYAhhIKhHPVE1dqlhebjUUMHFwYODTj+jBY0pQwEyKDhXBPAOGIIrKElI+Ohpw9fokfp3p82UhMODFoocCpP9KVhNpFVkqi6qeMokz4i+5fAsUy/M2gYGpSXfJVhcv3nNwr984J+GfLQLOv/5T3sb9r6K0oM2V09pTmS5JaYbipzCbrVQ5ioGUdnmcypuJco/BgMaV4FqAx5787upP3BHTCAbqrhmak21Pw9Db5tAe20MzHJuhPnUH19m2w1cOe3fMTX+bbEEd8+USZeO8XIpgIGKwI8UMuHtWQMwD8PxRPNsLGHhHnjRr2fYdvuXgOJw/iMuAL8j6KPGRY9IHCWmdKcL1ewAAAP//KQ1Ko0kCAAA,objectset.rio.cattle.io/id=,objectset.rio.cattle.io/owner-gvk=k3s.cattle.io/v1, Kind=Addon,objectset.rio.cattle.io/owner-name=local-storage,objectset.rio.cattle.io/owner-namespace=kube-system,storageclass.kubernetes.io/is-default-class=true
Provisioner:           rancher.io/local-path
Parameters:            <none>
AllowVolumeExpansion:  <unset>
MountOptions:          <none>
ReclaimPolicy:         Delete
VolumeBindingMode:     WaitForFirstConsumer
Events:                <none>
```

Unterschieden werden die tatsächlichen Speicherorte mit den sogenannten [StorageClasses](https://kubernetes.io/docs/concepts/storage/storage-classes/), 
die definieren, welcher Dienst (Hypervisor, Azure, etc.) für die Datenhaltung verwendet wird.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](09a%20-%20Ephemeral%20Storage.md) · [Nächste Lektion →](../02%20-%20K9s/01%20-%20%C3%9Cbersicht.md)

## Verwandte Notizen

- [06 - Namespaces](06%20-%20Namespaces.md)
- [09a - Ephemeral Storage](09a%20-%20Ephemeral%20Storage.md)
- [02 - Repositories und Packages](../03%20-%20Helm/02%20-%20Repositories%20und%20Packages.md)
- [05 - Persistent Storage für Monitoring](../04%20-%20Monitoring/05%20-%20Persistent%20Storage%20f%C3%BCr%20Monitoring.md)
